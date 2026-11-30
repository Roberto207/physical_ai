# Arquitetura prevista da task 2

**Atualizado em:** 2026-11-30 · **Situação:** desenho no papel. Não há código, e nenhum comando de ROS, Gazebo ou Ollama foi executado. Os arquivos `.py`, os launches e os YAML de configuração citados aqui ainda não existem; as specs os criam.

Este documento descreve o conjunto. As decisões valem nos ADRs 006 a 009 (`docs/decisoes/`) e os requisitos nas specs S1 a S4 (`docs/specs/`); se houver divergência, valem eles. O plano está em `docs/plano-task2.md`.

## 1. Visão geral

Um **coordenador** central guarda a memória da missão e manda ordens. Um **agente por robô** executa as ordens, movendo o robô pelo Nav2 (a pilha de navegação do ROS 2) e relatando o que vê. Os dois consultam a **mesma LLM**, num servidor Ollama, para escolhas pontuais. O código valida cada resposta, e regras fixas garantem o prazo.

| Termo | Significado aqui |
| --- | --- |
| Nó | Participante do ROS: publica e assina tópicos, oferece ou usa ações |
| Processo | Programa em execução; pode ter um ou mais nós |
| Tópico | Canal de mensagens: quem publica não espera resposta |
| Ação | Pedido com objetivo, andamento, resultado e cancelamento (ir a uma pose, girar, acoplar) |
| Namespace | Prefixo dos nomes de um robô (`/robot1`, `/robot2`, `/robot3`) |
| TF | Árvore de transformações entre referenciais (`map`, `odom`, base, câmera) |
| Tool calling | A LLM responde com o nome de uma função e os argumentos em JSON, sem executar nada |

## 2. Processos e nós

Não há um nó único nem um nó por função: há um processo por papel. Todos os processos rodam no PC do laboratório. Com os robôs reais, os drivers e sensores rodam nos robôs.

### 2.1 Nosso código: 5 processos, 8 nós

| Processo | Nós | Recebe | Envia |
| --- | --- | --- | --- |
| `coordenador.py` (1) | coordenador | `--pedido`, relatos dos três agentes | `/missao/ordens`, `/missao/estado`, registro JSONL; HTTP à LLM |
| `agente.py --robo robotN` (3) | **nó de tópicos** | ordens, detecções do robô | relatos em `/<ns>/agente/relato` |
| idem | **nó navigator** (`TurtleBot4Navigator`) | pose do AMCL, estado da doca, resultado das ações | pose inicial, ações de meta, giro, `undock` e `dock` |
| `supervisao.py` (1) | supervisão | `/missao/estado`, poses do AMCL | `/missao/marcadores` |

`missao.py` (estado, regras, esquemas, fusão), `llm.py` (cliente do Ollama) e `robo.py` (criação do navigator) são módulos importados por esses processos, não são nós.

**Por que dois nós no agente.** O navigator atende os próprios callbacks chamando `rclpy.spin_until_future_complete`. Para detecções e ordens chegarem enquanto o robô navega, o nó de tópicos roda num executor (o laço que atende callbacks) em outra thread.

**Por que um processo por robô (ADR-008).** Três navigators no mesmo processo disputariam o executor. A chamada foi confirmada no código; a falha com três juntos não foi testada.

### 2.2 Nós de terceiros, por robô

| Nó | Função |
| --- | --- |
| `map_server` | Publica o mapa (o mesmo arquivo para os três) |
| `amcl` | Compara o lidar com o mapa e estima `map → odom` daquele robô |
| `bt_navigator` | Recebe a meta (`navigate_to_pose`) e coordena planejamento, controle e recuperação |
| `planner_server` | Calcula o caminho no costmap global (mapa de custos de obstáculos) |
| `controller_server` | Segue o caminho usando o costmap local; publica `cmd_vel_nav` |
| `velocity_smoother` | Suaviza `cmd_vel_nav` e publica `cmd_vel` |
| `behavior_server` | Executa o `spin` e as manobras de recuperação |
| `smoother_server`, `waypoint_follower` | Sobem junto com o Nav2; a missão não os chama |
| Dois `lifecycle_manager` | Ativam os nós de localização e de navegação |
| `yolo_node` | Detecta objetos e publica a posição em `map` |
| `motion_control` (base Create 3) | Recebe `cmd_vel` e executa `dock` e `undock` |

