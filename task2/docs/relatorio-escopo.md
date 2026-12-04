# Relatório de escopo: o projeto do Isac cumpre a task 2? A SPEC preserva?

Data: 03/12/2026. Commit avaliado: `7adf55c` (repositório `physical_ai/turtlebot4`). Revisão independente, sem execução.

## Cabeçalho e método

Entradas lidas:
1. `turtlebot4/contexto/enunciado-desafio.png` (imagem lida inteira; nada ilegível).
2. `turtlebot4/contexto/01_Analise_geral_Physical_AI.md` (§1 a §7).
3. Repositório no commit `7adf55c`, só por `git show`/`git grep`/`git ls-tree`: `missao/` (`coordenador.py`, `ciclo.py` linhas 1–165 e 510–1090, `logica.py`, `orquestrador.py`, `vigia.py`, `llm.py`, `percepcao_camera.py`, `config.py`, `rodada_sim.sh`, `preparar.sh`, `config/maze.yaml`, `config/lab.yaml`), `sim/sim.launch.py`, `sim/frota-visao.rviz` (tópicos), `scripts/subir.sh`, `README.md`, `missao/README.md`, `docs/sistema/arquitetura.md`, `requisitos-do-enunciado.md`, `visao.md`, trechos de `missao-completa.md` e `vida-de-uma-rodada.md`, `docs/entregas/*`, `docs/guias/5-frota-simulada.md` (trechos), `docs/registros/2026-12-02-visao-objetos-testes/RELATORIO.md` (trechos), `arquitetura.svg` (textos).
4. `task2/specs/reorganizacao/SPEC.md` (inteira).

Não rodei Python, pytest, Docker, Gazebo nem ROS. Não li nada mais sob `physical_ai/` (nem `task2/docs`, nem `task1`). Gastei cerca de 37 chamadas de ferramenta.

Tipos de prova: **Estática** = lido no commit (arquivo:linha com a numeração mostrada pelo `cat -n`/`git grep -n`); **Exec. Isac** = execução registrada nos docs do Isac, logs fora do Git, não reconferível; **Só doc** = só um doc afirma.

Resumo da contagem (24 itens): Cumpre 13, Parcial 10, Não cumpre 1, Não verificável 0.

## Achado central: o código desliga a volta por prazo

Cinco trechos do commit, todos lidos, convergem:
- `missao/logica.py:203-207`: `Missao.cabe` devolve sempre `True` ("Decisão de 02/12: o prazo não manda mais o robô de volta nem barra tarefa").
- `missao/ciclo.py:973-974`: a volta só ocorre com todos os objetos concluídos ou por ordem do operador.
- `missao/orquestrador.py:96-97`: o esquema só oferece `voltar`/`parar` com comando do operador ou tudo concluído. Mas o prompt diz `orquestrador.py:25-26` que os três acoplados antes do fim do prazo "é obrigatório".
- `missao/coordenador.py:323-334`: o laço só termina quando `ciclo.encerrado`, que só vale com todos `ACOPLADO`/`FALHA` (`ciclo.py:992`, `1026`). Não há trava em 600 s.
- `missao/vigia.py:38-41`: `precisa_agir` retorna `None` enquanto o silêncio de `/missao/estado` for menor que 15 s; o "prazo" só entra como rótulo depois de o coordenador calar (`vigia.py:45-47`).

Docs que afirmam o contrário (divergência doc × código; o código manda): `README.md:3` e `:31` ("voltam às docas em até dez minutos", "dentro do prazo"), `docs/sistema/arquitetura.md:30` ("Uma tarefa só é atribuída se ida, volta e acoplamento couberem"), `missao-completa.md:304` e `:320` ("Garantias do código: ... prazo de retorno"), `missao-completa.md:123` e `vida-de-uma-rodada.md:94` (vigia age se "o prazo encostar"), `arquitetura.svg` (mesma frase). Docs coerentes com o código: `missao-completa.md:39` e `:74`, `entrega-1-relatorio.md:106`, `requisitos-do-enunciado.md:13`.

## Marco da semana 1 (análise geral §1)

