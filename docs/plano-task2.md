# Plano de prosseguimento da task 2: busca colaborativa com três TurtleBots 4

**Data:** 2026-11-30 · **Status:** em vigor · **Enunciado:** `docs/contexto/enunciado-task2.md` (transcrição da imagem)

## 1. Resposta direta

A task 2 é feita em dois momentos:

| Momento | Objetivo | Pronto quando |
|---|---|---|
| **Semana 1: simulação** | Sistema completo funcionando no Gazebo, com 3 TurtleBots 4 no mundo `warehouse`, no PC do laboratório | Uma rodada simulada de 10 min com 2 a 4 objetos: os 3 robôs saem das docas, buscam, um detecta, outro confirma, e os 3 voltam às docas no prazo. A rodada deixa registro e aparece numa só visão no RViz |
| **Semana 2: robôs reais** | O mesmo sistema, sem reescrita, nos 3 robôs do INF | A mesma rodada no laboratório, com permissão para cada movimento, cronometrada e relatada |

A semana 1 é dividida em quatro specs, executadas nesta ordem:

| Spec | Arquivo | O que entrega |
|---|---|---|
| S1, mundo simulado | `docs/specs/S1-mundo-simulado.md` | Imagem Docker, mundo, 3 robôs com Nav2 e docas, objetos por rodada |
| S2, percepção | `docs/specs/S2-percepcao.md` | Detecção e posição dos objetos no frame `map` |
| S3, agentes e memória | `docs/specs/S3-agentes.md` | Coordenador, agente por robô, LLM, memória e regras |
| S4, supervisão e registro | `docs/specs/S4-supervisao-registro.md` | Visão única no RViz, registro da rodada e modelo de relatório |

As specs da semana 2 estão esboçadas na seção 8 e serão escritas no fim da semana 1, com o que a simulação ensinar.

## 2. Como usar este documento

Este plano é lido por pessoas e por agentes de IA. Ele faz o papel de *brainstorm* da skill `sdd`: mapeia o problema, as decisões e os riscos. O detalhe de cada parte (requisitos testáveis e desenho) fica nas specs.

Regras que valem para **toda** spec e todo passo de implementação:

1. **Básico bem feito.** Antes de codar, rodar o modo `antes` da skill `basico-bem-feito` (`.claude/skills/basico-bem-feito/SKILL.md`):
   - ler a documentação oficial e uma implementação de referência;
   - listar o que já existe pronto e usá-lo em vez de reescrever;
   - fixar o orçamento de linhas;
   - passos de até ~400 linhas de diff;
   - fechar com `git diff --stat` e as listas "Verificado" e "Não verificado".