Fora do ROS roda o **Ollama** (servidor HTTP). Globais: Gazebo e a ponte ROS↔Gazebo (semana 1) e o RViz.

### 2.3 Como os nós se ligam

```mermaid
flowchart TB
  LLM["Ollama (HTTP)"]
  C["coordenador"]
  S["supervisão"]
  RV["RViz"]
  subgraph ROBO["por robô /robotN"]
    subgraph AG["processo agente"]
      AT["nó de tópicos"]
      AN["nó navigator"]
    end
    Y["yolo_node"]
    NAV["Nav2"]
    LOC["map_server + amcl"]
    MC["motion_control"]
    SEN["câmera e lidar"]
  end
  C <-->|prompt e tool call| LLM
  AG <-->|prompt e tool call| LLM
  C -->|/missao/ordens| AT
  AT -->|relato| C
  C -->|/missao/estado| S
  S -->|/missao/marcadores| RV
  AN -->|navigate_to_pose, spin| NAV
  AN -->|dock, undock| MC
  SEN -->|imagem, profundidade| Y
  Y -->|detections_3d| AT
  SEN -->|scan| LOC
  SEN -->|scan| NAV
  LOC -->|TF map-odom| NAV
  LOC -->|TF map-odom| Y
  LOC -->|amcl_pose| S
  NAV -->|cmd_vel| MC
```

O diagrama mostra um robô; os outros dois são iguais.

## 3. LLM, coordenador e agentes

### 3.1 Não há uma LLM orquestradora separada

É **um modelo só**, num servidor só, consultado por dois papéis. Quem orquestra é o **código** do `coordenador.py`; a LLM é consultada por ele quando há uma escolha a fazer.

| Papel | O que faz | O que não faz |
| --- | --- | --- |
| LLM na chamada do coordenador | Interpreta o pedido, distribui setores, escolhe quem confirma, replaneja, pode antecipar o retorno | Não publica em tópico, não manda meta, não guarda memória |
| `coordenador.py` | Guarda a memória, chama a LLM, valida, aplica regras, publica ordens e estado, grava o registro | Não move robô |
| LLM na chamada do agente | Escolhe o próximo ponto do setor | Não decide objetos nem setores |
| `agente.py` | Executa as ordens do seu robô, converte detecções em avistamentos, relata | Não altera o estado global |
| Nav2 | Caminho, desvio de obstáculos, velocidade | Não conhece a missão |

O agente tem uma única decisão por LLM; o resto é execução de ordem. É um ponto que a banca pode questionar.

### 3.2 As seis ferramentas

| Quem chama | Ferramenta | Validação | Regra se a resposta for inválida ou atrasada |
| --- | --- | --- | --- |
| Coordenador | `interpretar_pedido` | 1 a 4 objetos com classe COCO, ou `recusado` | Tabela português → COCO |
| Coordenador | `distribuir_setores` | Setores existem e não se repetem | Setor livre mais próximo da doca |
| Coordenador | `pedir_confirmacao` | Objeto localizado; robô diferente do detector e não retornando | Robô elegível mais próximo |
| Coordenador | `revisar_plano` | Só setores não esgotados | Mantém o plano e realoca o ocioso |
| Coordenador | `retornar` | `motivo` | Só antecipa; o retorno forçado é sempre regra |
| Agente | `proximo_ponto` | Ponto não visitado do próprio setor | Ponto mais próximo |

Cada decisão é **uma chamada**: o programa envia o estado necessário no prompt, recebe a chamada de ferramenta, valida e aplica. O resultado não volta ao modelo. O tempo limite é de 20 s, e a decisão fica registrada como `llm` ou `regra`. O formato do pedido e da resposta está em `docs/tarefas/2026-11-30-llm-agentes-tool-calling.md`, seção 1. O texto dos prompts ainda não foi escrito.

