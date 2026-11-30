# Referências da task 2

**Data:** 2026-11-30. Lista de documentação oficial, código de referência e artigos usados pelo plano (`docs/plano-task2.md`) e pelas specs (`docs/specs/`). A lista serve a pessoas, com uma ordem de leitura na seção 4, e a agentes de IA, que encontram arquivo:linha para conferir antes de implementar.

**Legenda de verificação** (vale para todas as tabelas):

| Marca | Significado |
|---|---|
| **lido** | o código ou a página foram abertos e lidos nesta pesquisa |
| **busca** | só o resultado de busca, sem abrir a página |
| **não aberto** | link canônico, não aberto nesta pesquisa |

Nenhum código de terceiros foi **executado**. Clones de leitura feitos em 2026-11-30 (`git clone --depth 1`), fora do repositório:

| Repositório | Ramo | Commit |
|---|---|---|
| `turtlebot4_simulator` | humble | `0ea4a60` (2025-03-06) |
| `turtlebot4` | humble | `a6ee13b` (2025-06-22) |
| `navigation2` | humble | — |
| `My_Turtle` | main | `1c6b344` |
| `yolo_ros` | main | `3fa2c09` (2026-11-19) |

## 1. Documentação oficial

| Assunto | Link | Para quê | Verificação |
|---|---|---|---|
| Simulador do TurtleBot 4 | https://turtlebot.github.io/turtlebot4-user-manual/software/turtlebot4_simulator.html | Pacotes, launch e mundos do Ignition Fortress | lido |
| Requisitos da simulação | https://turtlebot.github.io/turtlebot4-user-manual/software/simulation.html | "Recommended: PC with dedicated GPU", sem números | lido |
| Vários robôs | https://turtlebot.github.io/turtlebot4-user-manual/tutorials/multiple_robots.html | Namespaces e um spawn por robô; avisa que "not all functionality is currently fully supported in multi-robot simulation" | lido |
| TurtleBot 4 Navigator | https://turtlebot.github.io/turtlebot4-user-manual/tutorials/turtlebot4_navigator.html | `dock`, `undock`, `startToPose`, `getPoseStamped`, `setInitialPose` | lido |
| Navegação (SLAM, localização, Nav2) | https://turtlebot.github.io/turtlebot4-user-manual/tutorials/navigation.html | `localization.launch.py` e `nav2.launch.py` com `namespace` | lido |
| Sensores (OAK-D) | https://turtlebot.github.io/turtlebot4-user-manual/software/sensors.html | Câmera real (semana 2) | lido |
| Discovery Server | https://turtlebot.github.io/turtlebot4-user-manual/setup/discovery_server.html | Rede com vários robôs reais (F1) | lido na task 1 |
| Nav2 (Humble) | https://docs.nav2.org | Conceitos, parâmetros, multi-robô | não aberto |
| Nav2 sem coordenação multi-robô nativa | https://github.com/ros-planning/navigation2/issues/1245 | Confirma que a alocação entre robôs é nossa | busca |
| tf2 (Humble) | https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Tf2-Main.html | Transformar pontos entre frames | não aberto |
| RViz e Markers | https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/RViz-Main.html | `MarkerArray` da supervisão (S4) | não aberto |
| rosbag2 | https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html | `ros2 bag record` do registro (S4) | não aberto |
| Ollama: tool calling | https://docs.ollama.com/capabilities/tool-calling | Laço de ferramentas da LLM (S3) | lido |
| Gazebo Fortress | https://gazebosim.org/docs/fortress | Servidor sem janela (`ign gazebo -s`), criação de entidades | não aberto |

## 2. Código de referência

### 2.1 `turtlebot4_simulator` (ramo humble), base da S1

https://github.com/turtlebot/turtlebot4_simulator/tree/humble. Simulador: Ignition Fortress. Mundos: `depot`, `maze`, `warehouse`.

| Arquivo | Linhas | O que mostra |
|---|---|---|
| `turtlebot4_ignition_bringup/launch/turtlebot4_ignition.launch.py` | 26-40, 54-70 | Sobe o mundo e o 1º robô. **Não declara `nav2`, `slam` nem `localization`, e não repassa `model`**, embora o manual use `nav2:=true` nele. Por isso usamos o spawn para os 3 robôs |
| `turtlebot4_ignition_bringup/launch/ignition.launch.py` | 30-95 | Mundo. O `world` padrão é `warehouse` e o `model` padrão é `lite`. Sempre abre a GUI (`--gui-config`); não há opção sem janela |
| `turtlebot4_ignition_bringup/launch/turtlebot4_spawn.launch.py` | 33-57 | Argumentos: `rviz`, `use_sim_time` (true), `model` (standard), `namespace`, `localization`, `slam`, `nav2`, `x`, `y`, `z`, `yaw`, `param_file` |
| idem | 113-168 | A doca é criada junto, com o nome `<ns>/standard_dock`, deslocada 0,157 m e girada 180°: **o robô nasce acoplado** |
| idem | 240-268 | `localization` e `nav2` são incluídos com o `namespace`. O mapa é o padrão do `localization.launch.py` (`warehouse.yaml`) |
| `turtlebot4_ignition_bringup/launch/ros_ign_bridge.launch.py` | 160-205 | Tópicos da câmera: `oakd/rgb/preview/image_raw`, `.../depth`, `.../depth/points`, `.../camera_info` |

