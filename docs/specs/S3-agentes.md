# S3: agente orquestrador, agentes por robô, memória e reasoning

**Status:** aprovada em 2026-11-30; **revisão do mesmo dia (ADR-010 e correção de sete falhas) aguardando aprovação do texto** · **Data:** 2026-11-30 · **Semana:** 1 (simulação) · **Depende de:** S1 e S2. A parte pura (P1a e P1b) pode começar junto com a S2.

**Antes de implementar (pessoas e agentes):**

1. Ler `docs/contexto/AGENTES.md`.
2. Ler o plano (`docs/plano-task2.md`, seção 4 inteira).
3. Ler os ADRs em `docs/decisoes/`: 007 (regras fixas), 008 (processos) e 010 (orquestrador como agente).
4. Ler `docs/referencias.md`, seções 1 (Ollama), 2.2, 2.4 e 3.
5. Rodar o modo `antes` da skill `basico-bem-feito`.
6. Nenhum comando desta spec foi executado. O modelo da LLM é escolhido no passo P2, com medição.

---

## Parte 1: Define

### 1.1 Objetivo

Executar uma rodada completa na simulação. Um **agente orquestrador** (LLM com ferramentas, memória e laço) e três agentes de robô, todos sobre o mesmo modelo, fazem cinco coisas:

- distribuir a busca;
- registrar áreas visitadas e o estado de cada objeto;
- fazer outro robô confirmar cada objeto localizado, enquanto a busca continua;
- revisar o plano;
- trazer os três robôs de volta às docas antes de 10 min.

A spec cobre os requisitos 3 a 7 do enunciado.

### 1.2 Escopo

| Entra | Não entra |
|---|---|
| `missao.py` (parte pura): estados, memória, regras, validação, obrigações, esquemas JSON, registro | Visão de supervisão (S4); o coordenador só publica `/missao/estado` |
| `llm.py`: cliente do Ollama, laço do turno e tempos limite | LLM fora do PC do laboratório; *fine-tuning*; framework de agentes |
| `coordenador.py` e `agente.py` (processos ROS) | Exploração por fronteiras (`m-explore-ros2`) |
| Fallback para queda do coordenador ou de um agente | Queda do PC ou da rede |
| `config/setores_warehouse.yaml` (setores e pontos de observação medidos no RViz) | Revisita depois de esgotados os setores (em aberto, seção 3) |
| Registro JSONL de cada rodada | Robôs reais |

**Pronto quando:** R1 a R27 passam, com R5b e R12b. A verificação inclui três rodadas simuladas seguidas, com 2, 3 e 4 objetos, e os três robôs acoplados antes de 600 s em todas; uma rodada com o Ollama desligado; uma com o coordenador encerrado no meio; e uma com um agente encerrado no meio.

### 1.3 Termos

| Termo | Definição |
|---|---|
| Evento | `pedido`, `localizado`, `concluido`, `nao_visto`, `setor_esgotado`, `falha`, `agente_indisponivel`, `agente_disponivel` |
| Turno | Sequência de pedidos ao modelo que trata os eventos pendentes |
| Robô disponível | Com relato recente (R27) e sem retorno ordenado |
| Robô livre | Disponível e sem busca nem confirmação em andamento |
| Setor esgotado | Todos os pontos visitados |
| Setor livre | Não esgotado e não atribuído a um robô disponível em busca |
| Robô elegível para confirmar um objeto | Disponível; não é o detector; não está confirmando; não respondeu `nao_visto` para aquela localização; e sua saída da busca não deixa zero robô buscando enquanto houver objeto `nao_encontrado` e setor não esgotado |

### 1.4 Requisitos (EARS)

R1 a R16 mantêm a numeração de 2026-11-30; R17 a R27 entraram na revisão.

**Arquitetura e LLM (requisito 3)**

| # | Requisito |
|---|---|
| R1 | O sistema DEVE rodar um processo `coordenador.py` e um processo `agente.py` por robô de `config/robos_sim.yaml`, todos usando o mesmo endereço e o mesmo modelo de LLM, definidos num único lugar. |
| R2 | QUANDO a LLM devolver uma chamada de ferramenta ENTÃO o sistema DEVE validá-la contra o esquema e contra o estado atual, com as condições da seção 2.4, antes de executá-la. |
| R3 | SE uma chamada do orquestrador for inválida ENTÃO o sistema NÃO DEVE executá-la e DEVE devolver o motivo ao modelo no mesmo turno. SE a chamada `proximo_ponto` de um agente for inválida ou não chegar em `TEMPO_LIMITE_LLM` ENTÃO o agente DEVE aplicar a regra de reserva, com `origem: "regra"`. Resposta que chegue depois do prazo DEVE ser descartada. |