**Fora da LLM (ADR-007):** relógio de 600 s, retorno forçado, tolerância de posição e "quem confirma é outro robô". A LLM não vê imagens; recebe texto.

### 3.3 Mensagens entre coordenador e agentes

JSON em `std_msgs/String`; os esquemas ficam em `missao.py`.

| Tópico | De → para | Campos principais |
| --- | --- | --- |
| `/missao/ordens` | coordenador → agentes | `id`, `robo`, `tipo` (`undock`, `buscar`, `confirmar`, `retornar`), `pontos`, `classes`, `objeto_id`, `alvo` |
| `/<ns>/agente/relato` | agente → coordenador | `robo`, `ordem_id`, `tipo` (`estado`, `ponto_visitado`, `avistamento`, `confirmacao`, `falha`, `acoplado`), `pose` |
| `/missao/estado` | coordenador → supervisão | `t`, `t_restante`, `objetos`, `pontos`, `robos`, `ultima_decisao` |

Os três agentes assinam o mesmo tópico de ordens e executam só as que trazem o próprio nome em `robo`. Os robôs não conversam entre si: a informação passa pelo coordenador, que recebe relatos processados, não imagens nem lidar.

## 4. Fluxo de uma rodada

### Passo 0: preparação (antes do relógio)

1. Sobem a simulação (ou os robôs), o AMCL e o Nav2 de cada robô, os três `yolo_node` e o Ollama.
2. Sobem coordenador, agentes e supervisão.
3. Cada agente cria o navigator, define a pose inicial do AMCL e espera os servidores de ação.

### Passo 1: pedido (t = 0)

1. `coordenador.py --pedido "<texto>"` marca o instante zero.
2. **LLM:** `interpretar_pedido` devolve até 4 objetos com classe COCO.
3. O coordenador registra como recusa o que não couber nas classes ou passar de 4.

### Passo 2: saída e distribuição

1. O coordenador manda `undock` aos três.
2. **LLM:** `distribuir_setores`. Cada robô recebe pelo menos um setor, sem repetição.
3. O coordenador publica as ordens `buscar`, com pontos e classes.
4. O navigator de cada agente executa `undock` no `motion_control`.

### Passo 3: busca (os três em paralelo)

1. **LLM do agente:** `proximo_ponto`.
2. O navigator envia a meta ao `bt_navigator`. `planner_server` e `controller_server` levam o robô até lá.
3. No ponto, `spin` de 360° para a câmera observar.
4. Durante todo o trajeto, o `yolo_node` publica detecções. O nó de tópicos filtra as classes pedidas, descarta confiança abaixo de 0,5, funde avistamentos próximos e relata `avistamento`.
5. O agente relata `ponto_visitado` e volta ao item 1 até esgotar o setor ou receber ordem nova.

A cada segundo, o coordenador aplica as regras e publica `/missao/estado`. As chamadas à LLM rodam em outra thread para não parar esse ciclo.

### Passo 4: objeto localizado

1. O coordenador recebe o avistamento, funde com os anteriores e muda o objeto de `nao_encontrado` para `localizado`.
2. **LLM:** `pedir_confirmacao` escolhe um robô diferente do detector.
3. O coordenador manda `confirmar` com o objeto e a posição.
4. Os outros dois continuam buscando.

### Passo 5: confirmação cruzada

1. O confirmador vai a um ponto a 1,0 m do objeto, voltado para ele; se o Nav2 recusar, tenta ±60°.
2. Ele relata `confirmacao`.
3. Se for a mesma classe, a menos de 0,5 m da posição localizada, o coordenador marca `concluido` e registra detector, confirmador e tempo.

```text
nao_encontrado ──(um robô vê)──► localizado ──(outro robô confirma)──► concluido
```

### Passo 6: revisão

