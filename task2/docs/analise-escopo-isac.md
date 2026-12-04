# Análise: repositório do Isac × escopo da task 2 (fim da semana 1)

**Data:** 03/12/2026 · **Repositório analisado:** `turtlebot4/` (github.com/isasthe/turtlebot4), commit `7adf55c` · **Modo:** só simulação

## Fontes do escopo

| Fonte | O que define |
|---|---|
| `turtlebot4/contexto/enunciado-desafio.png` | 8 requisitos, 5 entregas e as regras da rodada |
| `turtlebot4/contexto/01_Analise_geral_Physical_AI.md` | Marcos (semana 1 até 03/12, semana 2 até 10/12), decisões técnicas, contratos, teste de aceitação |

## Como ler esta análise

- **Prova** diz de onde vem a afirmação. **Exec. Isac:** execução registrada pelo Isac nos docs dele (os logs ficam em `logs/`, fora do Git, só na máquina dele). **Estática:** leitura do código no commit `7adf55c`, feita por nós. Nada foi executado nesta análise.
- **Situação:** Bate, Parcial, Não bate, ou Além (feito antes do marco que o pede).
- Caminhos relativos a `turtlebot4/`.

## 1. Marco da semana 1 (análise geral §1)

"Coordenação de três robôs em uma simulação, mapa comum, visualização única, controle individual e simultâneo, reconhecimento mútuo operacional e decisões técnicas para a próxima etapa."

| Item | Situação | Evidência | Prova |
|---|---|---|---|
| Três robôs numa simulação, um mundo, namespaces `/robot1..3` | Bate | `sim/sim.launch.py` (inclui os launches oficiais; spawn com namespace); dia 3 em `docs/entregas/semana-1-plano-e-diario.md` | Exec. Isac (29/11) |
| Mapa comum (mesmo YAML, poses coerentes) | Bate | `sim/sim.launch.py` com `localization:=true` e o mesmo mapa; `missao/preparar.sh` dá a pose da doca ao AMCL | Exec. Isac + estática |
| Visualização única | Bate | `sim/frota.rviz`, `sim/frota-visao.rviz`; um RViz no `subir.sh` | Exec. Isac |
| Controle individual (meta só ao robot2, os outros parados) | Bate | Dia 2: `/robot2/navigate_to_pose` `SUCCEEDED` com `robot1` parado (`docs/guias/5-frota-simulada.md`) | Exec. Isac |
| Controle simultâneo (três metas sobrepostas) | Bate | Dia 3: três `SUCCEEDED` com 42,70 s de sobreposição | Exec. Isac |
| Reconhecimento mútuo, 3 níveis (namespace, posição no mapa, obstáculo no LiDAR) | Bate | Dia 2: laser e costmap de `robot1` registraram `robot2`; marcadores por robô no RViz | Exec. Isac |
| Docking multirrobô testado à parte (o manual avisa limitação) | Bate | `missao/testar_docas.sh`, 9/9 na simulação | Exec. Isac |
| Decisões técnicas para a semana 2 | Bate | `semana-1-plano-e-diario.md` (decisões), `entrega-1-relatorio.md` (pontos em aberto) | Docs |
| Demo gravada e repetida do zero por outra pessoa do trio (critério do dia 5 do próprio Isac) | **Não bate** | `entrega-1-relatorio.md`: "falta gravar o vídeo" e "uma pessoa do trio repetir" | Docs |

**Resumo:** o marco da semana 1 está cumprido em execução; falta só o vídeo e a reprodução por outra pessoa.

## 2. Os 8 requisitos do enunciado

O marco da semana 2 pede o sistema completo. O Isac já adiantou boa parte dele na simulação.

