# S1: mundo simulado com três TurtleBots 4

**Status:** aprovada em 2026-11-30 (portão da skill `sdd`); R5 revisto no mesmo dia (pose de aproximação antes do `dock`), aguardando aprovação · **Data:** 2026-11-30 · **Semana:** 1 (simulação) · **Depende de:** nada

**Antes de implementar (pessoas e agentes):**

1. Ler `docs/contexto/AGENTES.md`, o plano (`docs/plano-task2.md`, seções 1 a 6) e `docs/decisoes/ADR-006-simulacao-pc-do-lab-warehouse.md`.
2. Rodar o modo `antes` da skill `basico-bem-feito`. As referências estão em `docs/referencias.md`, seções 2.1 a 2.4.
3. Nenhum comando desta spec foi executado até agora. Tudo o que está aqui foi lido no código e no manual, e cada passo confirma o que usa.

**Onde roda:** PC do laboratório. O notebook (7,4 GiB) não sobe o Gazebo.

---

## Parte 1: Define

### 1.1 Objetivo

Subir, no PC do laboratório, o mundo `warehouse` oficial com três TurtleBots 4 (modelo `standard`, com câmera) acoplados nas docas. Cada robô tem localização (AMCL) e Nav2 no próprio namespace, sobre o mesmo mapa. A spec também coloca no mundo os objetos de uma rodada. É a base em que S2, S3 e S4 rodam.

### 1.2 Escopo

| Entra | Não entra |
|---|---|
| Imagem Docker única, scripts de `docker run`, launch que inclui os launches oficiais | Percepção (S2), agentes (S3), visão de supervisão (S4) |
| `config/robos_sim.yaml` (fonte única de namespace e doca de cada robô) | Mundo `.sdf` próprio e réplica do laboratório (plano, seção 7) |
| Pose inicial do AMCL, verificação de tópicos, ensaio `undock → meta → dock` | Modo sem janela, exceto se o RTF com 3 robôs ficar abaixo de 0,5 (R9) |
| Objetos da rodada no Gazebo a partir de `config/rodada_sim.yaml` | Robôs reais (semana 2) |
| Medição de RTF, CPU e RAM; começo do guia de execução | |

**Pronto quando:** os requisitos R1 a R8, R10 e R11 passam (e R9, se se aplicar) no PC do laboratório e estão registrados no documento de tarefa.

### 1.3 Requisitos (EARS)

| # | Requisito |
|---|---|
| R1 | QUANDO a pose da doca de um robô for alterada apenas em `config/robos_sim.yaml` ENTÃO, na execução seguinte de `scripts/sim.sh`, o robô e a doca DEVEM nascer na nova pose, sem edição em nenhum outro arquivo. |
| R2 | QUANDO `scripts/sim.sh` for executado ENTÃO o sistema DEVE, em até 180 s de relógio, ter publicando em cada namespace `/robot1`, `/robot2` e `/robot3` os tópicos `scan`, `odom`, `oakd/rgb/preview/image_raw`, `oakd/rgb/preview/depth` e `oakd/rgb/preview/camera_info`, cada um com frequência maior que zero em `ros2 topic hz`. |
| R3 | QUANDO `scripts/sim.sh` for executado ENTÃO, em até 180 s de relógio, cada `<ns>/dock_status` DEVE publicar `is_docked: true`. |
| R4 | QUANDO `verificar.py` definir a pose inicial de um robô ENTÃO a pose em `<ns>/amcl_pose` DEVE ficar a no máximo 0,20 m e 10° da pose do robô no Gazebo, em até 30 s. |
| R5 | QUANDO `verificar.py --mover --robo <ns>` for executado com só esse robô em movimento ENTÃO, em até 120 s, o `undock`, a ida ao ponto de ensaio do robô (campo `ensaio` em `config/robos_sim.yaml`, a pelo menos 2 m da doca) e a volta à pose de aproximação da doca (campo `aproximacao`) DEVEM terminar com sucesso, e o `dock`, executado a partir da aproximação, DEVE deixar `is_docked: true`. |
| R5b | QUANDO `verificar.py --mover` for executado para os três robôs ao mesmo tempo ENTÃO o resultado do R5 DEVE valer para os três, em até 180 s. |
| R6 | QUANDO `objetos.py config/rodada_sim.yaml` for executado ENTÃO cada objeto listado DEVE existir no Gazebo a no máximo 0,05 m da pose (`x`, `y`) do arquivo. |
| R7 | SE `objetos.py` for executado com objetos de uma rodada anterior no mundo ENTÃO o sistema NÃO DEVE manter nem duplicar os objetos anteriores. |
| R8 | O documento de tarefa da S1 DEVE registrar, para 1, 2 e 3 robôs, a média em 60 s do RTF (`/world/warehouse/stats`), da %CPU total (`top`) e da RAM usada (`free -m`), com os robôs acoplados e o Nav2 ativo. |
| R9 | QUANDO `scripts/sim.sh --sem-janela` for executado ENTÃO nenhum processo de interface gráfica do Gazebo (`ign gazebo -g`) DEVE estar rodando, e R2 DEVE continuar valendo. |
| R10 | SE `scripts/sim.sh` for executado numa máquina com menos de 12 GiB de RAM total ENTÃO o sistema NÃO DEVE iniciar a simulação e DEVE sair com mensagem de erro. |
| R11 | ENQUANTO a simulação estiver no ar, os processos do contêiner DEVEM ter `ROS_LOCALHOST_ONLY=1` e `ROS_DOMAIN_ID=42` (os robôs reais usam 0), conferidos em `/proc/<pid>/environ`. |