| Item | Situação | Evidência | Prova | Limite ou divergência |
| --- | --- | --- | --- | --- |
| Coordenação de três robôs em uma simulação | Cumpre | `coordenador.py:98-100` (um `Undock`/`NavigateToPose`/`Dock` por robô), `:299` (um `Executor` por robô); `ciclo.py:951-1027`. Exec. Isac: rodada válida 30/11, 4/4 (`entrega-1-relatorio.md:51`) | Estática + Exec. Isac | Coordenação é a missão completa, não o ensaio `sim/coordenar.py` do dia 4 |
| Mapa comum | Cumpre | `maze.yaml:6` (`mapa:` único); `sim.launch.py:78` passa `map:=` a cada spawn, `:118-119` define o argumento; `subir.sh:41-48` lê as docas do mesmo `maze.yaml` | Estática | Mundo e mapa do `maze` coincidem (`maze.yaml:4`). Mapa do laboratório ainda não existe com a sala final (`requisitos-do-enunciado.md:19`) |
| Visualização única | Cumpre | `sim.launch.py:150-158` (um RViz, `/tf` remapeado para `/robot1/tf`); `frota-visao.rviz` com `/robot1/map`, `amcl_pose` dos 3 robôs, `/missao/marcadores`, imagens das câmeras; `coordenador.py:209-255` desenha pontos, objetos por estado, fase de cada robô, meta, placar e última decisão da LLM | Estática | Rotas planejadas não são desenhadas (só a esfera da meta, `coordenador.py:241-242`). Painel de texto só por marcadores |
| Controle individual e simultâneo | Cumpre | `coordenador.py:93-104` (uma ação ativa por robô). Exec. Isac: 29/11, três metas `SUCCEEDED` com 42,70 s de sobreposição, e meta só ao `robot2` com `robot1` parado (`guias/5-frota-simulada.md:138`, `:151`, `:159`) | Estática + Exec. Isac | Prova com TurtleBot Lite e câmeras desligadas (`:149`) |
| Reconhecimento mútuo operacional | Parcial | Nível 1 (namespace): `coordenador.py:180-181` assina `/{robô}/amcl_pose`. Nível 2 (posição compartilhada): `coordenador.py:238-240` marca cada robô em `map`; `logica.py:273-275` penaliza pontos perto do destino dos outros. Nível 3 (obstáculo físico): só Exec. Isac, 29/11, 11 de 640 feixes e 7 células letais com `robot2` a 1 m (`guias/5-frota-simulada.md:141`, não reconferível) | Estática (níveis 1-2); Exec. Isac (nível 3) | Nível 3 é comportamento do lidar/Nav2, sem código nem teste no repositório. Teste de aceitação da análise §2 (dois robôs se aproximando em velocidade reduzida) não registrado; houve colisão real corrigida em 02/12 (`entrega-1-relatorio.md:84`) |
| Decisões técnicas para a próxima etapa | Cumpre | `semana-1-plano-e-diario.md:91-97` (controlador, rotas, dupla verificação, prazo de retorno, visão e LLM) | Estática (doc lido) | O item de "prazo de retorno" (`:96`) e o "watchdog de prazo que independe da LLM" (`:109`) não viraram código |

## Requisitos do enunciado (8)