### 2.2 `turtlebot4` (ramo humble): navegação e navigator

https://github.com/turtlebot/turtlebot4/tree/humble

| Arquivo | Linhas | O que mostra |
|---|---|---|
| `turtlebot4_navigation/launch/localization.launch.py` | 28-50 | Argumentos `use_sim_time`, `namespace`, `params` e `map` (padrão `maps/warehouse.yaml`) |
| `turtlebot4_navigation/launch/nav2.launch.py` | 34-75 | `namespace` e `params_file`; `PushRosNamespace`; remapeia o `scan` dos costmaps |
| `turtlebot4_navigation/maps/` | — | `depot`, `maze` e `warehouse` (`.pgm` + `.yaml`) |
| `turtlebot4_navigation/turtlebot4_navigation/turtlebot4_navigator.py` | 55 | `TurtleBot4Navigator(namespace='')`: um navigator por robô |
| idem | 74, 162, 176, 221, 266 | `getPoseStamped`, `getDockedStatus`, `undock`, `dock`, `startToPose` |

### 2.3 `navigation2` (ramo humble): como o Nav2 multi-robô compartilha o mapa

https://github.com/ros-planning/navigation2/tree/humble/nav2_bringup/launch

| Arquivo | Linhas | O que mostra |
|---|---|---|
| `localization_launch.py` | 44, 52, 58, 63 | Cada robô tem **o próprio** `map_server` e `amcl` no namespace dele, todos com o mesmo arquivo de mapa; `/tf` é remapeado para `tf` relativo |
| `bringup_launch.py` | 54-55, 66-74 | Remapeamento de `tf` e reescrita do arquivo de parâmetros por namespace |
| `cloned_multi_tb3_simulation_launch.py` | — | Exemplo oficial de N robôs com o mesmo mapa (TurtleBot 3, Gazebo Classic): referência de desenho, não de uso |

### 2.4 Repositório do colega: `vidal56/My_Turtle`

https://github.com/vidal56/My_Turtle. Uma branch só (`main`), commit `1c6b344`, código lido por inteiro.

**Veredito:** o repositório é referência de **robô físico, um por vez**. Não tem simulação, câmera, percepção nem coordenação entre robôs. Para a semana 1 serve como piso de tamanho e por alguns padrões; para a semana 2, pelos scripts de subida no robô real.

| O que aproveitar | Onde | Para qual spec |
|---|---|---|
| Imagem base `ros:humble-ros-base` + `turtlebot4-navigation`, com `FASTDDS_BUILTIN_TRANSPORTS=UDPv4` | `docker/Dockerfile` l.1-6 | S1 |
| Namespace por variável (`ROBOT=N` → `/robotN`) e `-r __ns:=` | `scripts/env.sh` l.4-5, `scripts/llm.sh` l.11 | S1, S3 |
| Subir localização e Nav2 com nova tentativa, esperando `Managed nodes are active` | `scripts/up.sh` l.10-26 | F1/F4 |
| Validar a saída da LLM antes de agir (lista branca por AST, limite de comandos e de coordenadas) | `llm/validador.py` | S3 (a ideia; nós validamos JSON de ferramenta e não usamos `exec`) |
| Modo seco: validar e registrar sem mover (`parking_brake`) | `llm/natural_language_nav_sala.py` l.120 | S3 |
| Bateria baixa, dock com 3 tentativas, retomada | `patrol/patrol_corredor.py` l.141-206 | S3 (retorno) |

O que **não** aproveitar:

- `exec` de código gerado pela LLM (l.122);
- `nav2_sala.yaml` e `nav2_lab.yaml` idênticos, com `use_sim_time: True` para o robô real;
- dependências do notebook dele (`powerprofilesctl`, `BAT0`).

**Tamanho:** 26 arquivos, 1.564 linhas no total, cerca de 745 de Python e 100 de shell próprios.

### 2.5 `yolo_ros` (mgonzs13), base da S2

https://github.com/mgonzs13/yolo_ros. Ramo `main` (serve Humble e Jazzy), commit `3fa2c09` de 2026-11-19, código e README lidos.