**Turno do orquestrador (requisitos 3 e 4)**

| # | Requisito |
|---|---|
| R17 | QUANDO houver evento pendente, nenhum turno em andamento e retorno não ordenado ENTÃO o coordenador DEVE iniciar um turno em até 1 s, enviando o estado, os eventos pendentes, as últimas `ULTIMAS_DECISOES` decisões e todas as ferramentas do orquestrador. Eventos que cheguem durante o turno DEVEM ir para o seguinte. |
| R18 | ENQUANTO um turno estiver em andamento, o sistema DEVE devolver ao modelo o resultado de cada chamada e pedir a próxima, até a ferramenta `esperar`, uma resposta sem chamada, `MAX_CHAMADAS_TURNO` pedidos ao modelo ou `TEMPO_LIMITE_TURNO`. |
| R19 | QUANDO um turno terminar por qualquer motivo, inclusive LLM indisponível, o sistema DEVE cumprir por regra as obrigações ainda pendentes (seção 2.5), registrando `origem: "regra"`. As ações já aceitas no turno DEVEM ser mantidas. |

**Pedido e distribuição (requisito 4)**

| # | Requisito |
|---|---|
| R4 | QUANDO `coordenador.py --pedido "<texto>"` iniciar uma rodada ENTÃO o sistema DEVE marcar o instante zero (t = 0), abrir o primeiro turno e obter pela ferramenta `interpretar_pedido` uma lista de 1 a 4 objetos com classe COCO. Nos 15 pedidos de `tests/pedidos.yaml`, a lista da LLM DEVE coincidir com a esperada em pelo menos 13. |
| R5 | SE a LLM marcar um objeto do pedido como `recusado`, ou, na regra de reserva, a descrição não casar com a tabela fixa português→COCO de `missao.py`, ENTÃO o sistema NÃO DEVE buscar aquele objeto e DEVE registrar a recusa com a descrição original. Os outros objetos continuam; se todos forem recusados, a rodada DEVE encerrar sem `undock`. |
| R5b | SE o pedido tiver mais de 4 objetos ENTÃO o sistema NÃO DEVE buscar os excedentes (do 5º em diante) e DEVE registrá-los como recusa. |
| R6 | QUANDO a lista de objetos tiver pelo menos um objeto ENTÃO o sistema DEVE mandar `undock` aos três agentes. Nenhum setor DEVE ficar atribuído a dois robôs ao mesmo tempo. |
| R7 | SE uma confirmação, pedida pela LLM ou pela regra, for para um robô não elegível (seção 1.3) ENTÃO o sistema NÃO DEVE ordená-la. |

**Memória e comunicação (requisito 5)**

| # | Requisito |
|---|---|
| R8 | O sistema DEVE manter, para cada objeto, um dos estados `nao_encontrado`, `localizado` ou `concluido`, e, para cada ponto de observação, se já foi visitado, por qual robô e quando. |
| R9 | ENQUANTO houver uma rodada em andamento, o coordenador DEVE publicar o estado completo em `/missao/estado` pelo menos 1 vez por segundo, inclusive durante um turno. |

**Execução (requisito 6)**

| # | Requisito |
|---|---|
| R10 | O agente DEVE mandar ao Nav2 somente metas que sejam pontos de `config/setores_warehouse.yaml`, pontos de observação de `missao.ponto_de_observacao` (inclusive as variantes a ±60°) ou a pose de aproximação da própria doca. |
| R11 | QUANDO uma meta falhar ENTÃO o agente DEVE tentar a mesma meta no máximo 3 vezes no total e, se a última falhar, relatar `falha` uma única vez. |
| R20 | QUANDO chegar uma ordem nova durante uma meta ou um giro ENTÃO o agente DEVE cancelar a tarefa e iniciar a nova ordem em até 2 s. `undock` e `dock` NÃO DEVEM ser interrompidos; a ordem nova começa quando terminarem. |

**Confirmação cruzada (requisito 7)**