| Item | Situação | Evidência | Prova | Limite ou divergência |
| --- | --- | --- | --- | --- |
| 1. Mapeamento e localização (mapa único, mesmo referencial) | Cumpre | `maze.yaml:6`; `sim.launch.py:79` (`localization:=true nav2:=true` por robô); `preparar.sh:39-41` (`set_initial_pose` = pose da doca); `sim.sh:12` (um `ROS_DOMAIN_ID`). Exec. Isac: AMCL ativo nos 3 (`guias/5-frota-simulada.md:136`) | Estática + Exec. Isac | Config padrão é simulação. Laboratório: `lab.yaml:14-16` docas `provisorio: true` e `config.py:83-85` recusa rodar. Sem correção mútua entre robôs: o referencial comum vem do mesmo mapa e de docas conhecidas (`requisitos-do-enunciado.md:19`) |
| 2. Percepção visual (identificar e posicionar no mapa) | Parcial | `percepcao_camera.py:235` (TF no instante da imagem), `:240-241` (pixel + profundidade → `map`), `:249-258` (alcance, confiança, publica `{robo, objeto, x, y, confianca}`); `maze.yaml:48` `yoloe_hsv`; `rodada_sim.sh:20` câmera é o padrão. Exec. Isac: 02/12, 4/4 com erro de relato 0,18-0,28 m (`RELATORIO.md:239-246`) | Estática + Exec. Isac | Catálogo fechado de 4 objetos e frase em inglês escrita à mão por objeto (`maze.yaml:66-70`, `:83-88`): descrição livre não é resolvida. Só Gazebo. Mochila vermelha vira "extintor"/"hidrante" (`RELATORIO.md:266`) e gerou relato falso (`:246`). Alcance de 2 m. Cone sem conferência de cor (`maze.yaml:87`). Observação sem incerteza nem instante da imagem (`arquitetura.md:98`) |
| 3. Arquitetura multiagente (coordenador + um agente por robô; mesma LLM) | Parcial | Coordenador: `coordenador.py:258-334`. Agente por robô: `ciclo.py:1029-1059` (`_passo_agentes`, laço sobre `EstadoRobo`) mais `Executor` por robô (`coordenador.py:299`). LLM central única: `orquestrador.py:322-332`. Vigia em processo próprio por robô: `rodada_sim.sh:64-69` | Estática | O agente por robô não é processo nem objeto; é um laço dentro do coordenador (`arquitetura.md:14`), e não chama a LLM. A análise §4 recomendava workers em processos separados ou action clients assíncronos: fez-se a segunda opção (`AcaoLeve`, `coordenador.py:47-90`) |
| 4. Reasoning (distribuir busca, revisar plano, decidir quando retornar) | Parcial | Distribuir: `orquestrador.py:33-44` (`seguir_plano`, `planejar`, `buscar`), `:159-246` (planejador conjunto como ferramenta); revisar: `ciclo.py:34` e `:1056-1057` (revisão a cada 60 s), `avisar` por evento (`ciclo.py:162-164`); validar: `ciclo.py:572-581`, `orquestrador.py:362-411`. Retornar: `orquestrador.py:96-97` só com comando do operador ou tudo concluído | Estática | A parte "decidir quando retornar" não existe por prazo (ver achado central). No `maze` a LLM aprova o planejador quase sempre (`arquitetura.md:109`). Exec. Isac: LLM 3,75 objetos no avaliador (`entrega-1-relatorio.md:45`) |
| 5. Memória e comunicação (áreas visitadas; não encontrado, localizado, concluído) | Cumpre | `logica.py:12-16` (4 estados), `:62-63` (`Ponto.visitado/reservado`), `:283-288` (visita por proximidade), `:308-327`; `coordenador.py:182-188` (`/missao/*` em JSON); registro `ciclo.py:74-89` | Estática | Memória só na RAM do coordenador (`requisitos-do-enunciado.md:23`); `jsonl` é registro, não estado recarregável. Passar a menos de 0,5 m marca o ponto como visitado sem inspeção dedicada (`logica.py:287`) |
| 6. Execução (metas válidas para o Nav2, da saída ao reacoplamento) | Cumpre | `coordenador.py:132-145` (`NavigateToPose`, `Undock`, `Dock`); `ciclo.py:1082-1087` (lugares e pontos validados em área livre e alcançável); `ciclo.py:861-885` (chegada falsa), `:892-935` (filas de saída e acoplamento). Exec. Isac: 02/12 final, três acoplados com 69 s de sobra (`entrega-1-relatorio.md:58`); 9 saídas e 9 acoplamentos sem falha (`:66`) | Estática + Exec. Isac | Docas a 0,5 m só no Gazebo (`entrega-1-relatorio.md:94`). Rodadas 02/12 b e c foram inválidas (`:54`) antes das correções. Sem script de subida do laboratório (nenhum `subir_lab.sh` em `git ls-tree`) |
| 7. Confirmação cruzada (outro robô verifica enquanto a busca continua) | Parcial | `logica.py:319` (mesmo robô ignorado), `:321-327` (tolerância → `concluido`), `:393-409` (`escolher_verificador`); `ciclo.py:663-679`, `:681-703`; busca segue em `ciclo.py:1029-1059`. Exec. Isac: extintor relatado falso foi retirado por dois robôs (`RELATORIO.md:250`) | Estática + Exec. Isac | Única razão do Parcial: tolerância 0,5 m provisória (`maze.yaml:34`; `lab.yaml:31` "confirmar a regra"). Observação divergente com objeto já `localizado` é descartada (`logica.py:322-323`; `entrega-1-relatorio.md:122`). Sem teste de idade do relato (análise §6 pede "observação recente") |
| 8. Supervisão (mapa, objetos, tempo restante e decisões numa só visão) | Cumpre | `coordenador.py:243-254` (placar com restante, concluídos e cobertura; última decisão da LLM), `:229-242`; `sim.launch.py:150-158` | Estática | `max(0, restante)` em `coordenador.py:247` esconde estouro de prazo. Sem painel web (`requisitos-do-enunciado.md:26`) |

