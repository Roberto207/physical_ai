# S2: percepção, objetos detectados e posicionados no mapa

**Status:** aprovada em 2026-11-30 (portão da skill `sdd`) · **Data:** 2026-11-30 · **Semana:** 1 (simulação) · **Depende de:** S1

**Antes de implementar (pessoas e agentes):**

1. Ler `docs/contexto/AGENTES.md`, o plano (`docs/plano-task2.md`, seções 4.3 e 6), `docs/decisoes/ADR-009-yolo-ros-como-percepcao.md` e `docs/referencias.md`, seções 2.5 e 5.1.
2. Rodar o modo `antes` da skill `basico-bem-feito`.
3. Nenhum comando desta spec foi executado ainda. O `yolo_ros` foi lido no commit `3fa2c09` (2026-11-19).

---

## Parte 1: Define

### 1.1 Objetivo

Cada robô simulado detecta, pela própria câmera, os objetos de classe COCO e publica a posição de cada um no frame `map` (requisito 2 do enunciado). Uma função pura, sem ROS, decide quando dois avistamentos são o mesmo objeto. Essa função é a base da confirmação cruzada (S3).

### 1.2 Escopo

| Entra | Não entra |
|---|---|
| Portão de validação do `yolo_ros` (P0) | Decidir quais objetos buscar, que fica com a LLM (S3) |
| Compilação do `yolo_ros` na imagem; um `yolo_node` por robô com TF do próprio namespace | Vocabulário aberto (YOLO-World etc.) |
| `config/yolo.yaml` comum e `launch/percepcao.launch.py` | OAK-D real e detecção embarcada (F3) |
| Funções puras de avistamento e fusão em `missao.py`, com testes | Rastreamento (`tracking`) entre quadros, salvo se P0 mostrar que é necessário |
| Medição de FPS e de erro de posição | |

**Pronto quando:** o portão P0 está aprovado e R1 a R8 passam com os três robôs no PC do laboratório.

### 1.3 Requisitos (EARS)

| # | Requisito |
|---|---|
| R1 | QUANDO um robô estiver parado a 1,0 ± 0,1 m de um objeto da rodada, com o objeto a no máximo 15° do eixo da câmera e sem nada entre os dois, ENTÃO, em até 2 s contados da parada, o sistema DEVE publicar no tópico de detecções do namespace daquele robô uma detecção 3D da classe do objeto com `frame_id` igual a `map`. Isso vale para todos os objetos de `config/rodada_sim.yaml`. |
| R2 | QUANDO forem coletadas, nas condições do R1, pelo menos 20 detecções 3D, cada uma associada ao objeto mais próximo da mesma classe em `config/rodada_sim.yaml`, ENTÃO pelo menos 80% DEVEM ter erro menor que 0,5 m (tolerância provisória). |
| R3 | ENQUANTO os três `yolo_node` estiverem ativos com a simulação no ar, cada tópico de detecções DEVE publicar a pelo menos 2 Hz (`ros2 topic hz`). |
| R4 | QUANDO dois robôs, de poses diferentes, observarem o mesmo objeto nas condições do R1 ENTÃO as duas posições publicadas DEVEM distar menos de 0,5 m entre si. |
| R5 | QUANDO um avistamento estiver a menos que a tolerância do centroide de um grupo da mesma classe ENTÃO `missao.fundir` DEVE incluí-lo nesse grupo, cuja posição é a média ponderada pela confiança. A entrada é ordenada (confiança decrescente, depois tempo) antes de agrupar, e permutar a entrada NÃO DEVE mudar o resultado. |
| R6 | SE dois avistamentos forem de classes diferentes ENTÃO `missao.fundir` NÃO DEVE agrupá-los, qualquer que seja a distância. |
| R7 | SE uma detecção tiver confiança abaixo de `LIMIAR_CONFIANCA` (provisório: 0,5) ENTÃO `missao.avistamento_de` NÃO DEVE gerar um avistamento. |
| R8 | SE a detecção 3D vier sem posição válida (profundidade ausente ou não finita) ENTÃO `missao.avistamento_de` NÃO DEVE gerar um avistamento. |

O R4 é garantido no desenho pelo remapeamento da TF de cada robô (seção 2.2).

**DEVE**

- Usar o `yolo_node` do `yolo_ros` sem modificar o código dele.
- Configurar tudo por YAML e parâmetros.
- Fixar o commit do `yolo_ros` e o modelo ONNX usado.
- Manter tolerância e limiar como constantes num único lugar (`missao.py`).

**NÃO DEVE**

- Usar a pose verdadeira do Gazebo como detecção, porque ela não existe no robô real (ADR-009).
- Rodar o `yolo.launch.py` deles com namespace, porque ele não remapeia `/tf` (`docs/referencias.md` 2.5).

---

## Parte 2: Design

### 2.1 O que já existe pronto (inventário)

| Necessidade | Peça pronta | Como usar | Fonte |
|---|---|---|---|
| Detecção 2D, profundidade e transformação para `map` | `yolo_ros`, executável `yolo_node` (plugins `yolo_ros/DetectionPlugin`, `yolo_ros/Detect3DPlugin`) | Plugins `["detection", "detection3d"]`; `detection3d.target_frame: map` | `docs/referencias.md` 2.5 |
| Modelo COCO para CPU | `unileon-robotics/YOLO26-ONNX`, `yolo26n.onnx` (ou `s`), baixado do Hugging Face | `detection.model.repo` e `detection.model.filename`; `provider` de CPU | `models.md` do `yolo_ros`, l.41-59 |
| Imagem, profundidade e `camera_info` simuladas | `oakd/rgb/preview/image_raw`, `.../depth`, `.../camera_info` por namespace | Tópicos do `cam0` | `docs/referencias.md` 2.1 |
| TF por namespace | Remapeamento `('/tf','tf')`, `('/tf_static','tf_static')`, como no `nav2_bringup` | `remappings` no `Node` | `docs/referencias.md` 2.3 |
| Compilação | `rosdep install` + `colcon build` (o ONNX Runtime de CPU é baixado pelo `yolo_onnxruntime_vendor`) | Camada nova no `docker/Dockerfile` | README do `yolo_ros` l.35-56 |

