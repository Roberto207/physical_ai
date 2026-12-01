# Arquitetura prevista da task 2

**Atualizado em:** 2026-11-30 (ADR-010) · **Situação:** desenho no papel. Não há código, e nenhum comando de ROS, Gazebo ou Ollama foi executado. Os arquivos `.py`, os launches e os YAML de configuração citados aqui ainda não existem; as specs os criam.

Este documento descreve o conjunto. As decisões valem nos ADRs 006 a 010 (`docs/decisoes/`) e os requisitos nas specs S1 a S4 (`docs/specs/`); se houver divergência, valem eles. O plano está em `docs/plano-task2.md`.

## 1. Visão geral

Um **agente orquestrador** (a LLM em laço, com ferramentas e memória, dentro do coordenador) dirige a missão. Um **agente por robô** executa as ordens, movendo o robô pelo Nav2 (a pilha de navegação do ROS 2) e relatando o que vê. Todos usam o **mesmo modelo**, num servidor Ollama. O código valida cada ação, e regras fixas garantem o prazo.

| Termo | Significado aqui |
| --- | --- |
| Nó | Participante do ROS: publica e assina tópicos, oferece ou usa ações |
| Processo | Programa em execução; pode ter um ou mais nós |
| Tópico | Canal de mensagens: quem publica não espera resposta |
| Ação | Pedido com objetivo, andamento, resultado e cancelamento (ir a uma pose, girar, acoplar) |
| Namespace | Prefixo dos nomes de um robô (`/robot1`, `/robot2`, `/robot3`) |
| TF | Árvore de transformações entre referenciais (`map`, `odom`, base, câmera) |
| Tool calling | A LLM responde com o nome de uma função e os argumentos em JSON; quem executa é o código |
| Evento | Mudança que pede decisão: objeto localizado, setor esgotado, falha etc. |
| Turno | Conversa do orquestrador com o modelo para tratar os eventos pendentes |

## 2. Processos e nós

Não há um nó único nem um nó por função: há um processo por papel. Todos os processos rodam no PC do laboratório. Com os robôs reais, os drivers e sensores rodam nos robôs.

### 2.1 Nosso código: 5 processos, 8 nós

| Processo | Nós | Recebe | Envia |
| --- | --- | --- | --- |
| `coordenador.py` (1) | coordenador | `--pedido`, relatos dos três agentes | `/missao/ordens`, `/missao/estado`, registro JSONL; HTTP à LLM |
| `agente.py --robo robotN` (3) | **nó de tópicos** | ordens, estado, detecções do robô | relatos em `/<ns>/agente/relato` |
| idem | **nó navigator** (`TurtleBot4Navigator`) | pose do AMCL, estado da doca, resultado das ações | pose inicial, metas, giro, `undock` e `dock` |
| `supervisao.py` (1) | supervisão | `/missao/estado`, poses do AMCL | `/missao/marcadores` |

`missao.py` (estado, regras, validação, esquemas, fusão), `llm.py` (cliente do Ollama e laço do turno) e `robo.py` (criação do navigator) são módulos importados por esses processos, não são nós.

**Por que dois nós no agente.** O navigator atende os próprios callbacks chamando `rclpy.spin_until_future_complete`. Para ordens e detecções chegarem enquanto o robô navega, o nó de tópicos roda num executor (o laço que atende callbacks) em outra thread, como no `patrol_loop.py` oficial.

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
  C["coordenador<br/>(agente orquestrador)"]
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
  C <-->|turno: ferramentas e resultados| LLM
  AG <-->|proximo_ponto| LLM
  C -->|/missao/ordens| AT
  C -->|/missao/estado| AT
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

## 3. Orquestrador e agentes

### 3.1 O agente orquestrador (ADR-010)

É a LLM em laço, com quatro partes:

| Parte | O que é |
| --- | --- |
| Memória | O estado da missão, guardado pelo código, mais as últimas 5 decisões, enviados no início de cada turno |
| Ferramentas | As cinco da tabela 3.2, sempre todas oferecidas |
| Laço | A LLM chama, o código responde, a LLM decide o próximo passo |
| Limites | 20 s e 4 pedidos ao modelo por turno (provisórios) |

