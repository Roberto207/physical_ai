# 2026-11-30: orquestrador como agente LLM e correção de sete falhas

## Resposta direta

O coordenador passa a conter um **agente orquestrador**: a LLM em laço, com todas as ferramentas e memória (ADR-010). A S3 foi reescrita com isso e com a correção de sete falhas. A oitava (setores esgotados) tem proposta em `docs/arquitetura-prevista.md`, seção 10, sem aprovação. A decisão foi aprovada pelo Roberto; **o texto revisado da S3 e do R5 da S1 aguarda aprovação**. Nenhum código foi escrito e nada foi executado.

## O que foi feito, onde e para quê

| Arquivo | Mudança |
|---|---|
| `docs/decisoes/ADR-010-orquestrador-agente-llm.md` | Decisão nova |
| `docs/decisoes/ADR-007-llm-fora-do-laco-de-controle.md` e `docs/decisoes/README.md` | ADR-007 substituído em parte; índice atualizado |
| `docs/specs/S3-agentes.md` | Turno do orquestrador, ferramentas, obrigações por regra, requisitos R17 a R27 |
| `docs/specs/S1-mundo-simulado.md` | Pose de aproximação antes do `dock` (R5 e arquivos) |
| `docs/arquitetura-prevista.md` | Orquestrador, fluxo, fallback, variáveis e proposta da oitava falha |
| `docs/plano-task2.md` e `README.md` | Alinhados ao ADR-010 e ao novo orçamento |
| `docs/tarefas/2026-11-30-llm-agentes-tool-calling.md` | Marcado como registro do desenho anterior |

## Correção de cada falha

| # | Falha | Correção | Onde na S3 |
|---|---|---|---|
| 1 | `dock` longe da doca | Aproximação antes do `dock`, até 3 tentativas | R10, R24; S1 R5 |
| 2 | Confirmar em 2 s com LLM de 20 s | Prazo de 2 turnos mais 1 s | R12 |
| 3 | Replanejar contra proibir ordem nova | Um turno decide tudo; o código só exige que a busca não pare | R7, R12, R17 |
| 4 | `retornar` sem gatilho | Oferecida em todo turno, com limite para antecipar | R23 |
| 5 | `startToPose` bloqueia | `goToPose` com acompanhamento e cancelamento | R20, 2.6 |
| 6 | Queda do coordenador ou de um agente | Sinal de vida nos dois sentidos | R25 a R27 |
| 7 | Confirmador não vê o objeto | Resultado `nao_visto`; descarte após dois robôs | R21, R22 |

Também ficou definido que a velocidade média é medida no passo P3 da S3 (antes, a S3 a atribuía à S1, que não a previa).

## Verificado

- Texto revisado contra o enunciado transcrito e os métodos dos navigators lidos no código.
- Caminhos citados e tamanho do ADR-010 (até 200 palavras), conferidos por comando.

## Não verificado

- Nada foi executado.
- O crítico de requisitos EARS da skill `sdd` não foi rodado sobre o texto revisado.

## Efeito prático

Aprovar ou ajustar o texto da S3 e do R5 da S1 e decidir a proposta da oitava falha. A S1 continua sendo o primeiro passo de implementação.
