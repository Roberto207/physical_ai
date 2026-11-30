# S4: supervisão numa só visão, registro e relatório

**Status:** aprovada em 2026-11-30 (portão da skill `sdd`) · **Data:** 2026-11-30 · **Semana:** 1 (simulação) · **Depende de:** S3 (`/missao/estado` e o JSONL)

**Antes de implementar (pessoas e agentes):**

1. Ler `docs/contexto/AGENTES.md`, o plano (`docs/plano-task2.md`, seção 3, requisito 8 e entregas 2 a 5) e a seção 2.3 da S3, que traz o contrato de `/missao/estado`.
2. Rodar o modo `antes` da skill `basico-bem-feito`. As referências estão em `docs/referencias.md`, seção 1 (RViz e Markers, rosbag2).
3. Nenhum comando desta spec foi executado.

---

## Parte 1: Define

### 1.1 Objetivo

Mostrar o mapa, os robôs, os objetos (com estado), as áreas visitadas, o tempo restante e as decisões numa única janela do RViz (requisito 8). A spec também fecha as entregas 3, 4 e 5:

- gravação da rodada (`ros2 bag`);
- resumo da rodada a partir do JSONL da S3;
- modelo de relatório;
- guia de execução completo.

### 1.2 Escopo

| Entra | Não entra |
|---|---|
| `supervisao.py`: lê `/missao/estado` e as poses do AMCL, publica `MarkerArray` | Painel web (Foxglove), salvo se o RViz pesar |
| `rviz/missao.rviz` | Gravar imagens das câmeras no bag |
| `scripts/gravar.sh` (`ros2 bag record` dos tópicos de missão) | Gerar o relatório final, que exige rodadas reais (F4) |
| `resumo.py`: JSONL → tabela de objetos, tempos e decisões em Markdown | |
| `docs/relatorio-modelo.md`; guia `docs/guias/rodada-simulada.md` completo | |

**Pronto quando:** R1 a R8 passam numa rodada simulada da S3, e o guia leva do zero à rodada gravada e resumida.

### 1.3 Requisitos (EARS)

| # | Requisito |
|---|---|
| R1 | ENQUANTO uma rodada estiver em andamento, o sistema DEVE publicar em `/missao/marcadores`, no frame `map`: um marcador por robô (nome e posição); um por doca; um por objeto conhecido (laranja se `localizado`, verde se `concluido`); um por ponto de observação (cinza se não visitado, azul se visitado); e um texto com o tempo restante, os objetos concluídos sobre o total e a última decisão com a origem. `rviz/missao.rviz` DEVE exibir esses marcadores sobre o mapa numa única janela. |
| R2 | QUANDO `/missao/estado` mudar ENTÃO os marcadores DEVEM refletir a mudança em até 1 s. |
| R3 | SE `/missao/estado` ficar mais de 3 s sem mensagem ENTÃO o texto do painel DEVE mostrar "sem estado do coordenador há N s". |
| R4 | QUANDO `scripts/gravar.sh` for executado ENTÃO o sistema DEVE gravar `/missao/estado`, `/missao/ordens`, os `/<ns>/agente/relato`, os `/<ns>/amcl_pose` e as detecções 3D, sem imagens, em `registros/`, até receber Ctrl+C. |
| R5 | QUANDO `resumo.py registros/<arquivo>.jsonl` for executado ENTÃO o sistema DEVE imprimir em Markdown: os objetos pedidos com estado final, detector, confirmador e tempo de conclusão; o tempo total até o último acoplamento; o número de decisões por origem (`llm`/`regra`); e as falhas e recusas. |
| R6 | SE o JSONL não tiver o evento de acoplamento final dos três robôs ENTÃO `resumo.py` DEVE marcar a rodada como "inválida: retorno incompleto". |
| R7 | QUANDO alguém, num terminal novo do PC do lab com a imagem já construída, colar apenas os blocos de comando de `docs/guias/rodada-simulada.md`, em ordem, ENTÃO o resultado DEVE ser um JSONL de rodada em `registros/` e o resumo do `resumo.py` impresso sem erro. |
| R8 | O sistema NÃO DEVE versionar no git os arquivos de bag. |