| # | Requisito |
|---|---|
| R12 | QUANDO um objeto passar a `localizado` e houver robô elegível ENTÃO a ordem `confirmar` DEVE sair em até 2 × `TEMPO_LIMITE_TURNO` + 1 s. Essa ordem NÃO DEVE alterar as ordens dos outros robôs. |
| R12b | SE não houver robô elegível ENTÃO o objeto DEVE continuar `localizado` e a confirmação DEVE ser reavaliada em cada turno seguinte. |
| R13 | QUANDO o confirmador relatar a mesma classe a menos de `TOLERANCIA` da posição localizada ENTÃO o objeto DEVE passar a `concluido`, registrando detector, confirmador e o tempo desde o instante zero. |
| R14 | SE o confirmador for o mesmo robô que detectou ENTÃO o sistema NÃO DEVE marcar o objeto como `concluido`. |
| R21 | QUANDO o confirmador passar `TEMPO_OBSERVACAO` no ponto de observação, voltado para o objeto, sem avistamento da classe a menos de `TOLERANCIA`, ENTÃO ele DEVE relatar `confirmacao` com resultado `nao_visto`, e o coordenador DEVE manter o objeto `localizado`, liberar o robô e gerar o evento `nao_visto`. |
| R22 | QUANDO dois robôs diferentes tiverem relatado `nao_visto` para a mesma localização ENTÃO o objeto DEVE voltar a `nao_encontrado`, e avistamentos da classe a menos de `TOLERANCIA` daquela posição DEVEM ser ignorados até o fim da rodada. |

**Retorno (requisitos 4 e 6, e a regra de validação)**

| # | Requisito |
|---|---|
| R15 | QUANDO todos os objetos estiverem `concluido`, ou o tempo restante (600 s − t) for menor ou igual a `missao.tempo_de_volta` do robô mais demorado mais `MARGEM_RETORNO`, ENTÃO o coordenador DEVE, em até 1 s, ordenar `retornar` aos três agentes, encerrar o turno em andamento e não abrir outros. Isso vale qualquer que seja a resposta da LLM. |
| R23 | ENQUANTO o retorno não estiver ordenado, a ferramenta `retornar` DEVE ser oferecida em todo turno. SE a LLM a chamar havendo objeto não concluído, setor não esgotado e tempo restante maior que `JANELA_RETORNO_ANTECIPADO` ENTÃO o sistema DEVE recusar. |
| R24 | QUANDO o agente tiver de retornar ENTÃO ele DEVE ir à pose de aproximação da sua doca e só então executar `dock`; SE o robô não ficar acoplado, DEVE repetir aproximação e `dock`, no máximo 3 vezes no total, relatando `falha` na última. Um robô já acoplado relata `acoplado` sem se mover. |

**Fallback**

| # | Requisito |
|---|---|
| R25 | ENQUANTO `/missao/estado` indicar `retorno`, o agente não acoplado DEVE estar executando o retorno, mesmo sem ter recebido a ordem. |
| R26 | SE o agente, com a rodada em andamento, ficar `TEMPO_SEM_COORDENADOR` sem receber `/missao/estado` ENTÃO ele DEVE iniciar o retorno. |
| R27 | ENQUANTO estiver em execução, inclusive antes do início da rodada, cada agente DEVE publicar o relato `estado` pelo menos 1 vez por segundo. SE, durante uma rodada, o coordenador ficar `TEMPO_SEM_AGENTE` sem relato de um agente ENTÃO DEVE marcá-lo indisponível, liberar seus setores e sua confirmação e gerar o evento. Quando os relatos voltarem, o robô volta a ficar disponível. |

**Registro**

| # | Requisito |
|---|---|
| R16 | O sistema DEVE gravar em `registros/<AAAA-MM-DD-HHMM>-rodada.jsonl` uma linha por evento: pedido, ordem, relato (exceto o `estado` periódico), turno (duração e número de pedidos ao modelo), chamada de ferramenta (aceita ou recusada com o motivo, e latência), decisão com origem `llm` ou `regra`, mudança de estado e acoplamento final, cada uma com o tempo desde o instante zero. |

**DEVE**

- Usar `robo.py` (S1) para criar o navigator e definir a pose inicial.
- Usar `missao.fundir` e `missao.avistamento_de` (S2).
- Manter as constantes da seção 2.4 num único lugar (`missao.py`).

**NÃO DEVE**

