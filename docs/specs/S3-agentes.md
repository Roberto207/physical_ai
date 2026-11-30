# S3: coordenador, agentes por robô, memória e reasoning

**Status:** aprovada em 2026-11-30 (portão da skill `sdd`) · **Data:** 2026-11-30 · **Semana:** 1 (simulação) · **Depende de:** S1 e S2. A parte pura (P1) pode começar junto com a S2.

**Antes de implementar (pessoas e agentes):**

1. Ler `docs/contexto/AGENTES.md`.
2. Ler o plano (`docs/plano-task2.md`, seção 4 inteira).
3. Ler `docs/decisoes/ADR-007-llm-fora-do-laco-de-controle.md` e `docs/decisoes/ADR-008-processos-por-robo-e-coordenador.md`.
4. Ler `docs/referencias.md`, seções 1 (Ollama), 2.2, 2.4 e 3.
5. Rodar o modo `antes` da skill `basico-bem-feito`.
6. Nenhum comando desta spec foi executado. O modelo da LLM é escolhido no passo P2, com medição.

---

## Parte 1: Define

### 1.1 Objetivo

Executar uma rodada completa na simulação. Um pedido em linguagem natural vira até 4 objetos-alvo. Um coordenador e três agentes, um por robô, todos sobre a mesma LLM, fazem cinco coisas:

- distribuir a busca;
- registrar áreas visitadas e o estado de cada objeto;
- fazer outro robô confirmar cada objeto localizado, enquanto os demais continuam buscando;
- revisar o plano;
- trazer os três robôs de volta às docas antes de 10 min.

A spec cobre os requisitos 3 a 7 do enunciado.

### 1.2 Escopo

| Entra | Não entra |
|---|---|
| `missao.py` (parte pura): estados, memória, regras fixas, esquemas JSON, registro | Visão de supervisão (S4); o coordenador só publica `/missao/estado` |
| `llm.py`: cliente do Ollama com tool calling, validação e tempo limite | LLM fora do PC do laboratório; *fine-tuning* |
| `coordenador.py` e `agente.py` (processos ROS) | Exploração por fronteiras (`m-explore-ros2`) |
| `config/setores_warehouse.yaml` (setores e pontos de observação medidos no RViz) | Desvio ativo de outros robôs além do lidar |
| Registro JSONL de cada rodada | Robôs reais |

**Pronto quando:** R1 a R16 passam, com R5b e R12b. A verificação inclui três rodadas simuladas seguidas, com 2, 3 e 4 objetos, e os três robôs acoplados antes de 600 s em todas.

### 1.3 Requisitos (EARS)

**Arquitetura e LLM (requisito 3)**

| # | Requisito |
|---|---|
| R1 | O sistema DEVE rodar um processo `coordenador.py` e um processo `agente.py` por robô de `config/robos_sim.yaml`, todos usando o mesmo endereço e o mesmo modelo de LLM, definidos num único lugar. |
| R2 | QUANDO a LLM devolver uma chamada de ferramenta ENTÃO o sistema DEVE validá-la contra o esquema daquela ferramenta (nome, tipos, valores permitidos) antes de transformá-la em ordem. |
| R3 | SE a chamada de ferramenta for inválida, ou a LLM não responder em `TEMPO_LIMITE_LLM` (provisório: 20 s), ENTÃO o sistema NÃO DEVE executá-la, DEVE aplicar a regra determinística da mesma decisão (seção 2.4), registrando `origem: "regra"`, e DEVE descartar uma resposta que chegue depois desse prazo. |

**Pedido e distribuição (requisito 4)**

| # | Requisito |
|---|---|
| R4 | QUANDO `coordenador.py --pedido "<texto>"` iniciar uma rodada ENTÃO o sistema DEVE marcar o instante zero (t = 0) e converter o pedido, pela ferramenta `interpretar_pedido`, numa lista de 1 a 4 objetos com classe COCO. Nos 15 pedidos de `tests/pedidos.yaml`, a lista DEVE coincidir com a esperada em pelo menos 13. |
| R5 | SE a LLM marcar um objeto do pedido como `recusado`, ou, na regra de reserva, a descrição não casar com a tabela fixa português→COCO de `missao.py`, ENTÃO o sistema NÃO DEVE buscar aquele objeto e DEVE registrar a recusa com a descrição original. Os outros objetos do pedido continuam. |
| R5b | SE o pedido tiver mais de 4 objetos ENTÃO o sistema NÃO DEVE buscar os excedentes (do 5º em diante) e DEVE registrá-los como recusa. |
| R6 | QUANDO a lista de objetos estiver definida ENTÃO o sistema DEVE mandar `undock` aos três agentes e atribuir a cada robô pelo menos um setor, sem setor atribuído a dois robôs ao mesmo tempo. |
| R7 | QUANDO ocorrer um evento de revisão (objeto localizado, objeto concluído, setor esgotado, isto é, com todos os pontos visitados, ou relato `falha` do R11) ENTÃO o sistema DEVE chamar `revisar_plano` e aplicar a redistribuição validada. |