**DEVE**

- Desenhar tudo a partir de `/missao/estado` e das poses do AMCL. A supervisão não guarda estado próprio da missão: a memória é do coordenador.

**NÃO DEVE**

- Fazer o coordenador depender da S4. Ele funciona com a supervisão desligada.

---

## Parte 2: Design

### 2.1 O que já existe pronto (inventário)

| Necessidade | Peça pronta | Fonte |
|---|---|---|
| Visualização 3D com mapa e marcadores | RViz2 (`turtlebot4_desktop` já instalado na S1), displays `Map` e `MarkerArray` | `docs/referencias.md` 1 |
| Mapa | `/<ns>/map` publicado pelo `map_server` de cada robô (o mesmo conteúdo nos três) | `docs/referencias.md` 2.3 |
| Gravação | `ros2 bag record` | `docs/referencias.md` 1 |
| Painel web (reserva) | `foxglove_bridge` | `docs/referencias.md` 2.6 |

### 2.2 Arquivos

| Arquivo | Responsabilidade | Linhas (estimativa) |
|---|---|---|
| `supervisao.py` | Nó: assina `/missao/estado` e `/<ns>/amcl_pose`; timer de 2 Hz publica `/missao/marcadores` (`visualization_msgs/MarkerArray`) | ~120 |
| `rviz/missao.rviz` | Gerado salvando a configuração no próprio RViz: `Map` em `/robot1/map`, `MarkerArray` e, opcionalmente, os `LaserScan` | gerado, não contado |
| `scripts/gravar.sh` | `ros2 bag record -o registros/<data>` com a lista de tópicos de R4 | ~15 |
| `resumo.py` | JSONL → Markdown (R5, R6) | ~70 |
| `tests/test_resumo.py` | R5 e R6 com um JSONL de exemplo | ~40 |
| `.gitignore` (alterado) | Ignora os bags em `registros/` e mantém os JSONL | +2 |
| `docs/relatorio-modelo.md` | Seções da entrega 5: resultados por rodada (saída do `resumo.py`), intervenções humanas, falhas, limitações, diagrama (plano, seção 4) | doc |
| `docs/guias/rodada-simulada.md` (completado) | Supervisão, gravação e resumo | doc |

Orçamento: cerca de 250 linhas de código.

### 2.3 Três pilares de produção

| Pilar | Como a S4 atende |
|---|---|
| Identidade | Cor e rótulo fixos por robô; o texto da última decisão mostra a origem |
| Observabilidade | R3 deixa visível a perda do coordenador. O bag permite rever qualquer rodada no RViz (`ros2 bag play`) |
| Rastreabilidade | `resumo.py` liga cada objeto concluído aos dois robôs e aos tempos; o relatório cita o arquivo de cada rodada |

### 2.4 Passos

| Passo | O que fazer | Verificar antes de seguir |
|---|---|---|
| **P1** | `supervisao.py` e `rviz/missao.rviz` | R1 a R3 com uma rodada da S3 |
| **P2** | `scripts/gravar.sh`, `resumo.py` e `tests/test_resumo.py`; `.gitignore` | R4 a R6 e R8 |
| **P3** | `docs/relatorio-modelo.md`; o guia completo, seguido do zero num terminal novo; documento de tarefa | R7. É o fechamento da semana 1 |

### 2.5 Riscos

| Risco | Resposta |
|---|---|
| O RViz com três robôs pesa no PC | Desligar os `LaserScan`; em último caso, `foxglove_bridge` (fica para depois) |
| O bag cresce rápido | Sem imagens (R4); detecções 3D são pequenas |

### 2.6 Fica para depois

| Item | Entra quando |
|---|---|
| Foxglove | O RViz não der conta, ou a banca pedir acesso pelo navegador |
| Gravar imagens comprimidas | O relatório precisar de vídeo da câmera; a gravação de tela do RViz e do Gazebo cobre a demonstração |