## Entregas (5)

| Item | Situação | Evidência | Prova | Limite ou divergência |
| --- | --- | --- | --- | --- |
| 1. Código, configurações e instruções de execução | Cumpre | `scripts/subir.sh`, `scripts/rodada.sh` → `missao/rodada_sim.sh:49-76`; `README.md:20`; `missao/config/maze.yaml` | Estática | Repetição do zero por outra pessoa pendente (`entrega-1-relatorio.md:17`). Links dos guias dependem de `../roberto` e `../vidal` (`README.md:7`) |
| 2. Diagrama dos agentes, ferramentas e comunicação | Parcial | `docs/sistema/arquitetura.svg` e `.png` existem; texto do SVG lido | Estática (SVG; PNG não visto) | SVG diz "detector: cor (HSV) hoje; YOLOE/YOLO-World ... semana 2", mas `maze.yaml:48` usa `yoloe_hsv`. Repete "ou o prazo encostar" para o vigia (diverge de `vigia.py:38-41`). Mostra `voltar` como ação da LLM sem a restrição de `orquestrador.py:96-97` |
| 3. Demonstração completa: docas, busca, confirmação, docas | Parcial | Exec. Isac: rodada de 02/12 final, semente 258, válida, 3/4 objetos (`entrega-1-relatorio.md:58`); `rodada_sim.sh:75-76` reproduz | Exec. Isac (não reconferível) | Vídeo não gravado (`entrega-1-relatorio.md:11`, `:16`). Rodadas válidas dependem de o operador mandar voltar (`:35`); só simulação |
| 4. Registro de observações, decisões, objetos concluídos e tempos | Cumpre | `ciclo.py:74-89` (jsonl com `t`), `:559-561` (`decisao_llm`), `logica.py:326-327` (`concluido`), `ciclo.py:1066-1067` (`fim` com `concluidos` e `duracao`); `percepcao_camera.py:193` (log de cada detecção); `coordenador.py:288-291` | Estática | Logs ficam em `logs/`, fora do Git. Observações brutas só no log da percepção; o do coordenador guarda `localizado`/`concluido`/`avistado` |
| 5. Relatório: resultados, intervenções, falhas e limitações | Parcial | `docs/entregas/entrega-1-relatorio.md` tem as quatro seções (`:37`, `:71`, `:75`, `:89`) | Estática (doc lido) | Faltam métricas da análise §7: tempo ocioso, redundância, distância, taxa de retorno (`git grep` sem ocorrências em `missao/`); `avaliar.py:189-190` só mede válidas, concluídos, duração, cobertura. Relatório final é da semana 2 |

## Regras e pontuação da rodada (5)

| Item | Situação | Evidência | Prova | Limite ou divergência |
| --- | --- | --- | --- | --- |
| Até 4 objetos, em linguagem natural, em posições desconhecidas | Cumpre | `llm.py:56-81` (`interpretar_pedido`, `maxItems: 4`, ids do catálogo), `:53`; `logica.py:51` (`MAX_OBJETOS = 4`); `rodada_sim.sh:42` (alvos sorteados, semente no log) | Estática | Catálogo fechado: objeto fora dele não entra (`llm.py:71-72`). Posição desconhecida é da simulação (percepção sorteia) |
| 10 min, do comando inicial até os três reacoplados | Parcial | `maze.yaml:26` (`limite: 600`); `ciclo.py:708` (início), `:1061-1068` (`valido` exige três `ACOPLADO` e `restante >= 0`); `coordenador.py:302` (relógio ROS) | Estática | Mede, mas não impõe (achado central). Relógio da simulação, não monotônico; critério ainda por confirmar (análise §7; `maze.yaml:26`) |
| Objeto concluído: detectado por um robô, confirmado por outro, dentro da tolerância | Parcial | `logica.py:319-327` | Estática | Tolerância provisória (mesmo limite do Req. 7) |
| Pontuação: mais objetos; empate, menor tempo | Cumpre | `ciclo.py:1066-1067` (`fim` com `concluidos` e `duracao`); placar `coordenador.py:243-248` | Estática | Apenas registra; a pontuação é do avaliador externo |
| Validação: retorno dos três às docas no prazo é obrigatório | **Não cumpre** | `logica.py:203-207`; `ciclo.py:973-974`; `orquestrador.py:96-97`; `coordenador.py:323-334`; `vigia.py:38-47` | Estática | Código e docs divergem (ver achado central). Exec. Isac: rodadas válidas (`entrega-1-relatorio.md:58`; 524 s de 600 em `RELATORIO.md:239`) só por o operador ou a conclusão dos 4 mandar voltar; a execução válida não torna o mecanismo existente. Mitigação parcial: vigia só com coordenador mudo, testado com `kill -9` (`entrega-1-relatorio.md:67`, Exec. Isac) |