Nos eventos de objeto localizado ou concluído, setor esgotado ou falha de navegação, o coordenador chama a **LLM** (`revisar_plano`) e publica as ordens que mudarem. Uma meta que falha é tentada até 3 vezes antes do relato `falha`.

### Passo 7: retorno

1. Gatilho por **regra**: todos os objetos concluídos, ou tempo restante ≤ tempo de volta do robô mais demorado + 60 s. A **LLM** pode antecipar (`retornar`).
2. Tempo de volta: `distância em linha reta × 1,5 / velocidade média + 30 s`.
3. O coordenador manda `retornar`; cada agente volta e executa `dock`.
4. Cada agente relata `acoplado`. A rodada só vale com os três acoplados antes de 600 s.

### Durante toda a rodada: supervisão e registro

- `supervisao.py` transforma `/missao/estado` e as poses do AMCL em marcadores no RViz: robôs, docas, objetos por estado, pontos visitados, tempo e última decisão.
- O coordenador grava uma linha JSONL por evento, e `ros2 bag` grava os tópicos da missão.

## 5. Falhas e fallback

| Falha | Previsto |
| --- | --- |
| LLM inválida ou lenta | **Sim**: regra fixa |
| Meta do Nav2 falha | **Sim**: 3 tentativas e relato |
| Não há robô elegível para confirmar | **Sim**: pede de novo na próxima revisão |
| Coordenador cai | **Não**: a supervisão só avisa. Como o retorno forçado está nele, os robôs não voltam |
| Um agente cai | **Não**: nada define como retoma a ordem nem quem assume o setor |
| PC ou rede cai | **Não** |

**Proposta, ainda não decidida:** o agente calcula o próprio prazo de volta e retorna se ficar sem `/missao/estado` por alguns segundos; o coordenador redistribui o setor de um agente que parar de relatar. Não cobre queda do PC ou da rede.

## 6. Mesmo referencial

Cada robô tem a própria TF no seu namespace e o próprio AMCL. Os três carregam o mesmo arquivo de mapa (mesma origem e resolução), então um ponto `(x, y)` em `map` é o mesmo lugar para os três. É isso que permite comparar a posição vista por robôs diferentes.

## 7. Percepção: `yolo_ros` e YOLO

O `yolo_ros` é um pacote ROS 2 de terceiros que pega a imagem de uma câmera, detecta objetos com um modelo YOLO e, usando a profundidade, calcula a posição de cada objeto no mapa. Foi escolhido porque cobre o requisito 2 do enunciado sem escrevermos essa cadeia à mão (ADR-009). A escolha está **condicionada ao portão de validação** da spec S2.

### 7.1 O que é o YOLO

YOLO ("You Only Look Once", Redmon et al., 2016) é uma família de detectores em que uma rede neural recebe a imagem e devolve, numa única passada, caixas com classe e confiança. É o chamado detector de estágio único. Os anteriores, como o R-CNN, primeiro propunham regiões e depois classificavam cada uma.

- A linha mais usada hoje é a da Ultralytics (YOLOv8, YOLO11, YOLO26).
- Os modelos pré-treinados reconhecem as **80 classes do COCO** (o conjunto de imagens usado no treino), por exemplo `bottle`, `cup`, `chair`, `backpack`, `sports ball` e `teddy bear`.
- As classes são fixas: um objeto fora da lista não é detectado. Por isso o pedido em linguagem natural precisa cair numa classe COCO; fora dela, é recusado e registrado.

### 7.2 O que é o `yolo_ros`

- Autor: Miguel Ángel González-Santamarta (Universidad de León). Não é da Clearpath nem da Ultralytics.
- Commit lido: `3fa2c09` (2026-11-19). O ramo `main` serve Humble e Jazzy.
- Na versão atual, é um nó C++ (`yolo_node`) que roda modelos exportados para ONNX (formato aberto de redes neurais) com o ONNX Runtime, em CPU ou GPU, sem a biblioteca `ultralytics` em tempo de execução.
- O nó carrega *plugins* em ordem: detecção, rastreamento, 3D e depuração. Usaremos detecção e 3D.

