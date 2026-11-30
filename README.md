# Physical AI: busca colaborativa com três TurtleBots 4

Projeto AKCIT (INF-UFG), com ROS 2 Humble nos robôs reais. Esta branch (`multi_agentes`) começa do zero a task 2: três robôs buscam objetos pedidos em linguagem natural, com um coordenador e um agente por robô sobre a mesma LLM. Enunciado: `task_multi_agentes.jpeg`, transcrito em `docs/contexto/enunciado-task2.md`. Plano: `docs/plano-task2.md` (semana 1 em simulação, semana 2 nos robôs reais).

Ainda não há código: as specs da semana 1 estão em `docs/specs/`. A task 1 (patrulha e comandos por LLM) está na tag `task1-concluida` e na branch `refactor/reformulacao-task1`.

## Mapa das pastas

```text
docs/plano-task2.md    plano de prosseguimento da task 2
docs/arquitetura-prevista.md  nós, LLM, agentes, fluxo da rodada e variáveis
docs/referencias.md    documentação oficial, código de referência e artigos
docs/specs/      specs S1 a S4 (semana 1, simulação)
docs/contexto/   enunciado, regras para agentes, projeto, máquinas e robôs
docs/decisoes/   decisões de arquitetura (ADR-006 a 010)
docs/guias/      guias de uso (vazia)
docs/tarefas/    um documento por tarefa
mapas/           mapa do laboratório e pontos medidos
.claude/         skills do Claude Code
.github/         CI: ruff e, quando houver testes em tests/, pytest
```

Regras para agentes de IA: `docs/contexto/AGENTES.md`. Máquinas, rede e itens em aberto: `docs/contexto/maquinas.md`.