| Fato | Onde | Consequência para nós |
|---|---|---|
| Desde 2026 é **C++ com ONNX Runtime**, sem `ultralytics` em tempo de execução. Um único `yolo_node` com plugins: detecção, rastreamento, 3D e depuração | `README.md` l.3-5 | Leve em CPU; o ONNX Runtime de CPU é baixado na compilação |
| O repositório inteiro é **MIT**. Os **pesos** da Ultralytics são **AGPL-3.0** | `LICENSE`; `README.md`, "License note" | Registrar no relatório |
| Compila com `colcon` (`rosdep install` + `colcon build`); também há imagem `mgons/yolo_ros:humble` | `README.md` l.35-56 | Entra na nossa imagem por `colcon build` de um commit fixo |
| Configuração toda num YAML: `cameras` (rgb, depth, info_topic) e `plugins` em ordem | `yolo_bringup/config/yolo.yaml` | Um YAML nosso por robô, ou `/**` com sobrescrita dos tópicos |
| `detection3d.target_frame` (padrão `base_link`) | `yolo_ros/src/plugins/detect_3d_plugin.cpp` l.53 | Usar `map` |
| Modelos YOLO26 em ONNX baixados do Hugging Face (`unileon-robotics/YOLO26-ONNX`) | `models.md` (pasta `docs` do repositório `yolo_ros`), l.41-59 | `yolo26n.onnx` para CPU; vocabulário COCO lido dos metadados |
| O padrão do provider é `cuda`, com retorno à CPU | `yolo.yaml` | Configurar a CPU explicitamente |
| O `yolo.launch.py` "não faz remapeamento de tópicos". O nó cria um `TransformListener` em `/tf` | `yolo_bringup/launch/yolo.launch.py`; `yolo_node.cpp` l.66 | **Não dá para usar o launch deles com namespace:** a TF de cada robô fica em `/robotN/tf`. O nosso launch cria o `Node` com `remappings=[('/tf','tf'),('/tf_static','tf_static')]`, como o Nav2 faz |
| Saída: `<cam>/detections_3d` (`yolo_msgs/DetectionArray`) | `README.md` l.247-260 | Os nomes exatos com namespace se conferem no portão da S2 |

### 2.6 Outros códigos

| Nome | Link | O que aproveitar | Verificação |
|---|---|---|---|
| depthai-ros (Luxonis) | https://github.com/luxonis/depthai-ros | Detecção espacial embarcada na OAK-D real (alternativa na F3) | lido (README) |
| turtlebot4_examples | https://index.ros.org/r/turtlebot4_examples/ | Exemplo oficial com OAK-D | busca |
| m-explore-ros2 | https://github.com/robo-friends/m-explore-ros2 | Exploração por fronteiras e fusão de mapas; só se os setores fixos não bastarem | busca |
| foxglove_bridge | https://docs.ros.org/en/humble/p/foxglove_bridge | Painel web, se o RViz pesar (S4) | busca |
| ROSA (NASA JPL) | https://github.com/nasa-jpl/rosa | Agente LangChain sobre ROS. Exemplos em ROS 1; não usamos | lido (README) |
| ROS-LLM (Auromix) | https://github.com/Auromix/ROS-LLM | Funções do robô como ferramentas, branch `ros2-humble` | busca |
| langgraph-supervisor | https://github.com/langchain-ai/langgraph-supervisor-py | Padrão supervisor; rejeitado no ADR-008 | busca |

## 3. Artigos

| Artigo | Link | O que leva para o desenho | Verificação |
|---|---|---|---|
| SMART-LLM: multi-robot task planning | https://arxiv.org/abs/2309.10062 · código https://github.com/SMARTlab-Purdue/SMART-LLM | Decompor a tarefa e alocar por capacidade do robô: modelo do coordenador | busca |
| RoCo: dialectic multi-robot collaboration | https://arxiv.org/abs/2307.04738 · código https://github.com/MandiZhao/robot-collab | Um agente por robô; plano inválido volta para revisão: modelo do validador e da confirmação | busca |
| Co-NavGPT | https://arxiv.org/abs/2310.07937 | A LLM atribui regiões (fronteiras) a cada robô: o mais próximo da nossa busca | busca |
| Survey de LLM em sistemas multi-robô (Li et al.) | https://arxiv.org/abs/2502.03814 | Taxonomia (alocação, planejamento, comunicação); alucinação e latência como riscos | busca (resumo) |
| CoMuRoS | https://arxiv.org/abs/2511.22354 | LLM gerente distribui subtarefas a agentes por robô | busca (task 1) |
| RobotFleet | https://arxiv.org/abs/2510.10379 | Planejamento central e agentes por robô | busca (task 1) |
| ROSA | https://arxiv.org/abs/2410.06472 | Agente LLM sobre ROS | busca (task 1) |
| YOLO (Redmon et al., 2016) | https://arxiv.org/abs/1506.02640 | Origem do detector de estágio único | não aberto |
| YOLO-World | https://arxiv.org/abs/2401.17270 | Vocabulário aberto; fica para depois (ADR-009) | busca |