**Memória e comunicação (requisito 5)**

| # | Requisito |
|---|---|
| R8 | O sistema DEVE manter, para cada objeto, um dos estados `nao_encontrado`, `localizado` ou `concluido`, e, para cada ponto de observação, se já foi visitado, por qual robô e quando. |
| R9 | ENQUANTO houver uma rodada em andamento, o coordenador DEVE publicar o estado completo em `/missao/estado` pelo menos 1 vez por segundo. |

**Execução (requisito 6)**

| # | Requisito |
|---|---|
| R10 | O agente DEVE mandar ao Nav2 somente metas que sejam pontos de `config/setores_warehouse.yaml`, pontos de observação calculados por `missao.ponto_de_observacao` (inclusive as variantes a ±60°) ou a própria doca. |
| R11 | QUANDO uma meta falhar ENTÃO o agente DEVE tentar a mesma meta no máximo 3 vezes no total e, se a última tentativa falhar, relatar `falha` ao coordenador uma única vez. |

**Confirmação cruzada (requisito 7)**

| # | Requisito |
|---|---|
| R12 | QUANDO um objeto passar a `localizado` ENTÃO, em até 2 s, o coordenador DEVE mandar a ordem `confirmar` a um robô diferente do detector e que não esteja retornando. O detector e o terceiro robô NÃO DEVEM receber ordem nova por causa desse evento. |
| R12b | SE não houver robô elegível para confirmar ENTÃO o objeto DEVE continuar `localizado` e a confirmação DEVE ser pedida de novo no próximo evento de revisão. |
| R13 | QUANDO o robô confirmador relatar um avistamento da mesma classe a menos de `TOLERANCIA` da posição localizada ENTÃO o objeto DEVE passar a `concluido`, registrando detector, confirmador e o tempo desde o instante zero. |
| R14 | SE o confirmador for o mesmo robô que detectou ENTÃO o sistema NÃO DEVE marcar o objeto como `concluido`. |

**Retorno (requisitos 4 e 6, e a regra de validação)**

| # | Requisito |
|---|---|
| R15 | QUANDO todos os objetos estiverem `concluido`, ou o tempo restante (600 s − t) for menor ou igual a `missao.tempo_de_volta` do robô mais demorado mais `MARGEM_RETORNO` (provisória: 60 s), ENTÃO o coordenador DEVE, em até 1 s, ordenar `retornar` aos três agentes. Isso vale qualquer que seja a resposta da LLM. |
| R16 | O sistema DEVE gravar em `registros/<AAAA-MM-DD-HHMM>-rodada.jsonl` uma linha por evento (pedido, ordem, relato, decisão com origem `llm` ou `regra`, mudança de estado, acoplamento final), cada uma com o tempo desde o instante zero. |

**DEVE**

- Usar `robo.py` (S1) para criar o navigator e definir a pose inicial.
- Usar `missao.fundir` e `missao.avistamento_de` (S2).
- Manter tolerância, margens, velocidade média e tempos limite como constantes num único lugar (`missao.py`).

**NÃO DEVE**