2. **Documentação oficial.** O ramo `humble` de tudo. Cite a página ou o arquivo:linha no código quando um comando vier dela. As referências estão em `docs/referencias.md`.
3. **Referências de código.** Os launches oficiais do TurtleBot 4 e do Nav2, e o repositório do colega (https://github.com/vidal56/My_Turtle). A análise do repositório está em `docs/referencias.md`, seção 2.4. Incluir o oficial e mudar só o parâmetro; nunca copiar um launch oficial.
4. **Robô físico** (semana 2): guardrails de `docs/contexto/AGENTES.md`, seção 1. Nada que mova o robô, mexa em rede ou em firmware sem permissão explícita do Roberto.
5. **Notebook:** 7,4 GiB, sem Gazebo. Só edição e testes sem ROS (`docs/contexto/AGENTES.md`, seção 4).
6. **Documento por tarefa:** cada spec implementada fecha com `docs/tarefas/AAAA-MM-DD-<nome>.md` e uma linha em `docs/tarefas/README.md`.
7. **Spec cumprida sai do repositório.** Ela é reescrita como documento de tarefa e apagada, e o histórico fica no git.

## 3. Requisitos e entregas: quem cobre o quê

| # | Requisito (enunciado) | Spec | Como se verifica na semana 1 | O que muda na semana 2 |
|---|---|---|---|---|
| 1 | Mapa único; três robôs no mesmo referencial | S1 | Os 3 AMCL carregam o mesmo `warehouse.yaml`; a pose de cada robô no `map` bate com a do Gazebo | Mapa real completo da área da prova (F2) |
| 2 | Identificar objetos e estimar posição no mapa | S2 | Erro entre a posição estimada e a pose do objeto no YAML da rodada | Câmera OAK-D real (F3) |
| 3 | Coordenador + agente por robô; mesma LLM | S3 | 4 processos no ar; o registro mostra chamadas de ferramenta de cada um | Igual |
| 4 | Distribuir, revisar, decidir retorno | S3 | Registro de decisões com origem `llm` ou `regra` | Igual |
| 5 | Áreas visitadas e estados dos objetos | S3, S4 | `/missao/estado` e marcadores | Igual |
| 6 | Metas válidas para o Nav2, da saída ao reacoplamento | S1, S3 | `undock` → metas → `dock` com resultado `SUCCEEDED` nos 3 | Permissão por movimento (F4) |
| 7 | Outro robô confirma enquanto a busca continua | S3 | Registro: confirmador ≠ detector; os outros continuam buscando | Igual |
| 8 | Mapa, objetos, tempo e decisões numa visão | S4 | RViz com `rviz/missao.rviz` (a criar, S4) | RViz no PC do lab |

| Entrega | Como é produzida |
|---|---|
| 1. Código, configurações e instruções | Código das specs, e o guia de execução em `docs/guias/` (a criar no fim da S1) |
| 2. Diagrama | O diagrama da seção 4 deste plano, atualizado na S3 se o desenho mudar |
| 3. Demonstração completa | Rodada simulada (semana 1) e rodada real gravada (semana 2) |
| 4. Registro | JSONL e `ros2 bag` de cada rodada (S4) |
| 5. Relatório | Modelo criado na S4 e preenchido com as rodadas reais (F4) |

## 4. Arquitetura alvo

```mermaid
flowchart LR
  subgraph PC["PC do laboratório"]
    LLM["Ollama (LLM central,<br/>tool calling)"]
    C["coordenador.py<br/>agente orquestrador, memória<br/>e regras fixas"]
    A1["agente.py robot1"]
    A2["agente.py robot2"]
    A3["agente.py robot3"]
    RV["RViz: missao.rviz"]
    REG["registro JSONL + ros2 bag"]
    subgraph POR_ROBO["por namespace /robotN"]
      NAV["Nav2 + AMCL<br/>(mesmo mapa)"]
      YOLO["yolo_ros<br/>(detections_3d em map)"]
    end
  end
  SIM["Gazebo (semana 1)<br/>ou robô real (semana 2)"]
  C <-->|ferramentas| LLM
  A1 & A2 & A3 <-->|ferramentas| LLM
  C -->|/missao/ordens| A1 & A2 & A3
  A1 & A2 & A3 -->|/robotN/agente/relato| C
  C -->|/missao/estado, /missao/marcadores| RV
  C --> REG
  A1 -->|TurtleBot4Navigator| NAV
  YOLO -->|detecções| A1
  NAV <-->|scan, odom, tf, cmd_vel| SIM
  SIM -->|imagem, profundidade| YOLO
```

O mesmo diagrama vale para `robot2` e `robot3`; só as setas do `robot1` foram desenhadas.

### 4.1 Fluxo de uma rodada

Cada evento abre um **turno** do agente orquestrador: a LLM recebe o estado e todas as ferramentas, escolhe quais chamar, e o código valida, executa e devolve o resultado (ADR-010).

1. **Início.** `coordenador.py --pedido "<texto>"` dispara o relógio de 10 min. No primeiro turno, a LLM converte o pedido em até 4 classes COCO (`interpretar_pedido`). Pedido fora da lista vira recusa registrada.
2. **Saída das docas.** O coordenador ordena `undock` aos 3 agentes.
3. **Busca distribuída.** O orquestrador atribui setores (`atribuir_busca`). Cada agente percorre os pontos dos seus setores e, em cada ponto, gira para observar.
4. **Detecção e aviso.** Um avistamento de classe pedida muda o objeto para `localizado`, com a posição no `map`.
5. **Confirmação cruzada.** O orquestrador escolhe outro robô (`pedir_confirmacao`) para ir a um ponto de observação perto do objeto. A busca continua. Se o confirmador vê a mesma classe dentro da tolerância, o objeto passa a `concluido`; se dois robôs não o virem, a localização é descartada.
6. **Revisão.** Em qualquer turno, o orquestrador pode reatribuir setores, pedir confirmação, esperar ou retornar.
7. **Retorno.** Quando todos os objetos estão concluídos, quando o orquestrador decide (`retornar`) ou quando a **regra fixa** dispara: tempo restante ≤ tempo de volta do robô mais demorado + margem. Cada agente vai à frente da doca e executa `dock`. Se o coordenador parar de publicar, o agente retorna sozinho.

### 4.2 O que é da LLM e o que é regra fixa (ADR-007 e ADR-010)

| Decisão | Quem decide | Por quê |
|---|---|---|
| Quais classes o pedido significa | Orquestrador (LLM) | É linguagem natural |
| Qual ação tomar a cada evento: setores, confirmação, esperar, retorno antecipado | Orquestrador (LLM), validado; obrigação não cumprida no turno cai na regra | O enunciado pede reasoning da LLM; a regra cobre resposta inválida ou lenta |
| Qual robô confirma | Orquestrador, validado | O validador recusa robô não elegível, inclusive o detector |
| Ordem dos pontos dentro do setor (agente) | LLM do agente, com fallback "ponto mais próximo" | O agente é LLM (requisito 3) |
| Relógio, retorno forçado, tolerância | Regra fixa | Erro aqui zera a rodada (validação obrigatória) |
| Cada meta do Nav2 | Código (`TurtleBot4Navigator`) | A LLM fica fora do laço de controle |

### 4.3 Por que os três robôs ficam "no mesmo referencial"

O enunciado pede que os três robôs estejam no mesmo referencial. No ROS isso funciona assim:

- Cada robô tem a própria árvore de transformações (TF) no seu namespace (`/robot1/tf` etc.). O `nav2_bringup` remapeia `/tf` para `tf` relativo; ver `docs/referencias.md`, seção 2.3.
- O AMCL de cada robô estima a transformação `map → odom` daquele robô comparando o lidar com o mapa.
- Os três AMCL carregam **o mesmo arquivo de mapa** (mesma origem e mesma resolução). Por isso um ponto `(x, y)` no frame `map` é o mesmo lugar físico para os três.
- O `yolo_ros` de cada robô transforma a detecção para `map` usando a TF daquele robô. Por isso posições detectadas por robôs diferentes podem ser comparadas diretamente, e é isso que a confirmação cruzada faz.

## 5. Decisões tomadas

| Decisão | Motivo | Fonte |
|---|---|---|
| ROS 2 Humble em tudo | É o que roda nos robôs | ADR-001 (tag `task1-concluida`) |
| Simulação no PC do lab, mundo `warehouse` oficial | 3 câmeras renderizadas não cabem no notebook; o warehouse vem com mapa pronto | `docs/decisoes/ADR-006-simulacao-pc-do-lab-warehouse.md` |
| A LLM fora do laço de controle | O retorno no prazo não pode depender da latência da LLM | `docs/decisoes/ADR-007-llm-fora-do-laco-de-controle.md` |
| O orquestrador é um agente LLM com laço de ferramentas | A LLM dirige a missão; o código valida e impõe limites | `docs/decisoes/ADR-010-orquestrador-agente-llm.md` |
| Um coordenador e um agente por robô, com JSON em tópicos | Três `TurtleBot4Navigator` não convivem num processo | `docs/decisoes/ADR-008-processos-por-robo-e-coordenador.md` |
| `yolo_ros` como percepção, com portão de validação | Detecta, usa profundidade e transforma para `map`; o mesmo pipeline serve ao real | `docs/decisoes/ADR-009-yolo-ros-como-percepcao.md` |
| Primeiro o launch oficial como está; headless só se o RTF ficar ruim | Lei de Gall: primeiro o caminho simples de ponta a ponta | S1 |
| RViz antes de Foxglove | O RViz já vem no `turtlebot4_desktop`; o Foxglove fica se o RViz pesar | S4 |
| Setores e pontos em YAML medido no RViz | Gerar setores automaticamente a partir do mapa é código que a busca ainda não pediu | S3 |

## 6. Semana 1: simulação

### 6.1 Ordem e dependências

```text
S1 mundo simulado ──► S2 percepção ──► S3 agentes e memória ──► S4 supervisão e registro
      │                                     ▲
      └─────────── (S3 pode começar a parte pura, sem ROS, em paralelo com S2) ─┘
```

| Spec | Depende de | Portão de pronto (resumo; o completo está na spec) | Medir |
|---|---|---|---|
| S1 | nada | 3 robôs no warehouse; cada um sai da doca, vai a um ponto e volta | RTF (fator de tempo real) com 1, 2 e 3 robôs; CPU e RAM do PC |
| S2 | S1 | Portão do `yolo_ros` aprovado; objeto estimado no `map` com erro < 0,5 m por 2 robôs | FPS por robô; erro de posição |
| S3 | S1, S2 | Rodada simulada completa com os 3 reacoplados em < 10 min | Latência da LLM por chamada; tempo da rodada |
| S4 | S3 | Uma rodada visível no RViz e registrada em JSONL + bag | Tamanho do bag |

### 6.2 Orçamento total (estimativa)

O colega fez 1 robô físico, sem percepção nem coordenação, com cerca de 845 linhas de código próprio (`docs/referencias.md`, seção 2.4). Não há referência medível que faça tudo o que a task pede. A estimativa abaixo vem do escopo, e o detalhe e a justificativa estão em cada spec.

| Spec | Linhas de código (estimativa) | Teto sem nova justificativa |
|---|---|---|
| S1 | ~330 | 500 |
| S2 | ~270 | 400 |
| S3 | ~970 | 1.100 |
| S4 | ~250 | 350 |
| **Total** | **~1.820** | **~2.350** |

### 6.3 Árvore alvo ao fim da semana 1

Nenhum destes arquivos existe ainda. A spec indicada cria o arquivo, e a tabela de arquivos da spec é a fonte; esta árvore só resume.

```text
docker/Dockerfile                 S1 (+S2)  imagem única: simulação, yolo_ros e real
scripts/env.sh                    S1  docker run comum; domínio isolado da simulação
scripts/sim.sh                    S1  sobe mundo + 3 robôs
launch/sim.launch.py              S1  inclui os launches oficiais, um spawn por robô
config/robos_sim.yaml             S1  namespace e doca de cada robô (fonte única)
config/rodada_sim.yaml            S1  objetos da rodada: modelo Fuel, classe COCO, pose
robo.py                           S1  navigator por robô, pose inicial, espera dos servidores
verificar.py                      S1  checagens R2-R5 da S1 (com --mover para o ensaio)
objetos.py                        S1  remove e cria os objetos da rodada no Gazebo
config/yolo.yaml                  S2  pipeline do yolo_ros (detecção + 3D em map)
launch/percepcao.launch.py        S2  um yolo_node por namespace, com TF remapeada
medir_percepcao.py                S2  FPS e erro de posição por robô
missao.py                         S2+S3  parte pura: avistamentos, fusão, estado, regras, esquemas
llm.py                            S3  cliente Ollama e laço do turno do orquestrador
coordenador.py                    S3  memória, regras fixas, LLM, registro JSONL
agente.py                         S3  um processo por robô
config/setores_warehouse.yaml     S3  setores e pontos de observação
supervisao.py                     S4  MarkerArray a partir de /missao/estado
rviz/missao.rviz                  S4  visão única
scripts/gravar.sh                 S4  ros2 bag dos tópicos de missão
resumo.py                         S4  JSONL da rodada -> tabela Markdown
tests/                            S2-S4  testes sem ROS (missao, resumo)
docs/guias/rodada-simulada.md     S1-S4  instruções de execução (entrega 1)
docs/relatorio-modelo.md          S4  modelo do relatório (entrega 5)
```

## 7. Opção posterior: réplica do laboratório no Gazebo

**O que é.** O mapa do laboratório (`mapas/mapa_lab_novo.pgm` + `.yaml`) é uma grade de ocupação 2D. Cada pixel cobre 5 cm × 5 cm e vale livre, ocupado ou desconhecido, com origem em (-10,9; -5,24) m no frame `map`. O Gazebo simula física e câmera sobre geometria 3D em SDF, não sobre uma grade. A réplica converte a grade em paredes:

1. ler o `.pgm`;
2. separar os pixels ocupados;
3. agrupá-los em segmentos;
4. extrudar cada segmento até uma altura (por exemplo 0,5 m) como caixas ou malha num `.sdf`;
5. pôr docas e objetos nas poses do laboratório.

**Por que depois.** Cerca de 60% do `mapa_lab_novo` não está mapeado: faltariam paredes e os robôs simulados escapariam pelos buracos. A semana 2 precisa de qualquer jeito do mapa completo da área da prova (F2). Com ele pronto, a réplica deixa ensaiar a divisão de setores no mesmo referencial do robô real.

**Condição de entrada:** mapa completo da área da prova salvo em `mapas/`, e tempo sobrando depois da F2.

## 8. Semana 2: robôs reais (specs a escrever no fim da semana 1)

| Spec | Escopo | Riscos e pontos de partida |
|---|---|---|
| **F1: rede com 3 robôs** | O PC recebendo os dados dos 3 ao mesmo tempo; identificar o terceiro robô | **H1:** no Humble com `create3_republisher`, as rotas `nmcli` podem ser dispensáveis (`docs/contexto/maquinas.md`, seção 5). Hoje o PC fala com um robô por vez. Discovery Server com 3 ids (`ROS_DISCOVERY_SERVER` com os 3 IPs). Carga da Create 3 do `robot3` a 100% (25/11) |
| **F2: mapa e docas reais** | Mapa completo da área da prova; pose de cada doca; setores reais | `slam_toolbox` pelo manual; `config/robos_real.yaml` e `config/setores_lab.yaml` no formato das versões simuladas |
| **F3: percepção real** | A S2 com a câmera OAK-D real | Tópicos `oakd/rgb/preview/*` no robô; FPS pelo Wi-Fi; alternativa de detecção espacial embarcada (`depthai-ros`); objetos reais de classe COCO |
| **F4: ensaio completo** | Rodadas cronometradas, registro, relatório | Permissão do Roberto para cada movimento; velocidade padrão; uma pessoa perto de cada robô |

O que muda da simulação para o real sem mudar o código:

| Item | Simulação | Real |
|---|---|---|
| `use_sim_time` | `true` | `false` |
| Rede | `ROS_DOMAIN_ID` isolado, sem Discovery Server | Discovery Server por robô (`docs/contexto/maquinas.md`, seção 4) |
| Namespaces | `/robot1`, `/robot2`, `/robot3` | `/robot1`, `/robot3` e o do terceiro robô |
| Mapa, docas e setores | `config/*_sim.yaml`, `warehouse.yaml` | `config/*_real.yaml`, mapa da prova |

## 9. Riscos e mitigação

| Risco | Evidência | Mitigação | Spec |
|---|---|---|---|
| O launch principal do humble não declara `nav2`/`localization` | `turtlebot4_ignition.launch.py` linhas 26-40 (ramo humble, `0ea4a60`) | Mundo pelo `ignition.launch.py` e os 3 robôs pelo `turtlebot4_spawn.launch.py` | S1 |
| O 2º robô simulado não acha `amcl_pose` e o dock falha | Issue turtlebot4 #410 | `setInitialPose` por robô; spawns espaçados no tempo | S1 |
| RTF baixo com 3 câmeras | Fóruns; manual recomenda GPU dedicada | Medir com 1, 2 e 3 robôs; headless (`ign gazebo -s`) se preciso | S1 |
| `waitUntilNav2Active()` trava com namespace | Issue navigation2 #4350 | Esperar pelos servidores de ação, sem essa função | S3 |
| YOLO (fotos reais) não detecta objeto renderizado | Não testado | Portão da S2; escolher modelos Fuel com textura realista | S2 |
| Latência da LLM local | Ollama em CPU | Regras fixas (ADR-007); medir por chamada; modelo menor se preciso | S3 |
| Robôs colidindo entre si | O Nav2 vê os outros só pelo lidar | Setores disjuntos; ponto de confirmação a ≥ 1 m do objeto | S3 |
| AGPL-3.0 dos pesos Ultralytics | README do `yolo_ros` | Registrar no relatório; projeto acadêmico | S2 |

## 10. Perguntas em aberto

Estão em `docs/contexto/projeto.md`, seção 3. As que bloqueiam a semana 2:

- tolerância da confirmação;
- quais objetos;
- onde é a prova;
- se a LLM pode ser local;
- qual é o terceiro robô.

A semana 1 usa valores provisórios, todos num único lugar (`missao.py`, a criar), e eles são trocados quando a resposta chegar.

## 11. Efeito prático

- **Cada sessão de trabalho começa por uma spec,** não por este plano inteiro. Para agentes: ler `docs/contexto/AGENTES.md`, a spec da vez e a skill `basico-bem-feito`.
- **A semana 1 não depende de nenhum robô** e, portanto, de nenhuma permissão de movimento. A semana 2 depende da F1 (rede), que é o maior risco técnico. Por isso a hipótese H1 pode ser testada, só com leitura, assim que houver acesso aos robôs.
- **Banca e relatório:** este plano, os ADRs 006 a 009 e o diagrama da seção 4 já respondem "por que essa arquitetura", "o que é da LLM e o que é regra" e "como os três robôs compartilham o referencial".