## Decisões da análise geral (§2 a §7)

**Seguidas**
- Localização em mapa conhecido, sem SLAM; Nav2 oficial (§1): `maze.yaml:6`, `sim.launch.py:75-79`.
- Um mundo, três namespaces, mesmo domínio, `/clock` e `use_sim_time` (§2): `sim.launch.py:41-43`, `:79`; `sim.sh:12`.
- AMCL e Nav2 independentes por namespace (§2): `sim.launch.py:79`.
- TF por robô isolado, marcadores em `map` a partir de `amcl_pose` (§2): `percepcao_camera.py:66-81`; `coordenador.py:180-181`.
- Coordenador único autorizador, Nav2 no controle local (§4): `orquestrador.py:362-411`; `coordenador.py:132-145`.
- Clientes de ação assíncronos, sem `startToPose` em sequência (§3, §4): `coordenador.py:47-90`.
- LLM por evento, saída JSON validada, sem `exec` de código gerado (§3, §4): `ciclo.py:162-164`, `:511-538`; `llm.py:25-35`.
- Nenhum robô espera a LLM (§4): `ciclo.py:28`, `:681-703`.
- Reservas de pontos e atribuição dinâmica, custo por distância no mapa (§5): `logica.py:63`, `:252-281`; `ciclo.py:1073-1079`.
- Detecção, atributo e validação separados; TF no instante da imagem; contrato de observação estável (§6): `detectores` (modo `yoloe_hsv`), `percepcao_camera.py:235`.
- Estados do objeto e verificador diferente (§6): `logica.py:12-16`, `:319`.
- Reacoplamento por status real e aproximação válida antes do `Dock` (§3, §7): `ciclo.py:835-845`, `:861-885`.
- Log estruturado com timestamp (§7): `ciclo.py:74-89`.

**Parciais**
- Reconhecimento mútuo em 3 níveis (§2): níveis 1 e 2 em código, nível 3 só Exec. Isac.
- Teste de aceitação com dois robôs se aproximando (§2): só varredura estática de lidar (`guias/5-frota-simulada.md:141`).
- Contratos Task/Event/RobotState/Observation (§4): `Tarefa` sem `task_id`/prazo (`logica.py:80-89`); sem bateria (nenhuma leitura de bateria em `missao/`; só em `scripts/patrulha.py:111-118`); observação sem incerteza, pose de observação ou horário.
- LLM transforma pedido em classe e atributos (§6): escolhe ids; frases do detector são manuais (`maze.yaml:66-70`).
- Critérios de confirmação (§6): ID, atributos por id/cor, tolerância ok; "observação recente" não verificada.
- Estimar retorno antes de atribuir (§7): `custo_retorno` existe (`logica.py:195-201`) e o planejador usa `folga` (`orquestrador.py:163`, `:211`, `:236`), mas `cabe` é sempre `True`, então atribuição, verificador e `validar` não barram nada por prazo.
- Docas como recurso reservável (§5): filas de saída e de acoplamento (`ciclo.py:892-935`), mas sem corredor/porta.
- Métricas (§7): faltam ocioso, redundância, distância, taxa de retorno.