| # | Requisito | Situação | O que existe | O que não bate ou falta | Prova |
|---|---|---|---|---|---|
| 1 | Mapeamento e localização: mapa único, mesmo referencial | Bate (sim) / Não bate (lab) | Mesmo mapa e AMCL por namespace; pose inicial = doca | `mapas/mapa_lab_novo` não tem a sala final (porta, corredor); sem correção mútua entre robôs | Exec. Isac |
| 2 | Percepção visual: identificar e estimar posição no mapa | Parcial | `percepcao_camera.py` (detector + profundidade + TF → `map`), `detectores.py` (`hsv`, `yoloe`, `yoloe_hsv`); `percepcao_simulada.py` como alternativa | Só no Gazebo; catálogo fechado no YAML; objetos reais e descrições livres não resolvidos; observação sem incerteza nem pose de observação (análise geral §4, contrato `Observation`) | Exec. Isac (Gazebo) |
| 3 | Arquitetura multiagente: coordenador + um agente por robô; mesma LLM central | Parcial | Coordenador (`coordenador.py`), agente lógico por robô (`ciclo.py`), LLM central (`orquestrador.py` + `llm.py`), vigia por robô (`vigia.py`, processo próprio) | O "agente por robô" é objeto **dentro** do processo do coordenador. A análise geral recomenda "três workers idênticos em processos separados". Só o vigia é processo próprio | Estática |
| 4 | Reasoning: distribuir a busca, revisar o plano, decidir quando retornar | Parcial | LLM (Qwen3.5-4B, local) decide `seguir_plano`, `planejar`, `confirmar`, `voltar`, `parar`, com esquema restrito pelo estado e `validar`; planejador conjunto de rotas como ferramenta | No `maze` a LLM empata com o planejador (3,75 × 3,62 objetos no avaliador); "decidir quando retornar" por prazo foi **desligado** (ver regra do retorno abaixo) | Exec. Isac (avaliador, 8 cenários) |
| 5 | Memória e comunicação: áreas visitadas; não encontrado · localizado · concluído | Bate | `logica.py`: `NAO_ENCONTRADO`, `LOCALIZADO`, `EM_CONFIRMACAO`, `CONCLUIDO`; pontos visitados; tópicos `/missao/*` | Memória só na RAM do coordenador; o `.jsonl` é registro, não estado recarregável | Estática |
| 6 | Execução: metas válidas ao Nav2, da saída ao reacoplamento | Bate (sim) | Ações oficiais `undock`, `navigate_to_pose`, `dock`; `mapa.py` valida alcançabilidade; `chegada_falsa`; saída em fila; acoplamento comprovado por `dock_status` | Docas a 0,5 m só no Gazebo; falta a reserva da porta (gargalo do lab) | Exec. Isac |
| 7 | Confirmação cruzada: outro robô verifica enquanto a busca continua | Bate | `logica.observar`: 2º relato de **outro** robô a menos de `confirmacao.tolerancia`; `escolher_verificador`; os demais seguem buscando | Tolerância de 0,5 m é provisória (o enunciado não dá o valor; a análise geral pede calibrar por medição) | Exec. Isac + estática |
| 8 | Supervisão: mapa, objetos, tempo restante e decisões numa só visão | Bate | RViz com `/missao/marcadores`: pontos, objetos por estado, fases, placar com tempo restante, última decisão da LLM | Sem painel; a análise geral aceitava começar assim | Exec. Isac |

## 3. As 5 entregas

| # | Entrega | Situação | Evidência |
|---|---|---|---|
| 1 | Código, configurações e instruções | Bate | `README.md`, `scripts/README.md`, `docs/guias/1..6`, `missao/config/*.yaml` |
| 2 | Diagrama dos agentes, ferramentas e comunicação | Bate | `docs/sistema/arquitetura.png` (fonte `.svg`) e `arquitetura.md` |
| 3 | Demonstração completa docas → busca → confirmação → docas | Parcial | Rodadas válidas registradas (02/12 final: 3/4, 69 s de sobra; 02/12 d: 4/4), mas **sem vídeo** |
| 4 | Registro de observações, decisões, concluídos e tempos | Bate | `logs/missao-*.jsonl` por rodada (evento `fim` com validade, concluídos, duração). Os logs ficam fora do Git |
| 5 | Relatório: resultados, intervenções, falhas, limitações | Bate | `docs/entregas/entrega-1-relatorio.md` |

## 4. Regras da rodada