```mermaid
flowchart LR
  E["evento"] --> X["contexto: estado,<br/>eventos, decisões"]
  X --> L["LLM escolhe<br/>ferramenta"]
  L --> V{"código valida"}
  V -->|aceita| A["executa"]
  V -->|recusa| M["motivo"]
  A --> L
  M --> L
  L -->|esperar ou limite| O["regras cumprem<br/>o que faltou"]
```

| Papel | Faz | Não faz |
| --- | --- | --- |
| LLM do orquestrador | Escolhe **quais** ações tomar e em que ordem | Não publica em tópico nem manda meta |
| Código do coordenador | Percebe eventos, guarda a memória, valida, executa, aplica regras, grava o registro | Não escolhe a estratégia, salvo quando a LLM falha ou atrasa |
| LLM do agente | Escolhe o próximo ponto do setor (uma chamada, sem laço) | Não decide objetos nem setores |
| `agente.py` | Executa ordens, converte detecções, relata, volta sozinho se perder o coordenador | Não altera o estado global |
| Nav2 | Caminho, desvio de obstáculos, velocidade | Não conhece a missão |

Os agentes dos robôs continuam simples (uma decisão por LLM). Dar a eles o mesmo laço ficou para depois.

### 3.2 Ferramentas

| Quem chama | Ferramenta | Recusada quando |
| --- | --- | --- |
| Orquestrador | `interpretar_pedido(objetos)` | Fora do primeiro turno, repetida, mais de 4 ou classe fora do COCO |
| Orquestrador | `atribuir_busca(robo, setores)` | Robô indisponível ou confirmando; setor inexistente, esgotado ou de outro robô |
| Orquestrador | `pedir_confirmacao(objeto_id, robo)` | Robô é o detector, já não viu o objeto, está indisponível ou confirmando, ou a busca pararia |
| Orquestrador | `retornar(motivo)` | Há objeto pendente, setor não esgotado e mais de 180 s restantes |
| Orquestrador | `esperar(motivo)` | Nunca |
| Agente | `proximo_ponto(ponto_id)` | Ponto visitado ou de outro setor |

### 3.3 Obrigações: o que as regras garantem

Ao fim de cada turno, inclusive se o Ollama estiver fora do ar, o código garante:

1. A lista de objetos está definida (primeiro turno): tabela português → COCO.
2. Todo objeto localizado tem confirmação em andamento, se houver robô elegível: o mais próximo.
3. Todo robô livre tem busca, se houver setor livre: o mais próximo.

No agente, resposta inválida ou além de 20 s leva ao ponto mais próximo.

**Fora da LLM (ADR-007):** relógio de 600 s, retorno forçado, tolerância de posição e "quem confirma é outro robô". A LLM não vê imagens; recebe texto.

### 3.4 Exemplo de turno (ilustrativo)

Evento: `robot2` localizou a mochila.

| Pedido ao modelo | Chamada da LLM | Resposta do código |
| --- | --- | --- |
| 1 | `pedir_confirmacao(1, "robot2")` | Recusada: robot2 é o detector; elegíveis: robot1, robot3 |
| 2 | `pedir_confirmacao(1, "robot3")` | Aceita |
| 3 | `atribuir_busca("robot1", ["setor_c"])` | Aceita |
| 4 | `esperar("aguardando confirmação")` | Turno encerrado |

### 3.5 Mensagens entre coordenador e agentes

JSON em `std_msgs/String`; os esquemas ficam em `missao.py`.

| Tópico | De → para | Campos principais |
| --- | --- | --- |
| `/missao/ordens` | coordenador → agentes | `id`, `robo`, `tipo` (`undock`, `buscar`, `confirmar`, `retornar`), `pontos`, `classes`, `objeto_id`, `alvo` |
| `/<ns>/agente/relato` | agente → coordenador | `robo`, `ordem_id`, `tipo` (`estado`, `ponto_visitado`, `avistamento`, `confirmacao`, `falha`, `acoplado`), `pose`; `confirmacao` leva `visto` ou `nao_visto` |
| `/missao/estado` | coordenador → agentes e supervisão | `rodada_ativa`, `retorno`, `t`, `t_restante`, `objetos`, `pontos`, `robos`, `ultima_decisao` |

Os três agentes assinam o mesmo tópico de ordens e executam só as que trazem o próprio nome. Os robôs não conversam entre si: a informação passa pelo coordenador, que recebe relatos processados, não imagens nem lidar.