### 7.3 Caminho de uma detecção até o mapa

1. O nó assina a imagem RGB, a profundidade e o `camera_info` (distâncias focais `fx` e `fy`, centro óptico `cx` e `cy`) e sincroniza os três.
2. O plugin de detecção produz as caixas 2D.
3. O plugin 3D usa a profundidade `Z` dos pixels dentro de cada caixa e retroprojeta o pixel `(u, v)` pelo modelo pinhole: `X = (u − cx)·Z/fx` e `Y = (v − cy)·Z/fy`. O resultado é um ponto no frame da câmera.
4. O plugin transforma o ponto com o tf2 até o `target_frame`. Com `target_frame: map`, a saída `detections_3d` já vem em coordenadas do mapa, usando o `map → odom` do AMCL do robô.
5. O agente converte a detecção em um **avistamento** (robô, classe, `x`, `y`, confiança, tempo). `missao.fundir` agrupa avistamentos da mesma classe mais próximos que a tolerância, com média ponderada pela confiança.

### 7.4 Configuração prevista

| Variável | Valor |
| --- | --- |
| Nós | Um `yolo_node` por robô, no PC |
| Modelo | `yolo26n.onnx` (ou `s`), de `unileon-robotics/YOLO26-ONNX` no Hugging Face |
| Processamento | CPU, configurado explicitamente (o padrão do pacote é `cuda`) |
| Plugins | `detection` e `detection3d` |
| Frame de saída | `map` (o padrão é `base_link`) |
| Entradas na simulação | `oakd/rgb/preview/image_raw`, `oakd/rgb/preview/depth` e `oakd/rgb/preview/camera_info`, por namespace |
| Resolução da profundidade simulada | 320×240 |
| Saída | `<cam>/detections_3d` (`yolo_msgs/DetectionArray`); o nome com namespace será conferido |
| Arquivos | `config/yolo.yaml` e `launch/percepcao.launch.py` (a criar) |

**Launch próprio.** O `yolo.launch.py` do pacote não remapeia `/tf`, e a TF de cada robô fica em `/robotN/tf`. O nosso launch cria o nó remapeando `/tf` → `tf` e `/tf_static` → `tf_static`, como o Nav2 faz.

### 7.5 Alternativas e plano B

| Alternativa | Razão da rejeição |
| --- | --- |
| Pose verdadeira do Gazebo | Não existe no robô real |
| Vocabulário aberto (YOLO-World, OWL-ViT) | Sem pacote Humble com profundidade, e mais pesado |
| Detecção embarcada na câmera OAK-D | Não existe na simulação; reavaliar com o robô real |

Plano B, se o portão falhar por limitação do pacote e com a aprovação do Roberto: nó próprio com `ultralytics`, `image_geometry` e `tf2`. O código do `yolo_ros` é MIT; os pesos da Ultralytics são AGPL-3.0, o que entra no relatório.

### 7.6 O que precisa ser validado (portão P0 da S2)

| Ponto | Pergunta |
| --- | --- |
| a | O nó sobe e os tópicos saem com o namespace? |
| b | O `frame_id` da detecção é `map`? |
| c | O modelo, treinado em fotos, detecta objetos **renderizados** com confiança ≥ 0,5? Precisam sobrar pelo menos 4 objetos que passem |
| d | O erro de posição é menor que 0,5 m? |
| e | Qual é o FPS na CPU? |
| f | A TF está certa com namespace? |

Aceite da S2: detecção em até 2 s com o robô parado a 1,0 ± 0,1 m do objeto; 80% de 20 ou mais detecções com erro menor que 0,5 m; pelo menos 2 Hz por robô; o mesmo objeto visto por dois robôs a menos de 0,5 m entre si.

## 8. Variáveis escolhidas

### 8.1 LLM