- Executar texto ou código gerado pela LLM (`exec`/`eval`).
- Deixar a LLM mandar metas de navegação diretamente.
- Usar `waitUntilNav2Active()` (issue navigation2 #4350).

---

## Parte 2: Design

### 2.1 O que já existe pronto (inventário)

| Necessidade | Peça pronta | Fonte |
|---|---|---|
| Laço de ferramentas da LLM | API `/api/chat` do Ollama com `tools` e `tool_calls` | `docs/referencias.md` 1 (Ollama tool calling) |
| Desacoplar, ir a uma pose, girar, acoplar | `TurtleBot4Navigator`: `undock`, `startToPose`, `spin`, `isTaskComplete`, `getResult`, `cancelTask`, `dock` (os três últimos herdados do `BasicNavigator`) | `docs/referencias.md` 2.2 |
| Navigator, pose inicial, espera dos servidores | `robo.py` (S1) | S1 |
| Avistamento e fusão | `missao.avistamento_de` e `missao.fundir` (S2) | S2 |
| Padrão "validar antes de agir" e "modo seco" | `llm/validador.py` e `parking_brake` do colega (como ideia; aqui o esquema é JSON) | `docs/referencias.md` 2.4 |
| Desenho do coordenador, da verificação e da atribuição de regiões | SMART-LLM, RoCo, Co-NavGPT | `docs/referencias.md` 3 |

### 2.2 Arquivos

| Arquivo | Responsabilidade | Linhas (estimativa) |
|---|---|---|
| `missao.py` (ampliado) | Estado da rodada (objetos, pontos, robôs). Regras: `tempo_de_volta`, `deve_retornar`, `ponto_de_observacao`, `pode_confirmar`, `concluir`, e os fallbacks `distribuir_por_proximidade` e `proximo_ponto_mais_perto`. Esquemas e validação das ferramentas. Constantes | +200 |
| `llm.py` | `chamar(mensagens, ferramentas) -> chamada \| None`: POST no Ollama via `urllib` da biblioteca padrão, com tempo limite. Prompts do coordenador e do agente | ~90 |
| `coordenador.py` | Nó ROS. Recebe `--pedido` e assina os relatos. Timer de 1 Hz aplica as regras e publica `/missao/estado`. Chama a LLM numa thread para não travar o timer. Escreve o JSONL | ~180 |
| `agente.py` | `--robo robotN`. Um nó para tópicos, num executor em thread própria, e o `TurtleBot4Navigator` na thread principal. Executa as ordens, converte as detecções em avistamentos e relata | ~160 |
| `config/setores_warehouse.yaml` | Setores com nome e lista de pontos de observação (`x`, `y`) | ~30 |
| `tests/test_missao.py` (ampliado) | Regras, fallbacks e validação, inclusive com respostas gravadas da LLM | +120 |
| `tests/pedidos.yaml` | 15 pedidos de teste com a lista esperada, incluindo recusas e um pedido com mais de 4 objetos (R4, R5, R5b) | ~40 (dados) |

Orçamento: cerca de 780 linhas, com um teto de 1.100 sem nova justificativa. Referência parcial: o colega tem ~300 linhas de LLM com validador (`natural_language_nav_sala.py` + `validador.py`) para 1 robô e nenhuma coordenação. O que soma aqui é a coordenação de 3 robôs, a memória e as regras fixas, que nenhuma referência lida implementa.

### 2.3 Comunicação (contrato)

Toda mensagem é `std_msgs/String` com JSON. Os esquemas ficam em `missao.py`, que é a fonte única.

| Tópico | De → para | Campos principais |
|---|---|---|
| `/missao/ordens` | coordenador → agentes | `id`, `robo`, `tipo` (`undock`, `buscar`, `confirmar`, `retornar`), `pontos` (para `buscar`), `classes`, `objeto_id` e `alvo` (para `confirmar`) |
| `/<ns>/agente/relato` | agente → coordenador | `robo`, `ordem_id`, `tipo` (`estado`, `ponto_visitado`, `avistamento`, `confirmacao`, `falha`, `acoplado`), `pose`, conteúdo do tipo |
| `/missao/estado` | coordenador → S4 e quem mais quiser | `t` (s desde o zero), `t_restante`, `objetos[]`, `pontos[]`, `robos[]`, `ultima_decisao` |

### 2.4 Ferramentas da LLM e regras de reserva

| Quem | Ferramenta | Argumentos validados | Regra se for inválida ou passar do tempo limite |
|---|---|---|---|
| Coordenador | `interpretar_pedido` | `objetos`: 1 a 4 itens com `descricao` e `classe` ∈ COCO, ou `recusado` | Casar palavras do pedido com os nomes COCO (tabela fixa em português); sem casamento, a rodada recusa |
| Coordenador | `distribuir_setores` | Um mapa robô → setores; cada setor existe e não se repete | `distribuir_por_proximidade`: setor livre mais próximo da doca de cada robô |
| Coordenador | `pedir_confirmacao` | `objeto_id` localizado; `robo` ≠ detector e não retornando | O robô ≠ detector mais próximo do objeto |
| Coordenador | `revisar_plano` | O mesmo formato de `distribuir_setores`, só com setores ainda não esgotados | Manter o plano; redistribuir só o setor do robô que ficou ocioso |
| Coordenador | `retornar` | `motivo` | Só antecipa o retorno; o retorno forçado (R15) é sempre regra |
| Agente | `proximo_ponto` | `ponto_id` ∈ pontos ainda não visitados do setor dele | `proximo_ponto_mais_perto` |

Fórmulas fixas, com constantes provisórias medidas na S1:

- `tempo_de_volta = distância_euclidiana(pose, doca) × FATOR_CAMINHO / VELOCIDADE_MEDIA + T_ACOPLAR`, com `FATOR_CAMINHO = 1,5`, a velocidade média medida em `verificar.py --mover` e `T_ACOPLAR = 30 s`.
- `ponto_de_observacao`: o ponto a `DIST_OBSERVACAO = 1,0 m` do objeto, na reta até o confirmador, com orientação voltada para o objeto. Se o Nav2 recusar a meta, o agente tenta os ângulos ±60°.

### 2.5 Fluxo do agente numa ordem `buscar`

1. Escolhe o próximo ponto (LLM `proximo_ponto` ou a regra de reserva).
2. Executa `startToPose`.
3. No ponto, faz `spin` de 360° para observar.
4. Durante todo o trajeto, converte as detecções das classes pedidas em avistamentos, funde os próximos e relata `avistamento` (S2).
5. Relata `ponto_visitado` e repete até o setor esgotar ou chegar uma nova ordem. Uma ordem nova cancela a meta atual com `cancelTask`.

### 2.6 Três pilares de produção

| Pilar | Como a S3 atende |
|---|---|
| Identidade | Toda ordem e todo relato levam `robo` e `ordem_id`. Toda decisão leva `origem` (`llm`/`regra`) e, quando vier da LLM, o modelo e o hash do prompt |
| Observabilidade | `/missao/estado` a 1 Hz. O JSONL registra a latência de cada chamada da LLM e o número de respostas inválidas por rodada |
| Rastreabilidade | Todo `concluido` aponta para os dois avistamentos (detector e confirmador) que o justificam. Cada regra tem teste em `tests/test_missao.py`. As decisões de desenho estão nos ADR-007 e ADR-008 |

### 2.7 Passos

| Passo | O que fazer | Verificar antes de seguir |
|---|---|---|
| **P1, parte pura (sem ROS)** | `missao.py`: estado, regras, fallbacks e esquemas, com testes | `python -m pytest tests` no notebook: R2, R3 (validação), R8, R13, R14, R15 em unidade |
| **P2, LLM** | `llm.py`. No PC do lab, medir 2 ou 3 modelos do Ollama com tool calling (candidatos: `qwen2.5:7b`, `qwen3:4b`, `llama3.1:8b`) nos 15 pedidos de `tests/pedidos.yaml`, incluindo recusas | Escolher pela taxa de chamadas válidas e pela latência; registrar a tabela no documento de tarefa. Respostas reais gravadas viram casos de teste |
| **P3, agente** | `agente.py` com uma ordem de cada tipo, publicada à mão (`ros2 topic pub`) | R10, R11; o agente relata avistamentos com a S2 no ar |
| **P4, coordenador** | `coordenador.py` e `config/setores_warehouse.yaml` (pontos medidos no RViz) | R1, R4 a R9, R12, R16 com os três robôs |
| **P5, rodadas** | Rodadas com 2, 3 e 4 objetos; uma rodada com o Ollama desligado | Os três acoplados antes de 600 s; a rodada sem LLM termina por regras (R3, R15) |

### 2.8 Riscos

| Risco | Resposta |
|---|---|
| A latência da LLM come o tempo da rodada | A LLM nunca bloqueia o timer de regras; modelo menor; menos chamadas (só nos eventos de R7) |
| `TurtleBot4Navigator` e nó de tópicos no mesmo processo travam o executor | Desenho da seção 2.2 (executor em thread); se falhar, separar a assinatura das detecções num segundo processo por robô |
| Robôs se bloqueando num corredor | Setores disjuntos; ponto de observação a 1 m; falha vira evento de revisão (R7, R11) |
| O dock falha no 2º robô (issue #410) | O mesmo tratamento da S1; R11 limita as tentativas; o registro mostra a intervenção |

### 2.9 Fica para depois

| Item | Entra quando |
|---|---|
| Exploração por fronteiras | Os setores fixos deixarem objetos sem ser vistos nas rodadas de P5 |
| Prever a volta pelo caminho do Nav2 (`ComputePathToPose`) | O `tempo_de_volta` euclidiano errar mais que a margem |
| Mensagens `.msg` próprias | O JSON começar a causar erros que a validação não pega |