- Executar texto ou código gerado pela LLM (`exec`/`eval`).
- Deixar a LLM mandar metas de navegação diretamente.
- Usar `waitUntilNav2Active()` (issue navigation2 #4350).
- Usar `startToPose` no agente: ele só devolve o controle no fim da meta e impede o R20.

---

## Parte 2: Design

### 2.1 O que já existe pronto (inventário)

| Necessidade | Peça pronta | Fonte |
|---|---|---|
| Laço do agente | API `/api/chat` do Ollama com `tools`, `tool_calls` e mensagens `role: "tool"` | [Tool calling, "Agent loop"](https://docs.ollama.com/capabilities/tool-calling) |
| Desacoplar, ir a uma pose, girar, cancelar, acoplar | `TurtleBot4Navigator`: `undock`, `goToPose`, `spin`, `isTaskComplete`, `getResult`, `cancelTask`, `dock` (`goToPose` até `cancelTask` herdados do `BasicNavigator`) | `docs/referencias.md` 2.2; [`robot_navigator.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_simple_commander/nav2_simple_commander/robot_navigator.py) |
| Nó de tópicos em thread própria e meta perto da doca antes do `dock` | `patrol_loop.py` oficial | [`patrol_loop.py`](https://github.com/turtlebot/turtlebot4_tutorials/blob/humble/turtlebot4_python_tutorials/turtlebot4_python_tutorials/patrol_loop.py) |
| Condição do acoplamento | A ação falha se o robô estiver longe da doca | [Create 3, docking](https://iroboteducation.github.io/create3_docs/api/docking/) |
| Navigator, pose inicial, espera dos servidores | `robo.py` (S1) | S1 |
| Avistamento e fusão | `missao.avistamento_de` e `missao.fundir` (S2) | S2 |
| Plano inválido volta para revisão | RoCo (visto só por busca) | `docs/referencias.md` 3 |
| Validar antes de agir e modo seco | `llm/validador.py` e `parking_brake` do colega (como ideia; aqui o esquema é JSON) | `docs/referencias.md` 2.4 |

### 2.2 Arquivos

| Arquivo | Responsabilidade | Linhas (estimativa) |
|---|---|---|
| `missao.py` (ampliado) | Estado da rodada. Regras: `tempo_de_volta`, `deve_retornar`, `ponto_de_observacao`, `elegivel`, `concluir`, `obrigacoes_pendentes`. Esquemas e validação das ferramentas. Constantes | +240 |
| `llm.py` | `chamar(mensagens, ferramentas, tempo_limite)`: POST no Ollama via `urllib`. `executar_turno(chamar, contexto, ferramentas, executar)`: o laço do R18, testável com modelo falso. Prompts | ~140 |
| `coordenador.py` | Nó ROS. Recebe `--pedido`, assina relatos, mantém a fila de eventos. Timer de 1 Hz aplica as regras e publica `/missao/estado`. O turno roda numa thread; leitura e escrita do estado usam o mesmo lock. Escreve o JSONL | ~200 |
| `agente.py` | `--robo robotN`. Nó de tópicos num executor em thread própria (relato periódico e vigia do coordenador) e o `TurtleBot4Navigator` na thread principal | ~200 |
| `config/setores_warehouse.yaml` | Setores com nome e lista de pontos de observação (`x`, `y`) | ~30 |
| `tests/test_missao.py` (ampliado) e `tests/test_llm.py` | Regras, validação, obrigações e o laço do turno com respostas gravadas | +160 |
| `tests/pedidos.yaml` | 15 pedidos com a lista esperada, incluindo recusas e um com mais de 4 objetos | ~40 (dados) |

Orçamento: cerca de 970 linhas, com teto de 1.100 sem nova justificativa. Eram 780 antes da revisão; o acréscimo é o laço do turno, o tratamento de `nao_visto` e o fallback. Referência parcial: o colega tem ~300 linhas de LLM com validador para 1 robô e nenhuma coordenação.

### 2.3 Comunicação (contrato)

Toda mensagem é `std_msgs/String` com JSON. Os esquemas ficam em `missao.py`, que é a fonte única.

| Tópico | De → para | Campos principais |
|---|---|---|
| `/missao/ordens` | coordenador → agentes | `id`, `robo`, `tipo` (`undock`, `buscar`, `confirmar`, `retornar`), `pontos` (para `buscar`), `classes`, `objeto_id` e `alvo` (para `confirmar`) |
| `/<ns>/agente/relato` | agente → coordenador | `robo`, `ordem_id`, `tipo` (`estado`, `ponto_visitado`, `avistamento`, `confirmacao`, `falha`, `acoplado`), `pose`, conteúdo do tipo (`confirmacao` leva `resultado`: `visto` ou `nao_visto`) |
| `/missao/estado` | coordenador → agentes, S4 e quem mais quiser | `rodada_ativa`, `retorno`, `t`, `t_restante`, `objetos[]`, `pontos[]`, `robos[]`, `ultima_decisao` |

### 2.4 Ferramentas e constantes

| Quem | Ferramenta | Condições de validade | Efeito |
|---|---|---|---|
| Orquestrador | `interpretar_pedido(objetos)` | Só no primeiro turno e uma vez; 1 a 4 itens com `descricao` e `classe` ∈ COCO, ou `recusado` | Define a lista; dispara o `undock` |
| Orquestrador | `atribuir_busca(robo, setores)` | Lista definida; robô disponível e não confirmando; setores existentes, não esgotados e não atribuídos a outro robô em busca | Substitui os setores do robô e envia `buscar` |
| Orquestrador | `pedir_confirmacao(objeto_id, robo)` | Objeto `localizado` sem confirmação em andamento; robô elegível | Libera os setores do robô e envia `confirmar` |
| Orquestrador | `retornar(motivo)` | R23 | Retorno dos três |
| Orquestrador | `esperar(motivo)` | Sempre válida | Encerra o turno |
| Agente | `proximo_ponto(ponto_id)` | Ponto não visitado dos setores do robô | Define a próxima meta. Reserva: `proximo_ponto_mais_perto` |

| Constante | Valor provisório |
|---|---|
| `TEMPO_LIMITE_TURNO` | 20 s |
| `MAX_CHAMADAS_TURNO` | 4 pedidos ao modelo |
| `ULTIMAS_DECISOES` | 5 |
| `TEMPO_LIMITE_LLM` (agente) | 20 s |
| `TOLERANCIA` | 0,5 m |
| `TEMPO_OBSERVACAO` | 3 s (a S2 exige detecção em até 2 s) |
| `DIST_OBSERVACAO` | 1,0 m |
| `MARGEM_RETORNO` | 60 s |
| `JANELA_RETORNO_ANTECIPADO` | 180 s |
| `FATOR_CAMINHO` | 1,5 |
| `T_ACOPLAR` | 30 s |
| `VELOCIDADE_MEDIA` | medida no passo P3 |
| `TEMPO_SEM_COORDENADOR` e `TEMPO_SEM_AGENTE` | 10 s |

Fórmulas fixas:

- `tempo_de_volta = distância_euclidiana(pose, aproximação da doca) × FATOR_CAMINHO / VELOCIDADE_MEDIA + T_ACOPLAR`.
- `ponto_de_observacao`: o ponto a `DIST_OBSERVACAO` do objeto, na reta até o confirmador, voltado para o objeto. Se o Nav2 recusar a meta, o agente tenta ±60°.

### 2.5 O turno do orquestrador

1. Monta as mensagens: instrução do sistema, estado atual (tempo, objetos, robôs, setores), eventos pendentes e últimas decisões. O histórico não passa de um turno para outro.
2. Pede a resposta ao modelo com todas as ferramentas.
3. Para cada chamada: valida contra o estado daquele instante, executa se válida e anexa a mensagem `role: "tool"` com o resultado ou o motivo da recusa.
4. Repete até um dos limites do R18.
5. Cumpre as obrigações pendentes, nesta ordem:

| Obrigação | Regra |
|---|---|
| Lista de objetos definida (primeiro turno) | Tabela português → COCO; sem casamento, recusa |
| Cada objeto `localizado` sem confirmação tem uma, se houver robô elegível | Robô elegível mais próximo do objeto |
| Cada robô livre tem busca, se houver setor livre | `distribuir_por_proximidade` |

Se o retorno for ordenado durante o turno, as chamadas restantes são descartadas.

### 2.6 Fluxo do agente

**Ordem `buscar`:**

1. Escolhe o ponto (`proximo_ponto` ou a reserva).
2. `goToPose`, e laço em `isTaskComplete()` que verifica ordem nova, `retorno` e perda do coordenador; se houver, `cancelTask`.
3. No ponto, `spin` de 360°, com o mesmo laço.
4. Durante todo o trajeto, converte detecções das classes pedidas em avistamentos, funde os próximos e relata `avistamento`.
5. Relata `ponto_visitado` e repete até os setores esgotarem.

**Ordem `confirmar`:** vai ao ponto de observação, espera `TEMPO_OBSERVACAO` e relata `visto` ou `nao_visto`.

**Retorno** (ordem, `retorno` no estado ou perda do coordenador): `goToPose` até a aproximação, `dock`, confere `getDockedStatus` e relata (R24).

### 2.7 Três pilares de produção

| Pilar | Como a S3 atende |
|---|---|
| Identidade | Toda ordem e todo relato levam `robo` e `ordem_id`. Toda decisão leva `origem` (`llm`/`regra`) e, quando vier da LLM, o modelo e o hash do prompt |
| Observabilidade | `/missao/estado` a 1 Hz. O JSONL registra turnos, latência de cada pedido, recusas e o motivo |
| Rastreabilidade | Todo `concluido` aponta para os dois avistamentos que o justificam. Cada regra tem teste. As decisões de desenho estão nos ADR-007, 008 e 010 |

### 2.8 Passos

| Passo | O que fazer | Verificar antes de seguir |
|---|---|---|
| **P1a, regras (sem ROS)** | `missao.py`: estado, regras, validação, obrigações e esquemas, com testes | `python -m pytest tests` no notebook: R2, R5, R7, R8, R13, R14, R15, R19, R22, R23 em unidade |
| **P1b, laço (sem ROS)** | `llm.py` com `executar_turno` e modelo falso | R3 e R18 em `tests/test_llm.py` |
| **P2, LLM** | No PC do lab, medir 2 ou 3 modelos do Ollama (candidatos: `qwen2.5:7b`, `qwen3:4b`, `llama3.1:8b`) nos 15 pedidos e em um cenário gravado por tipo de evento, com quatro chamadores simultâneos. Fixar temperatura, tamanho de contexto, modo de raciocínio e `keep_alive` | R4. Escolher por chamadas válidas, obrigações cumpridas sem regra e latência; registrar a tabela e os parâmetros no documento de tarefa |
| **P3, agente** | `agente.py` com uma ordem de cada tipo publicada à mão (`ros2 topic pub`); medir `VELOCIDADE_MEDIA` | R10, R11, R20, R21, R24, R26 |
| **P4, coordenador** | `coordenador.py` e `config/setores_warehouse.yaml` | R1, R6, R9, R12, R12b, R16, R17, R25, R27 com os três robôs |
| **P5, rodadas** | As rodadas do "pronto quando" | Os três acoplados antes de 600 s em todas |

### 2.9 Riscos

| Risco | Resposta |
|---|---|
| O turno passa do tempo e quase tudo cai na regra | Medir no P2; modelo menor ou GPU; contar `origem: "regra"` por rodada |
| O modelo repete chamadas recusadas | Limite de pedidos por turno; o motivo da recusa é uma frase com as opções válidas |
| Quatro processos em fila no mesmo Ollama | Medir com quatro chamadores (P2); ajustar o paralelismo do servidor |
| O R22 descarta um objeto real que dois robôs não viram | Registrar cada descarte; rever `TEMPO_OBSERVACAO` e o ponto de observação nas rodadas do P5 |
| `TurtleBot4Navigator` e nó de tópicos no mesmo processo travam o executor | Desenho do `patrol_loop` oficial; se falhar, separar as detecções num segundo processo |
| Robôs se bloqueando num corredor | Setores disjuntos; ponto de observação a 1 m; falha vira evento |
| O dock falha no 2º robô (issue turtlebot4 #410) | O mesmo tratamento da S1; R24 limita as tentativas; o registro mostra a intervenção |

### 2.10 Fica para depois

| Item | Entra quando |
|---|---|
| Laço de ferramentas também nos agentes dos robôs | O orquestrador estiver medido e houver folga de latência |
| Exploração por fronteiras | Os setores fixos deixarem objetos sem ser vistos nas rodadas do P5 |
| Prever a volta pelo caminho do Nav2 (`ComputePathToPose`) | O `tempo_de_volta` errar mais que a margem |
| Agente rodando no robô, para cobrir queda do PC ou da rede | A semana 2 mostrar essa falha; exige autorização |
| Mensagens `.msg` próprias | O JSON causar erros que a validação não pega |

## 3. Em aberto

**Setores esgotados com objeto não encontrado.** Hoje o `atribuir_busca` recusa setor esgotado, e os robôs livres ficam parados até o retorno (por R15 ou pela LLM, permitido pelo R23 quando não há setor não esgotado). Proposta ainda não aprovada: `docs/arquitetura-prevista.md`, seção 10.