A opção `--sem-janela` (R9) só é implementada se o RTF médio com 3 robôs ficar abaixo de 0,5 no passo P2. Acima disso, R9 não se aplica.

**DEVE**

- Incluir os launches oficiais (`ignition.launch.py`, `turtlebot4_spawn.launch.py`) com `IncludeLaunchDescription`, mudando só argumentos.
- Usar o `warehouse.yaml` que o `localization.launch.py` já carrega por padrão.
- Fixar a versão dos pacotes instalados no documento de tarefa (`dpkg -l | grep -E "turtlebot4|irobot|nav2"`).

**NÃO DEVE**

- Copiar nenhum launch, mundo ou arquivo de parâmetros oficial.
- Usar Discovery Server nem a rede dos robôs reais.
- Rodar `docker build` ou o Gazebo no notebook.

---

## Parte 2: Design

### 2.1 O que já existe pronto (inventário)

| Necessidade | Peça oficial | Como usar | Fonte |
|---|---|---|---|
| Mundo `warehouse` com GUI | `turtlebot4_ignition_bringup/launch/ignition.launch.py` | Incluir com `world:=warehouse` e `model:=standard` (o padrão dele é `lite`) | `docs/referencias.md` 2.1 |
| Robô com doca, ponte ROS↔Gazebo, AMCL e Nav2 num namespace | `turtlebot4_ignition_bringup/launch/turtlebot4_spawn.launch.py` | Incluir uma vez por robô: `namespace`, `x`, `y`, `yaw`, `model:=standard`, `localization:=true`, `nav2:=true`, `rviz:=false` | 2.1, linhas 33-57 e 240-268 |
| Robô começa acoplado | O mesmo spawn cria `<ns>/standard_dock` a 0,157 m | Nada a fazer; a pose do YAML é a do robô | 2.1, linhas 113-168 |
| Mapa do warehouse | `turtlebot4_navigation/maps/warehouse.yaml` (padrão do `localization.launch.py`) | Nada a fazer | 2.2 |
| Pose inicial, dock, undock, meta | `TurtleBot4Navigator(namespace=...)`: `setInitialPose`, `undock`, `startToPose`, `dock`, `getDockedStatus` | Um navigator por robô | 2.2 |
| Criar e remover entidades no Gazebo | `ros_ign_gazebo create` (o mesmo que o spawn usa) e o serviço `/world/<mundo>/remove` | Chamados por `objetos.py` | 2.1; Gazebo Fortress (a conferir no passo P3) |
| RTF | Tópico `/world/warehouse/stats` do Gazebo (`real_time_factor`) | `ign topic -e -t /world/warehouse/stats` | a conferir no passo P1 |
| Imagem base | `ros:humble-ros-base` (a mesma do colega e da task 1) | `FROM` | 2.4 |

### 2.2 Arquivos (todos a criar)

Estrutura plana, sem pacote `colcon` para o nosso código, como no ADR-004 da task 1. Os launches são chamados pelo caminho.