| Regra | Situação | Observação |
|---|---|---|
| Até 4 objetos, linguagem natural, posições desconhecidas | Parcial | `MAX_OBJETOS = 4`; alvos sorteados por rodada. A linguagem natural vira ids de um **catálogo fechado**; descrição fora do catálogo não entra |
| 10 min do comando aos três reacoplados | Parcial | `tempo.limite: 600` no relógio ROS (tempo simulado). A análise geral sugere relógio monotônico para os 600 s reais e pede confirmar o critério na simulação; não foi confirmado |
| Objeto concluído = detectado por um, confirmado por outro, dentro da tolerância | Bate | Regra no código; tolerância provisória |
| Pontuação: mais objetos; empate, menor tempo | Bate | Evento `fim` traz `concluidos` e `duracao` |
| **Retorno dos três às docas no prazo é obrigatório** | **Não bate** | Decisão de 02/12 (commit `26b5392`): `logica.Missao.cabe` devolve sempre `True` e o prazo não manda ninguém voltar. A volta vem só de ordem do operador ou de todos os objetos concluídos. Se faltar objeto, os robôs param e esperam: a rodada só é válida se o operador mandar voltar a tempo |

Duas inconsistências ligadas a essa regra:
- O prompt da LLM (`missao/orquestrador.py`, linha 26) ainda diz que acoplar antes do fim do prazo "é obrigatório", mas o código tirou dela a volta por prazo (linha 96).
- `missao/README.md` diz que o vigia age "se o prazo encostar". Pelo código (`vigia.precisa_agir`), o vigia só age depois de 15 s sem `/missao/estado`; com o coordenador vivo, o prazo não aciona nada.

O próprio Isac marcou o ponto para o trio revisar (`entrega-1-relatorio.md`, "Volta por prazo desligada") e sugere uma opção no YAML que religue a volta automática.

## 5. Decisões da análise geral: seguidas ou não

| Decisão da análise geral | Situação | Observação |
|---|---|---|
| Mapa conhecido, não SLAM colaborativo | Seguida | |
| Reusar Nav2 e launches oficiais; escrever só coordenação, memória e missão | Seguida, com contornos | `sim/sim.launch.py` inclui os oficiais; mas há dois patches em pacotes oficiais (`docker/simulacao-frota.patch`, `create3-sensors.patch`) e `retomar_nav2.py` para subida parcial |
| TF isolado por namespace; não republicar TF bruto | Seguida | Marcadores publicados em `map` a partir de `amcl_pose` |
| Workers em processos separados, uma instância de Navigator por robô | Parcial | Um cliente de ação por robô, mas todos no processo do coordenador |
| Contratos Task / Event / RobotState / Observation | Parcial | Existem como estruturas em `logica.py` e JSON em `String`, sem os campos de incerteza, pose de observação e heartbeat por robô |
| Tópicos `/fleet/*` (sugestão, não oficial) | Trocado | `/missao/*`; equivalente |
| Watchdog determinístico independente da LLM, que inicia retorno preventivo | Parcial | Existe para a queda do coordenador (vigia) e para a LLM (agentes seguem a rota). O retorno preventivo por prazo foi desligado |
| LLM consultada por eventos, JSON validado, alternativa determinística | Seguida | Regra de reserva após 20 s sem resposta |
| Reserva de corredores, portas e aproximação das docas | Parcial | Fila de saída e de acoplamento nas docas; reserva de passagem existia no ensaio do dia 4 (`sim/coordenar.py`) e não foi levada à missão |
| Tolerância calibrada por medição | Não feito | 0,5 m provisório |
| Medir tempos de retorno e docking por robô | Feito na sim | `testar_docas.sh`; no robô real, não |
| Métricas: baseline × alocação dinâmica em cenários iguais | Feito | `missao/avaliar.py` (8 cenários sorteados) |

## 6. Além do escopo da semana 1 (adiantado da semana 2)

Missão completa ponta a ponta, LLM orquestrando, ordens do operador em português (`ordem.py`), visão com YOLOE no Gazebo, vigia, avaliador sem Gazebo. Tudo isso é escopo da semana 2 já com execução registrada na simulação.

Fora do enunciado e marcado pelo próprio Isac como "congelado": pedido novo no meio da rodada, troca de objeto, avistamentos.

## 7. Achados sobre o estado local da pasta