**Não seguidas**
- Watchdog determinístico de prazo, independente da LLM, que cancela tarefas e inicia retorno preventivo (§4, §7): inexistente; vigia só reage a coordenador mudo (`vigia.py:38-47`).
- Relógio monotônico para os 600 s reais (§7): usa relógio ROS (`coordenador.py:302`; `maze.yaml:26`).
- Corredores estreitos e portas como recursos reserváveis (§5): `entrega-1-relatorio.md` e `arquitetura.md:82` admitem a falta; a reserva existiu só em `sim/coordenar.py:76-86`.
- Robôs físicos: Discovery Server e configuração por Pi (§2): sem `subir_lab.sh`; `lab.yaml:14-16` com docas provisórias.
- Tolerância calibrada com medições e levada ao professor (§6): 0,5 m provisório.
- Tópicos `/fleet/*` (§7): trocados por `/missao/*`; a própria análise diz que os nomes não eram oficiais, então é variação aceitável, não falha.

## A SPEC preserva o que cumpre?

### (a) Itens Cumpre ou Parcial: a SPEC mantém o código que os sustenta?

| Item | Código que sustenta | SPEC | Linha da SPEC |
| --- | --- | --- | --- |
| Marco: coordenação, mapa comum, visualização, controle simultâneo | `coordenador.py`, `ciclo.py`, `sim/sim.launch.py`, `frota-visao.rviz` | Mantém; `.rviz` unificado "com câmeras" | `SPEC.md:109-110`, `:143` |
| Marco: reconhecimento mútuo | `coordenador.py`, `logica.py`, guia 5 (vira 4) | Mantém; guia 4-patrulha e guia 6 saem | `SPEC.md:124-125` |
| Req. 1 | `maze.yaml`, `sim.launch.py`, `preparar.sh` | Mantém | `SPEC.md:106`, `:109` |
| Req. 2 | `percepcao_camera.py`, `detectores.py`, `medir_detector.py` | Mantém; `bancada.py` e `analisar_rodada.py` (fase 0) saem | `SPEC.md:106`, `:127` |
| Req. 3 | `coordenador.py`, `vigia.py`, `orquestrador.py` | Mantém; `coordenar.py` sai | `SPEC.md:111`, `:143` |
| Req. 4 | `orquestrador.py`, `logica.planejar` | Mantém, mas R2/R3/R4 mexem em `logica.py` e `cabe` | `SPEC.md:138-140` |
| Req. 5, 6, 7, 8 | `logica.py`, `ciclo.py`, `coordenador.py` | Mantém; R1 só move ordens para `ordem.py` | `SPEC.md:137`, `:143` |
| Entrega 1 | `scripts/*.sh`, `missao/*.sh` | Mantém; renomeia `ISAC_*` no último passo (R5) | `SPEC.md:112`, `:141` |
| Entrega 2 | `arquitetura.svg/.png` | Mantém o arquivo, sem corrigir o conteúdo defasado | `SPEC.md:126` |
| Entrega 3 | `rodada_sim.sh`, `subir.sh` | Mantém; exige rodada válida a partir de `task2/` | `SPEC.md:160`, `:171` |
| Entrega 4 | `ciclo.log`, logs da percepção | Mantém | `SPEC.md:143` |
| Entrega 5 | `entrega-1-relatorio.md` | Mantém; `registros/` vira permalink; corte de docs a ~2.000 linhas | `SPEC.md:126`, `:147` |
| Regras: 4 objetos, 10 min, concluído, pontuação | `llm.py`, `logica.py`, `ciclo.finalizar` | Mantém | `SPEC.md:143` |

A SPEC preserva todo o código que sustenta os itens Cumpre e Parcial, com uma ressalva em R4 (ver abaixo). Ela não corrige nenhum Parcial nem o Não cumpre: diz que a volta por prazo "continua como o Isac deixou" (`SPEC.md:12`) e adia a decisão (D1, `SPEC.md:179`).

### (b) Remoções e mudanças de comportamento, cruzadas com o escopo

