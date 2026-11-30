# Physical AI: busca colaborativa com três TurtleBots 4

Projeto AKCIT (INF-UFG), com ROS 2 Humble nos robôs reais. Esta branch (`multi_agentes`) começa do zero a task 2: três robôs buscam objetos pedidos em linguagem natural, com um coordenador e um agente por robô sobre a mesma LLM. Enunciado: `task_multi_agentes.jpeg` (fora do git), transcrito em `docs/contexto/projeto.md`.

Ainda não há código. A task 1 (patrulha e comandos por LLM) está na tag `task1-concluida` e na branch `refactor/reformulacao-task1`.

## Mapa das pastas

```text
docs/contexto/   regras para agentes, projeto, máquinas e robôs
docs/decisoes/   decisões de arquitetura (vazia)
docs/guias/      guias de uso (vazia)
docs/tarefas/    um documento por tarefa (vazia)
mapas/           mapa do laboratório e pontos medidos
.claude/         skills do Claude Code
.github/         CI: ruff e, quando houver testes em tests/, pytest
```

Regras para agentes de IA: `docs/contexto/AGENTES.md`. Máquinas, rede e itens em aberto: `docs/contexto/maquinas.md`.