## 4. Ordem de leitura humana

### Semana 1 (simulação)

| # | Ler | Por quê | Pronto quando |
|---|---|---|---|
| 1 | `docs/contexto/enunciado-task2.md` e `docs/plano-task2.md`, seções 1 a 4 | Saber o que é cobrado e o desenho | Consegue explicar o fluxo da rodada (seção 4.1 do plano) |
| 2 | Manual: Simulador → Vários robôs → Navegação | É o que a S1 usa, sem código nosso | Sabe o que `namespace`, `localization:=true` e `nav2:=true` sobem |
| 3 | `turtlebot4_spawn.launch.py`, linhas 33-57 e 113-168 (seção 2.1) | Ver que a doca nasce com o robô e de onde vem o mapa | Sabe por que o robô começa acoplado |
| 4 | Plano, seção 4.3, e `localization_launch.py` do Nav2 (seção 2.3) | Como 3 AMCL com o mesmo mapa formam o mesmo referencial | Explica `map → odom` por robô |
| 5 | README do `yolo_ros`: Usage e 3D Detection | Base da S2 | Sabe o que é `target_frame` e por que precisa de profundidade |
| 6 | Seção 5 deste arquivo (YOLO) | Saber o que o detector consegue e o que não consegue | Sabe por que o pedido precisa cair numa classe COCO |
| 7 | Ollama tool calling; resumo do SMART-LLM e do RoCo | Base da S3 | Sabe o que é uma chamada de ferramenta e por que ela é validada |
| 8 | Tutorial de RViz e Markers | Base da S4 | — |

### Semana 2 (robôs reais)

| # | Ler | Por quê |
|---|---|---|
| 1 | `docs/contexto/maquinas.md` inteiro, mais Discovery Server e Networking do manual | F1: rede com 3 robôs |
| 2 | Manual: Generate a map (SLAM) | F2: mapa da prova |
| 3 | Manual: Sensors (OAK-D) e README do depthai-ros | F3 |
| 4 | `scripts/up.sh` do My_Turtle (seção 2.4) | Subida com nova tentativa no robô real |

## 5. Explicações

### 5.1 O que é o YOLO e de onde vem o `yolo_ros`

**YOLO** ("You Only Look Once", Redmon et al., 2016) é uma família de detectores de objetos de estágio único. Uma rede convolucional recebe a imagem e devolve, numa passada só, caixas delimitadoras com classe e confiança. Os detectores anteriores, como o R-CNN, primeiro propunham regiões e depois classificavam cada uma. A linha mais usada hoje é a da Ultralytics (YOLOv8, YOLO11, YOLO26). Os modelos pré-treinados reconhecem as **80 classes do COCO**, por exemplo `bottle`, `cup`, `chair`, `backpack`, `sports ball`, `teddy bear`. As classes são fixas: um objeto fora da lista não é detectado, por mais claro que esteja na imagem.

O **`yolo_ros`** é um pacote de terceiros, de Miguel Ángel González-Santamarta (Universidad de León). Não é da Clearpath nem da Ultralytics. A versão atual (2026) roda modelos YOLO exportados para ONNX dentro de um nó C++ (`yolo_node`), com o ONNX Runtime na CPU ou na GPU.

O caminho de uma detecção até o mapa:

1. O nó assina a imagem RGB, a profundidade e o `camera_info` (parâmetros intrínsecos da câmera: distância focal `fx`, `fy` e centro óptico `cx`, `cy`) e sincroniza os três.
2. O plugin de detecção roda o modelo e produz as caixas 2D.
3. O plugin 3D pega a profundidade `Z` dos pixels dentro de cada caixa e retroprojeta pelo modelo pinhole: `X = (u − cx)·Z/fx`, `Y = (v − cy)·Z/fy`. Isso dá o ponto no frame da câmera.
4. O mesmo plugin transforma o ponto com tf2 até o `target_frame`. Com `target_frame: map` e a TF do robô certa, a saída `detections_3d` já vem em coordenadas do mapa. Isso cobre o requisito 2.

**O que ainda precisa ser validado** (portão da S2):

- se o modelo, treinado em fotos, detecta objetos **renderizados** pelo Gazebo;
- o FPS com 3 robôs na CPU do PC;
- os nomes de tópico com namespace;
- se a profundidade da câmera simulada (320×240) dá erro de posição menor que a tolerância.

### 5.2 Réplica do laboratório

Está no plano, seção 7.