| Variável | Escolha | Situação |
| --- | --- | --- |
| Servidor | Ollama local, no PC do laboratório | Decidido; a aceitação pela prova está em aberto |
| Modelo | `qwen2.5:7b`, `qwen3:4b` ou `llama3.1:8b` | **Em aberto**: medir no passo P2 da S3 |
| Critério | Taxa de chamadas válidas e latência | Decidido |
| Interface | `/api/chat` com `tools`, pela `urllib` | Decidido |
| Tempo limite | 20 s | Provisório |
| Framework de agentes | Nenhum (LangGraph rejeitado) | Decidido, ADR-008 |
| Fine-tuning | Fora do escopo | Decidido |

Na task 1 foi usado o `qwen2.5:1.5b`.

### 8.2 Containers

| Item | Escolha |
| --- | --- |
| Imagem | **Uma só**, para simulação, `yolo_ros` e robô real |
| Base | `ros:humble-ros-base` mais pacotes do TurtleBot 4 e do Nav2 |
| Execução | `docker run` em `scripts/env.sh` (a criar); Docker Compose não aparece no desenho |
| Flags | `--network host --ipc host --init`, X11, repositório em `/work` |
| Isolamento da simulação | `ROS_DOMAIN_ID=42` e `ROS_LOCALHOST_ONLY=1` (os robôs reais usam o domínio 0) |
| GPU | `--gpus all` ou `--device /dev/dri`, conforme o PC (passo P0 da S1) |
| Memória | A simulação não sobe com menos de 12 GiB de RAM |

Quantos containers rodam numa rodada, e se o Ollama fica dentro ou fora deles, **não está especificado**.

### 8.3 Ambiente

- Semana 1 em simulação (Ignition Fortress) no PC do laboratório, mundo `warehouse` oficial; semana 2 nos robôs reais.
- A réplica do laboratório fica para depois: cerca de 60% do mapa não está levantado.
- Setores e pontos medidos à mão no RViz, sem exploração por fronteiras.
- Supervisão numa janela do RViz; Foxglove só se o RViz pesar.

### 8.4 Números

| Parâmetro | Valor |
| --- | --- |
| Duração da rodada | 600 s (enunciado) |
| Tolerância de posição | 0,5 m (provisória) |
| Confiança mínima de detecção | 0,5 (provisória) |
| Tempo limite da LLM | 20 s (provisório) |
| Margem de retorno | 60 s (provisória) |
| Tempo de acoplamento | 30 s |
| Fator de caminho sobre a linha reta | 1,5 |
| Distância de observação | 1,0 m, alternativas a ±60° |
| Tentativas por meta | 3 |
| RTF mínimo (tempo simulado / tempo real) | 0,5; abaixo disso, Gazebo sem janela |
| Orçamento de código | cerca de 1.630 linhas, teto de 2.350 |

### 8.5 Alternativas de arquitetura rejeitadas

| Alternativa | Motivo |
| --- | --- |
| Tudo num processo, com threads | Três navigators no mesmo executor travariam |
| Mensagens `.msg` próprias | Exigem pacote `colcon`; JSON basta |
| LLM decidindo cada meta | Latência de segundos e risco de não voltar a tempo |
| Só heurística, sem LLM | Contraria o requisito 3 e o "a LLM decide" do enunciado |
| LangGraph ou framework multiagente | Camada extra para quatro agentes |

## 9. Referências e o que se tirou delas

| Código lido (não executado) | O que se entendeu |
| --- | --- |
| `turtlebot4_simulator` (humble, `0ea4a60`) | O launch principal não declara `nav2` nem `localization`; usar o `turtlebot4_spawn.launch.py` três vezes. O robô nasce acoplado |
| `turtlebot4` (humble, `a6ee13b`) | Um navigator por namespace; `warehouse.yaml` é o mapa padrão |
| `navigation2` (humble) | Cada robô tem `map_server` e `amcl` próprios; `/tf` é remapeado |
| `yolo_ros` (`3fa2c09`) | C++ com ONNX Runtime; o launch do pacote não remapeia `/tf` |
| `vidal56/My_Turtle` (`1c6b344`, repositório do colega) | Só robô real, um por vez. Aproveitar a validação antes de agir, o modo sem movimento e as retentativas; não usar o `exec` do código da LLM |