## 4. Fluxo de uma rodada

### Passo 0: preparação (antes do relógio)

1. Sobem a simulação (ou os robôs), o AMCL e o Nav2 de cada robô, os três `yolo_node` e o Ollama.
2. Sobem coordenador, agentes e supervisão.
3. Cada agente cria o navigator, define a pose inicial do AMCL e espera os servidores de ação.

### Passo 1: pedido (t = 0, primeiro turno)

1. `coordenador.py --pedido "<texto>"` marca o instante zero.
2. O orquestrador chama `interpretar_pedido`. O que não couber nas classes COCO ou passar de 4 vira recusa.
3. O coordenador manda `undock` aos três.

### Passo 2: distribuição (mesmo turno)

1. O orquestrador chama `atribuir_busca` para cada robô.
2. Robô sem setor ao fim do turno recebe um por regra.
3. O navigator de cada agente executa `undock` e depois a busca.

### Passo 3: busca (os três em paralelo)

1. **LLM do agente:** `proximo_ponto`.
2. `goToPose`; o agente acompanha com `isTaskComplete()` e cancela se chegar ordem nova.
3. No ponto, `spin` de 360°.
4. Durante todo o trajeto, o `yolo_node` publica detecções. O nó de tópicos filtra as classes pedidas, descarta confiança abaixo de 0,5, funde avistamentos próximos e relata `avistamento`.
5. O agente relata `ponto_visitado` e repete até esgotar os setores. Meta que falha é tentada até 3 vezes.

A cada segundo, o coordenador aplica as regras e publica `/missao/estado`. O turno roda em outra thread para não parar esse ciclo.

### Passo 4: objeto localizado

1. O coordenador funde o avistamento e muda o objeto para `localizado`. Isso é um evento.
2. No turno, o orquestrador chama `pedir_confirmacao` com um robô elegível e pode reatribuir setores.
3. A ordem de confirmar sai em no máximo 41 s no pior caso (turno em andamento mais o seguinte).

### Passo 5: confirmação cruzada

1. O confirmador vai a um ponto a 1,0 m do objeto, voltado para ele; se o Nav2 recusar, tenta ±60°.
2. Espera 3 s e relata `visto` ou `nao_visto`.
3. `visto` a menos de 0,5 m: o objeto passa a `concluido`.
4. `nao_visto`: o objeto continua `localizado` e outro robô pode tentar. Com dois `nao_visto`, a localização é descartada.

```text
nao_encontrado ──(um robô vê)──► localizado ──(outro robô confirma)──► concluido
      ▲                               │
      └──(dois robôs não veem)────────┘
```

### Passo 6: demais eventos

Setor esgotado, objeto concluído, `nao_visto`, falha e agente indisponível ou de volta abrem turnos. O orquestrador decide o que fazer com os robôs livres.

### Passo 7: retorno

1. Gatilho por **regra**: todos concluídos, ou tempo restante ≤ tempo de volta do robô mais demorado + 60 s. O **orquestrador** pode antecipar, nas condições da tabela 3.2.
2. Tempo de volta: `distância em linha reta até a frente da doca × 1,5 / velocidade média + 30 s`.
3. Cada agente vai à **pose de aproximação** (cerca de 0,5 m da doca), executa `dock` e confere se acoplou; até 3 tentativas.
4. Cada agente relata `acoplado`. A rodada só vale com os três acoplados antes de 600 s.

### Durante toda a rodada: supervisão e registro

- `supervisao.py` transforma `/missao/estado` e as poses do AMCL em marcadores no RViz: robôs, docas, objetos por estado, pontos visitados, tempo e última decisão.
- O coordenador grava uma linha JSONL por evento, turno e chamada de ferramenta; `ros2 bag` grava os tópicos da missão.

## 5. Falhas e fallback