| Mudança da SPEC | Linha | Cruzamento com o escopo | Veredito |
| --- | --- | --- | --- |
| Sai `sim/coordenar.py` e `preparar_coordenacao.sh` (reserva de passagem estreita; fica só em `isasthe/turtlebot4@7adf55c`) | `SPEC.md:86`, `:111` | Análise §5 manda reservar corredores, portas e docas; `arquitetura.md:82` diz que a porta do canto é o gargalo no laboratório; é o único código de reserva (`sim/coordenar.py:76-86`). A SPEC admite "necessária para a porta do laboratório" | **Tira algo de que o laboratório vai precisar.** Mover para fora do repositório de trabalho só adia o custo |
| R4: remover `cabe` e os `if self.cabe(...)` | `SPEC.md:140` | Sites: `logica.py:235`, `:276`, `:401`, `:427`; `ciclo.py:284`; `orquestrador.py:136`, `:273`, `:388`, `:398`, `:409`. `SPEC.md:143` diz que `orquestrador.py` "não muda" e `SPEC.md:75` manda manter `areas_que_cabem` igual | **Contradição interna.** R4 edita `orquestrador.py` e apaga o ponto onde a volta por prazo (Validação) precisaria religar. Correto só depois de D1, como a SPEC já diz. Nota: com `cabe` sempre `True`, `areas_que_cabem` (`orquestrador.py:275`) nunca é emitido hoje |
| R2: sai `proxima` e `particao` | `SPEC.md:138` | Análise §5 lista "divisão fixa" como baseline mensurável e §7 pede comparar baseline com alocação dinâmica; depois de R2/R3 só resta `plano` | **Perde baselines de comparação do relatório (Entrega 5).** Aceitável se o relatório usar `plano` × `llm`, como já faz (`entrega-1-relatorio.md:43-45`) |
| R3: sai `gulosa`; `--sem-llm` usa `plano` (condicionado a `avaliar.py` e rodada no Gazebo) | `SPEC.md:139` | `coordenador.py:274` e `avaliar.py:212` usam `gulosa`; ramo `ciclo.py:996-1027` e `priorizar`/`aplicar_llm` (`ciclo.py:121-155`) viram código morto e a SPEC não os lista | Seguro pela condição; falta incluir o código morto na limpeza |
| R1: ordens e pedido novo vão para `ordem.py` (`ciclo.py:166-510`) | `SPEC.md:137` | Sustenta ordens do operador, perguntas e LLM avisada. Intervenções do operador entram na Entrega 5 | Preserva, se `test_ordem.py` passar sem mudar asserts |
| R5: renomear `isac-*`, `ISAC_*`, `HOME=/home/isac`, `model: 'isac'` | `SPEC.md:141` | `ISAC_LIDAR_HZ`, `ISAC_CREATE3_HZ`, `ISAC_CAMERA_HZ` estão no `Dockerfile:37-55` (assados na imagem por `sed`); `ISAC_SIM_CAMERA` e `ISAC_SIM_BOND_TIMEOUT` em `simulacao-frota.patch:95`, `:119`, `:125`; `--alias isac` em `llm.sh:45`; volume `isac-llama-cache` em `llm.sh:43`; `check.sh:16` testa `id -un = isac`. São as taxas de sensor e o patch que a SPEC manda não perder (`SPEC.md:72-73`) | Não é só "mecânico": quebra o par Dockerfile/patch/launch/`subir.sh` se um lado ficar. Renomear o volume obriga a baixar o modelo de novo no laboratório. Fazer só com rodada válida depois |
| Sai `scripts/patrulha.py` e `config/rotas-maze.json` | `SPEC.md:113` | `patrulha.py:111-118` é o único código que checa bateria; a análise §3 pede que bateria ausente não autorize operação. A SPEC diz que a patrulha da task 1 cobre (não verifiquei: `task1` fora das entradas) | Risco baixo agora; a missão não lê bateria (`RobotState`, análise §4) |
| Sai `scripts/capturar_janela.py` ("sem uso no fluxo") | `SPEC.md:114` | `missao-completa.md:142` documenta seu uso para guardar imagem do RViz (evidência das Entregas 3 e 5) | Afirmação da SPEC contraditada pelo doc; impacto pequeno (a gravação usa captura do sistema, `entrega-1-relatorio.md:23-26`) |
| Sai `docs/registros/**`, `bancada.py`, `analisar_rodada.py`; links viram permalink | `SPEC.md:127` | Os registros são a única descrição das rodadas Exec. Isac citadas acima (`RELATORIO.md`) e do T2 reprovado do YOLOE | Preserva por permalink no commit `7adf55c`; os logs reais já estão fora do Git |
| Saem `docs/guias/4-patrulha-e-llm.md` e `6-coordenacao-ensaio-dia-4.md` | `SPEC.md:125` | Mantidos apontam para eles: `semana-1-plano-e-diario.md:5`, `:21`, `:115`; `guias/1-ambiente-docker.md:38`; `guias/3-navegacao-um-robo.md:39`. O grep do `SPEC.md:173` não cobre esses nomes (`4-patrulha-e-llm`, `6-coordenacao`) | Links quebrados passam no critério de pronto; só o passo P6 (links verificados, `SPEC.md:164`) pega |
| Saem `docs/referencias/*` (inclui `trabalhar-com-codex.md`) | `SPEC.md:128` | `AGENTS.md` (linha 6 do commit) aponta para `docs/referencias/trabalhar-com-codex.md` e a SPEC leva o `AGENTS.md` à raiz | Link quebrado na raiz; fora do escopo do enunciado |
| `frota-visao.rviz` e `frota.rviz` viram um só | `SPEC.md:110` | `subir.sh:16` e `:24` e `sim.launch.py:114` referenciam os dois nomes; a tabela da §5.2 não lista essa edição (o P3 cobre com a conferência de abrir o RViz) | Preserva a Req. 8 se `subir.sh` for ajustado no mesmo commit |
| Docs da task 2 de 4.238 para menos de ~2.000 linhas, repetições cortadas | `SPEC.md:147` | Boa chance de remover as afirmações falsas de prazo (README, arquitetura, missao-completa) ou de reproduzi-las | A SPEC não manda reconciliar doc e código; é a oportunidade de fazê-lo |
| Spec de reorganização não toca nas decisões de §2–7 (corredores e portas, watchdog, monotônico) | `SPEC.md:12` | Reserva de corredores e portas, watchdog de prazo e relógio ficam sem dono | Fora do escopo declarado, mas são os pontos que o laboratório e a Validação exigem |