| Arquivo | Responsabilidade | Linhas (estimativa) |
|---|---|---|
| `docker/Dockerfile` | `ros:humble-ros-base` + `ros-humble-turtlebot4-simulator`, `ros-humble-irobot-create-nodes`, `ros-humble-turtlebot4-navigation`, `ros-humble-turtlebot4-desktop`, `ros-humble-nav2-simple-commander` (Ignition Fortress conforme o manual). Imagem única para simulação e real | ~20 |
| `scripts/env.sh` | `docker run` comum: `--network host --ipc host --init`, X11, `-v <repo>:/work`; `ROS_DOMAIN_ID` e `ROS_LOCALHOST_ONLY` da simulação; checagem de RAM (R10) | ~30 |
| `scripts/sim.sh` | Sobe `launch/sim.launch.py` no contêiner; `--sem-janela` só se R9 disparar | ~20 |
| `launch/sim.launch.py` | Lê `config/robos_sim.yaml`; inclui o mundo e um spawn por robô, espaçados por `TimerAction` | ~60 |
| `config/robos_sim.yaml` | `robot1`, `robot2`, `robot3` com `x`, `y` e `yaw` da doca, um ponto `ensaio` e a pose `aproximacao`, a cerca de 0,5 m da doca e de frente para ela (R5); poses provisórias até P2 confirmar o lugar livre e a distância em que o `dock` funciona | ~10 |
| `robo.py` | Rotinas ROS de um robô, reusadas pela S3: carregar `robos_sim.yaml`; criar o `TurtleBot4Navigator(namespace)`; definir a pose inicial; esperar os servidores de ação **sem** `waitUntilNav2Active()` (issue navigation2 #4350) | ~70 |
| `verificar.py` | CLI de verificação: sem `--mover` checa tópicos, doca e AMCL (R2 a R4); com `--mover` faz `undock → ensaio → aproximação → dock` (R5) | ~70 |
| `config/rodada_sim.yaml` | Objetos da rodada: `nome`, `classe` (COCO), `modelo` (URI do Fuel), `x`, `y`, `yaw` | ~15 |
| `objetos.py` | Remove os objetos da rodada anterior e cria os da rodada atual (R6, R7) | ~50 |
| `docs/guias/rodada-simulada.md` | Começo do guia de execução (entrega 1): construir a imagem, subir, verificar, pôr objetos | ~60 (doc) |

Orçamento de código: cerca de 330 linhas. Referência: o colega sobe 1 robô real com ~100 linhas de shell e 9 de Dockerfile, sem simulação nem objetos. O extra se justifica por 3 robôs, pose inicial por robô, verificação automática e objetos por rodada. Teto: 500 linhas sem nova justificativa.

### 2.3 Três pilares de produção

| Pilar | Como a S1 atende |
|---|---|
| Identidade | Todo tópico, ação e entidade do Gazebo leva o namespace do robô (`/robot2/...`, `robot2/standard_dock`). Os contêineres têm o rótulo `tb4.sim`. O documento de tarefa registra a versão dos pacotes |
| Observabilidade | `verificar.py` imprime, por robô, ✓ ou ✗ e o valor medido (frequência, distância do AMCL, resultado da ação). O RTF sai de `/world/warehouse/stats` |
| Rastreabilidade | Poses e objetos ficam só em YAML versionado. O documento de tarefa liga cada requisito R1 a R11 ao comando que o verificou |

### 2.4 Passos (cada um com até ~400 linhas de diff)

| Passo | O que fazer | Verificar antes de seguir |
|---|---|---|
| **P0** | No PC do lab: `nproc`, `free -g`, `lspci \| grep -i vga`, `nvidia-smi`. Ler a página de instalação do simulador e anotar os comandos exatos do Ignition Fortress | Anotar no documento de tarefa; decidir se o contêiner precisa de `--gpus all` (NVIDIA) ou `--device /dev/dri` (Intel ou AMD) |
| **P1** | `docker/Dockerfile`, `scripts/env.sh`, `scripts/sim.sh` e `launch/sim.launch.py` com **1 robô**, usando o launch oficial como está. Lei de Gall: primeiro o caminho simples de ponta a ponta | O robô aparece acoplado; R2 para `/robot1`; medir RTF, CPU e RAM. Conferir com `ros2 launch ... --show-args` se os argumentos do pacote apt batem com os do ramo lido |
| **P2** | `config/robos_sim.yaml` com 3 robôs, `robo.py` e `verificar.py`. Escolher as 3 poses de doca em área livre do mapa (RViz, "Publish Point") | R1 a R5b, R10, R11; RTF com 2 e 3 robôs (R8); se o 2º robô falhar no AMCL ou no dock (issue #410), aumentar o intervalo do `TimerAction` e conferir a pose inicial |
| **P3** | `config/rodada_sim.yaml` e `objetos.py`. Escolher 4 a 6 modelos do Fuel de classes COCO (candidatos: `chair`, `bottle`, `backpack`, `potted plant`, `suitcase`) | R6 e R7. A escolha final dos modelos depende do portão da S2 |
| **P4** | `docs/guias/rodada-simulada.md`, documento de tarefa e linha em `docs/tarefas/README.md` | Seguir o guia do zero num terminal novo |

### 2.5 Riscos

| Risco | Sinal | Resposta |
|---|---|---|
| O pacote apt é diferente do ramo lido | `--show-args` diverge | Seguir o pacote instalado; anotar a diferença em `docs/referencias.md` |
| 2º ou 3º robô sem `amcl_pose` ou sem dock (issue turtlebot4 #410) | R4 ou R5 falha só nos robôs 2 e 3 | Intervalo maior entre spawns; pose inicial repetida até o AMCL responder; registrar na issue se persistir |
| RTF baixo | R8 com 3 robôs < 0,5 | R9 (sem janela); reduzir a taxa da câmera só se a S2 continuar passando |
| O frame `map` não coincide com o mundo do Gazebo | R4 falha com erro constante | Medir o deslocamento e registrar; as poses do YAML passam a ser no `map` |
| Fuel fora do ar ou sem cache | `objetos.py` falha ao baixar | Baixar os modelos uma vez para uma pasta montada no contêiner |

### 2.6 Fica para depois

| Item | Entra quando |
|---|---|
| Réplica do laboratório no Gazebo | Houver o mapa completo da prova (F2) e tempo sobrando |
| Modo sem janela | O RTF com 3 robôs ficar abaixo de 0,5 |
| Mundo `.sdf` próprio | O `warehouse` impedir algum requisito |
| Chrony e sincronização de relógio | Semana 2, com robôs reais |