| Artigo | Ideia aproveitada |
| --- | --- |
| SMART-LLM | O coordenador decompõe a tarefa e aloca por robô |
| RoCo | Um agente por robô; plano inválido volta para revisão |
| Co-NavGPT | A LLM atribui regiões a cada robô |

**Esses artigos só foram vistos por resultado de busca**, e o artigo original do YOLO não foi aberto. Das páginas oficiais, foram lidas as do TurtleBot 4 e as do Ollama; as do Nav2, tf2, RViz, rosbag2 e Gazebo listadas em `docs/referencias.md` não foram abertas. Os links estão nesse arquivo.

## 10. Em aberto

**Dependem do enunciado ou do coordenador:** tolerância, objetos, local da prova, exigência de robô real, aceitação de LLM local, terceiro robô e prazo.

**Falhas das specs, ainda não corrigidas.** O fluxo da seção 4 descreve o desenho como está.

| # | Falha | Passo afetado |
| --- | --- | --- |
| 1 | Não há aproximação da doca antes do `dock()`, que falha se o robô estiver longe | 7 |
| 2 | A ordem `confirmar` deve sair em 2 s, mas a LLM tem até 20 s | 4 |
| 3 | `revisar_plano` no evento "localizado" conflita com a proibição de ordem nova ao detector e ao terceiro robô | 4 e 6 |
| 4 | Nada diz quando a LLM recebe a ferramenta `retornar` | 7 |
| 5 | A S3 manda usar `startToPose`, que só devolve o controle no fim da meta; para cancelar é preciso `goToPose` | 3 |
| 6 | Sem fallback para a queda do coordenador (seção 5) | 7 |
| 7 | Não está definido o que acontece se o confirmador não vê o objeto: o objeto não conclui e nenhum requisito manda tentar de novo ou liberar o robô | 5 |

Evidências e correções propostas das falhas 1 a 5: `docs/tarefas/2026-11-30-llm-agentes-tool-calling.md`, seção 6.

**Lacunas de definição:**

1. Prompts, temperatura, tamanho de contexto, modo de raciocínio e tempo do modelo carregado na memória.
2. Paralelismo do Ollama com quatro processos chamando; a espera em fila consumiria os 20 s.
3. Só `interpretar_pedido` tem teste de escolha de modelo (15 pedidos).
4. A S3 diz que a velocidade média é medida na S1, mas a S1 não prevê o registro.
5. CPU ou GPU para o Ollama: o hardware do PC será conferido no passo P0.

## 11. Verificado e não verificado

**Verificado em 2026-11-30, por leitura:**

- Plano, specs, ADRs 006 a 009, enunciado transcrito e `docs/referencias.md`.
- Nomes dos nós e o caminho do `cmd_vel` em [`navigation_launch.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_bringup/launch/navigation_launch.py) e [`localization_launch.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_bringup/launch/localization_launch.py); o [`nav2.launch.py`](https://github.com/turtlebot/turtlebot4/blob/humble/turtlebot4_navigation/launch/nav2.launch.py) do TurtleBot 4 inclui o primeiro.
- `motion_control` assina `cmd_vel` e contém o comportamento de acoplamento no [código do simulador do Create 3](https://github.com/iRobotEducation/create3_sim/blob/humble/irobot_create_common/irobot_create_nodes/src/motion_control_node.cpp).
- Classes dos navigators ([`robot_navigator.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_simple_commander/nav2_simple_commander/robot_navigator.py), [`turtlebot4_navigator.py`](https://github.com/turtlebot/turtlebot4/blob/humble/turtlebot4_navigation/turtlebot4_navigation/turtlebot4_navigator.py)).

**Não verificado:** nenhuma execução; a lista de nós não foi conferida com `ros2 node list`, nem no robô real; o `yolo_ros` não foi relido para este documento.