## Maiores riscos para a avaliação

1. **Validação: retorno obrigatório no prazo não é garantido** (Não cumpre). O código desliga a volta por prazo e nenhum watchdog a substitui, enquanto o prompt da LLM e os docs dizem o contrário. Uma rodada em que faltem objetos só é válida se alguém mandar voltar a tempo. A SPEC mantém isso (D1 em aberto).
2. **Doc e diagrama afirmam o que o código não faz** (`README.md:3`, `arquitetura.md:30`, `missao-completa.md:304`, `:320`, SVG). Na banca isso é afirmação falsa sobre o requisito eliminatório. Reconciliar na P6.
3. **Laboratório não está pronto**: docas provisórias que o código recusa (`config.py:83-85`), sem `subir_lab.sh`, sem reserva de porta (e a SPEC retira o único código de reserva), docas a 0,5 m e câmera só validadas no Gazebo.
4. **Percepção só em Gazebo, com catálogo fechado**: frases do detector escritas à mão, falso positivo da mochila vermelha, alcance de 2 m, YOLOE a 194-260 ms por quadro competindo com a LLM por CPU (`RELATORIO.md:269`). Descrição livre e objetos reais do laboratório não resolvidos.
5. **Tolerância e relógio provisórios, e demonstração sem vídeo**: 0,5 m e relógio ROS ainda sem confirmação do professor; vídeo da demonstração não gravado e repetição por outra pessoa pendente (`entrega-1-relatorio.md:16-17`). Na SPEC: R4 contradiz `SPEC.md:143` e R5 mexe nas taxas de sensor.

## Não verificado

- Execução de qualquer teste, build, simulação ou rodada: a regra proibia. Todas as marcas "Exec. Isac" vêm dos docs dele; os logs ficam fora do Git e não são reconferíveis (inclui `logs/rodada-final-02-12.txt` e `logs/semana1-*`).
- Corpo de `ordem.py`, `mapa.py`, `detectores.py`, `percepcao_simulada.py` e das linhas 166-510 de `ciclo.py` (só nomes de funções e trechos por `git grep`).
- `arquitetura.png` e os demais binários (só o texto do SVG).
- Se a rodada de 02/12 final (semente 258) usou a câmera ou a percepção simulada; `rodada_sim.sh:20` dá a câmera como padrão no commit, mas o registro não diz.
- Quais testes dependem do padrão implícito `gulosa` (`logica.py:125`): `git grep` não acha a palavra em `test_*.py`, então a lista da SPEC (`SPEC.md:139`) não foi conferida.
- `task1/` (se a patrulha da task 1 cobre `patrulha.py` e a bateria) e o md5 de `mapas/mapa_lab_novo` (`SPEC.md:64`): fora das entradas permitidas.
- `docs/laboratorio/*`, guias 1 a 4 (só linhas de link) e `missao-completa.md` (só trechos por `git grep`).