- A árvore de trabalho de `turtlebot4/` tem 23 arquivos `.py` com imports trocados de `missao.` para `turtlebot4.missao.` (não versionados, não são do Isac). Do jeito que estão, quebram a execução pelos scripts do Isac. Qualquer cópia deve sair do commit (`git archive 7adf55c`), não da árvore de trabalho.
- `docs/sistema/requisitos-do-enunciado.md` aponta para `../../../../docs/contexto/enunciado-task2.md` e `docs/contexto/projeto.md` do repositório do Roberto. O primeiro não existe no `physical_ai`.
- Os guias do Isac pressupõem a pasta `physical_ai/isac` ao lado de `roberto/` e `vidal/`. Aqui o `physical_ai` é o repositório do Roberto e o Isac está em `turtlebot4/`; os links `../roberto` não resolvem.
- `logs/` está fora do Git: as rodadas citadas nos relatórios não podem ser reconferidas a partir do repositório.

## 8. Resumo

| | Bate | Parcial | Não bate |
|---|---|---|---|
| Marco da semana 1 (9 itens) | 8 | 0 | 1 (vídeo e reprodução por outra pessoa) |
| Requisitos (8) | 5 | 3 (percepção, multiagente, reasoning) | 0 (o 1 não bate só no lab) |
| Entregas (5) | 4 | 1 (demo sem vídeo) | 0 |
| Regras (5) | 2 | 2 | 1 (retorno no prazo) |

O ponto mais sério para a avaliação é a regra do retorno no prazo: hoje depende do operador.

## 9. Divergências com o relatório independente

O [relatório independente](relatorio-escopo.md) (subagente que não leu esta análise; só leitura do commit `7adf55c`, do escopo e da SPEC) chega ao mesmo ponto principal: a regra do retorno no prazo **não é cumprida** pelo código. As diferenças vêm de dois lados: ele usou limiares mais rígidos (provisório ou dependente de ação manual = Parcial) e conferiu os docs contra o código.

| Item | Esta análise | Relatório | Leitura |
|---|---|---|---|
| Req. 7 e regra "objeto concluído" | Bate | Parcial | Mesma evidência; a diferença é o limiar (tolerância de 0,5 m provisória) |
| Reconhecimento mútuo (marco) | Bate | Parcial | O nível 3 (robô como obstáculo no laser) só tem prova de execução do Isac, não de código. Procede |
| Entrega 2 (diagrama) | Bate | Parcial | **Achado novo, procede:** o SVG diz detector "cor (HSV) hoje" (o `maze.yaml` usa `yoloe_hsv`), repete que o vigia age pelo prazo e mostra `voltar` sem a restrição atual |
| Entrega 5 (relatório) | Bate | Parcial | **Achado novo:** faltam métricas que a análise geral §7 pede (tempo ocioso, redundância, distância, taxa de retorno); `avaliar.py` mede válidas, concluídos, duração e cobertura |
| Regra "até 4 objetos em linguagem natural" | Parcial (catálogo fechado) | Cumpre (catálogo fechado como limite) | Divergência de critério; o fato é o mesmo |
| Demo gravada e repetida por outra pessoa | Não bate | Não avaliado como item | O relatório tomou só os itens da análise geral §1; este item vem do plano do próprio Isac |
| Docs × código sobre o prazo | 2 inconsistências | 9 citações (README, arquitetura, missao-completa, vida-de-uma-rodada, SVG) | Procede; virou tarefa da SPEC §5.4 |

Achados sobre a SPEC, conferidos no código e já corrigidos nela (03/12):
- R4 dizia que `orquestrador.py` não mudava, mas `cabe` é chamada 5 vezes lá (`git grep -n "cabe(" 7adf55c`).
- R5 não é mecânico: `ISAC_LIDAR_HZ`, `ISAC_CREATE3_HZ` e `ISAC_CAMERA_HZ` são lidas dentro do `Dockerfile` e `ISAC_SIM_*` dentro do patch da frota.
- R2 tira a divisão fixa (`particao`), que a análise geral §5 chama de baseline mensurável. Ficou como ponto a confirmar com o trio no passo P5.