| Falha | Comportamento previsto |
| --- | --- |
| LLM inválida | O orquestrador recebe o motivo e corrige; o agente usa a regra |
| LLM lenta ou fora do ar | As regras cumprem as obrigações |
| Meta do Nav2 falha | 3 tentativas, relato e novo turno |
| Confirmador não vê o objeto | `nao_visto`; descarte após dois robôs |
| Coordenador cai | Agente sem `/missao/estado` por 10 s volta à doca |
| Ordem de retorno perdida | O agente segue o campo `retorno` do estado |
| Um agente cai | Após 10 s sem relato, seus setores são liberados. **O robô parado não volta sozinho**: exige reiniciar o agente |
| `dock` falha | Nova aproximação, até 3 vezes |
| PC ou rede cai | **Não coberto**: os agentes rodam no PC |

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
| Critério | Chamadas válidas, obrigações cumpridas sem regra e latência | Decidido |
| Interface | `/api/chat` com `tools` e mensagens `role: "tool"`, pela `urllib` | Decidido |
| Temperatura, contexto, raciocínio, `keep_alive` | Fixar no P2 | Em aberto |
| Framework de agentes | Nenhum (LangGraph rejeitado) | Decidido, ADR-008 e 010 |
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
- O mapa é conhecido; as posições dos objetos, não. Setores e pontos são medidos à mão no RViz, sem exploração por fronteiras.
- Supervisão numa janela do RViz; Foxglove só se o RViz pesar.

### 8.4 Números

| Parâmetro | Valor |
| --- | --- |
| Duração da rodada | 600 s (enunciado) |
| Tolerância de posição | 0,5 m (provisória) |
| Confiança mínima de detecção | 0,5 (provisória) |
| Tempo limite do turno | 20 s, com até 4 pedidos ao modelo (provisórios) |
| Tempo limite da LLM do agente | 20 s (provisório) |
| Decisões enviadas como memória | 5 |
| Espera na confirmação | 3 s |
| Distância de observação | 1,0 m, alternativas a ±60° |
| Margem de retorno | 60 s (provisória) |
| Janela do retorno antecipado | 180 s (provisória) |
| Tempo de acoplamento | 30 s |
| Fator de caminho sobre a linha reta | 1,5 |
| Sinal de vida perdido (coordenador ou agente) | 10 s |
| Tentativas por meta e por acoplamento | 3 |
| RTF mínimo (tempo simulado / tempo real) | 0,5; abaixo disso, Gazebo sem janela |
| Orçamento de código | cerca de 1.820 linhas, teto de 2.350 |

### 8.5 Alternativas de arquitetura rejeitadas

| Alternativa | Motivo |
| --- | --- |
| Código com roteiro fixo chamando a LLM | Não há agente orquestrador (ADR-010) |
| LLM decidindo cada meta de navegação | Latência de segundos e risco de não voltar a tempo |
| LLM sem regras | Resposta inválida ou lenta invalidaria a rodada |
| Tudo num processo, com threads | Três navigators no mesmo executor travariam |
| Mensagens `.msg` próprias | Exigem pacote `colcon`; JSON basta |
| LangGraph ou framework multiagente | Camada extra para quatro agentes |

## 9. Referências e o que se tirou delas

| Código lido (não executado) | O que se entendeu |
| --- | --- |
| `turtlebot4_simulator` (humble, `0ea4a60`) | O launch principal não declara `nav2` nem `localization`; usar o `turtlebot4_spawn.launch.py` três vezes. O robô nasce acoplado |
| `turtlebot4` (humble, `a6ee13b`) | Um navigator por namespace; `warehouse.yaml` é o mapa padrão; `startToPose`, `dock` e `undock` bloqueiam |
| `turtlebot4_tutorials`, `patrol_loop.py` | Nó de tópicos em thread própria; meta perto da doca antes do `dock` |
| `navigation2` (humble) | Cada robô tem `map_server` e `amcl` próprios; `/tf` é remapeado; `goToPose` e `spin` permitem acompanhar e cancelar |
| `yolo_ros` (`3fa2c09`) | C++ com ONNX Runtime; o launch do pacote não remapeia `/tf` |
| `vidal56/My_Turtle` (`1c6b344`, repositório do colega) | Só robô real, um por vez. Aproveitar a validação antes de agir, o modo sem movimento e as retentativas; não usar o `exec` do código da LLM |