### 2.2 Arquivos

| Arquivo | Responsabilidade | Linhas (estimativa) |
|---|---|---|
| `docker/Dockerfile` (alterado) | Clona o `yolo_ros` no commit fixado, roda `rosdep` e `colcon build` em `/opt/yolo_ws`; o entrypoint carrega o `setup.bash` | +10 |
| `config/yolo.yaml` | Bloco `/**:` com `plugins: ["detection", "detection3d"]`, o modelo, o limiar de inferência, o provider de CPU e `target_frame: map`. Os tópicos do `cam0` vêm do launch | ~30 |
| `launch/percepcao.launch.py` | Para cada robô de `config/robos_sim.yaml`: `Node(package='yolo_ros', executable='yolo_node', namespace=ns, parameters=[yolo.yaml, {cam0.rgb.topic, cam0.depth.topic, cam0.depth.info_topic}], remappings=[tf, tf_static])` | ~40 |
| `missao.py` (criado aqui, ampliado na S3) | Parte pura: `Avistamento` (robô, classe, `x`, `y`, confiança, tempo), `avistamento_de(deteccao) -> Avistamento \| None`, `fundir(avistamentos, tolerancia) -> list[Objeto]`; constantes `TOLERANCIA` e `LIMIAR_CONFIANCA` | ~70 |
| `tests/test_missao.py` | R5 a R8, sem ROS | ~60 |
| `medir_percepcao.py` | Assina as detecções dos três robôs, compara com `config/rodada_sim.yaml` e imprime erro e frequência por robô (R1 a R3) | ~60 |

Orçamento: cerca de 270 linhas, com um teto de 400. Não há referência medível: o colega não tem percepção. O `yolo_ros` evita escrever a sincronização, a inferência, a retroprojeção e a TF, que dariam centenas de linhas.

O `avistamento_de` recebe um dicionário simples (`classe`, `confianca`, `x`, `y`, `z`), e não a mensagem ROS. A conversão da mensagem fica no `agente.py` (S3), em 3 linhas. Assim a parte pura é testada sem ROS.

### 2.3 Três pilares de produção

| Pilar | Como a S2 atende |
|---|---|
| Identidade | Cada detecção sai no namespace do robô que a fez; o `Avistamento` carrega o campo `robo` |
| Observabilidade | `medir_percepcao.py` imprime FPS e erro por robô. O plugin `debug` do `yolo_ros` pode ser ligado para ver as caixas no RViz durante o P0 |
| Rastreabilidade | Commit do `yolo_ros`, modelo ONNX e limiares registrados no documento de tarefa; constantes em `missao.py` |

### 2.4 Passos

| Passo | O que fazer | Verificar antes de seguir |
|---|---|---|
| **P0, portão do `yolo_ros`** | Compilar o `yolo_ros` na imagem; subir um `yolo_node` só para o `robot1`; levar o robô (teleop ou `verificar.py`) para perto de cada objeto do `rodada_sim.yaml` | Seis pontos: (a) o nó sobe e os tópicos de saída aparecem com o namespace (anotar o nome exato); (b) o `frame_id` é `map`; (c) os modelos do Fuel são detectados com confiança ≥ 0,5 nas condições do R1; os que falharem saem do `config/rodada_sim.yaml`, que precisa ficar com pelo menos 4 objetos que passem; (d) erro < 0,5 m; (e) FPS na CPU; (f) TF certa com namespace. **Se (c) falhar:** trocar os modelos do Fuel, testar `yolo26s`, e por fim levar o problema ao Roberto. **Se (a), (b) ou (f) falharem por limitação do pacote:** plano B do ADR-009 (nó próprio com `ultralytics` + `image_geometry` + `tf2`), só com a aprovação do Roberto |
| **P1** | `config/yolo.yaml` e `launch/percepcao.launch.py` para os três robôs | R3 e R4 |
| **P2** | `missao.py` (avistamento e fusão) e `tests/test_missao.py` | `python -m pytest tests` no notebook; R5 a R8 |
| **P3** | `medir_percepcao.py`; ensaio com os três robôs | R1 e R2; registrar os números no documento de tarefa |

### 2.5 Riscos

| Risco | Resposta |
|---|---|
| O modelo, treinado em fotos, não reconhece objetos renderizados | Portão P0 (c); modelos do Fuel com textura fotográfica; modelo maior |
| A profundidade simulada a 320×240 dá erro grande na borda do objeto | O plugin 3D usa a profundidade dentro da caixa; medir no P0 e, se preciso, aceitar só detecções a menos de 2 m |
| Três `yolo_node` saturam a CPU do PC | Modelo `n`; limitar a taxa de entrada; em último caso, um nó com várias câmeras (o `yolo_ros` suporta), se a TF por namespace for resolvida |
| Licença AGPL-3.0 dos pesos | Registrar no relatório (entrega 5) |

### 2.6 Fica para depois

| Item | Entra quando |
|---|---|
| Rastreamento (`tracking`) | P0 mostrar detecções que piscam e geram avistamentos duplicados |
| Vocabulário aberto | A prova pedir objetos fora do COCO |
| Detecção embarcada na OAK-D | F3, se a imagem pelo Wi-Fi for lenta demais |