| Texto | Ideia aproveitada |
| --- | --- |
| [Documentação do Ollama, tool calling](https://docs.ollama.com/capabilities/tool-calling) | Laço de agente com mensagens `role: "tool"` |
| [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Diferença entre fluxo definido em código e agente em que a LLM dirige as ferramentas |
| [Create 3, docking](https://iroboteducation.github.io/create3_docs/api/docking/) | O `dock` falha longe da doca |
| SMART-LLM | O coordenador decompõe a tarefa e aloca por robô |
| RoCo | Um agente por robô; plano inválido volta para revisão |
| Co-NavGPT | A LLM atribui regiões a cada robô |

**SMART-LLM, RoCo e Co-NavGPT só foram vistos por resultado de busca**, e o artigo original do YOLO não foi aberto. As páginas do Nav2, tf2, RViz, rosbag2 e Gazebo listadas em `docs/referencias.md` também não foram abertas.

## 10. Em aberto

**Dependem do enunciado ou do coordenador:** tolerância, objetos, local da prova, exigência de robô real, aceitação de LLM local, terceiro robô e prazo.

### Setores esgotados com objeto não encontrado (proposta, não aprovada)

**Problema.** Visitados todos os pontos, os robôs livres ficam parados até o retorno, com objetos faltando. Causas possíveis: o objeto nunca entrou no campo da câmera, ou entrou e a confiança ficou abaixo de 0,5.

**Proposta: segunda passada com alvos novos**, em duas fontes, nesta ordem:

1. **Pistas.** Durante a busca, guardar detecções das classes pedidas com confiança entre 0,25 e 0,5 (provisório). Uma pista não muda o estado do objeto. Na segunda passada, um robô vai a 1 m dela e observa; se a confiança chegar a 0,5, o objeto vira `localizado` e segue a confirmação normal. Exige limiar do `yolo_ros` de no máximo 0,25.
2. **Pontos de reserva.** Cada setor ganha, no YAML, pontos com vista diferente dos principais (atrás de prateleiras, cantos), visitados só nesta fase.

| Elemento | Proposta |
| --- | --- |
| Quem decide | O orquestrador, com a ferramenta `reabrir_busca(robo, alvo)` |
| Regra se a LLM falhar | Pista mais próxima; sem pistas, ponto de reserva mais próximo |
| Limite de tempo | Só vale o alvo que cabe em: ida + observação + volta + margem de 60 s |
| Fim | Sem alvo que caiba, retorno imediato (o desempate é o menor tempo) |
| Código | Estimativa de 80 linhas mais testes; muda S2 e S3 |

| Alternativa | Por que não agora |
| --- | --- |
| Repetir os mesmos pontos | Mesma vista, em geral o mesmo resultado |
| Calcular a área já vista (raios no mapa com o campo da câmera) e escolher pontos | Mais completo, porém mais código; avaliar se as rodadas mostrarem objetos fora de vista |
| Exploração por fronteiras | Serve a mapa desconhecido, e o nosso é conhecido |

### Lacunas de definição

1. Texto dos prompts.
2. Temperatura, contexto, raciocínio, `keep_alive` e paralelismo do Ollama: a fixar no P2.
3. CPU ou GPU para o Ollama: conferir no passo P0 da S1.
4. Como avistamentos se associam quando o pedido tem dois objetos da mesma classe.

## 11. Verificado e não verificado

**Verificado em 2026-11-30, por leitura:**

- Plano, specs, ADRs, enunciado transcrito e `docs/referencias.md`.
- Nomes dos nós e o caminho do `cmd_vel` em [`navigation_launch.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_bringup/launch/navigation_launch.py) e [`localization_launch.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_bringup/launch/localization_launch.py); o [`nav2.launch.py`](https://github.com/turtlebot/turtlebot4/blob/humble/turtlebot4_navigation/launch/nav2.launch.py) do TurtleBot 4 inclui o primeiro.
- `motion_control` assina `cmd_vel` e contém o comportamento de acoplamento no [código do simulador do Create 3](https://github.com/iRobotEducation/create3_sim/blob/humble/irobot_create_common/irobot_create_nodes/src/motion_control_node.cpp).
- Os métodos dos navigators usados ([`robot_navigator.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_simple_commander/nav2_simple_commander/robot_navigator.py), [`turtlebot4_navigator.py`](https://github.com/turtlebot/turtlebot4/blob/humble/turtlebot4_navigation/turtlebot4_navigation/turtlebot4_navigator.py)).

**Não verificado:** nenhuma execução; a lista de nós não foi conferida com `ros2 node list`, nem no robô real; se um modelo local sustenta o laço dentro dos limites; a distância em que o `dock` funciona; o `yolo_ros` não foi relido para este documento.
