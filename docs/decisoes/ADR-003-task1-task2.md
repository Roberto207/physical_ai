# ADR-003: uma pasta por task no physical_ai (`task1/` e `task2/`)

**Status:** Aceito em 2026-12-03 (portão da spec `task2/specs/reorganizacao/SPEC.md`)
**Data:** 2026-12-03

## Contexto

A task 2 (busca colaborativa com três TurtleBots 4) foi feita pelo Isac em outro repositório (`isasthe/turtlebot4`, `7adf55c`). O `physical_ai` tem só a task 1 na raiz. As duas usam Docker, ROS 2 Humble e o mesmo mapa do laboratório, mas imagens, scripts e docs diferentes.

## Decisão

Mover a task 1 para `task1/` e trazer a task 2, enxuta, para `task2/`. Ficam na raiz só o que vale para as duas: `README.md`, `.github/`, `.claude/`, `AGENTS.md`, `ruff.toml`, `.gitignore`, `.gitattributes`.

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| Task 2 numa pasta nova, task 1 na raiz | Assimétrico: a raiz continuaria parecendo só da task 1 |
| Task 2 na raiz, task 1 arquivada | A task 1 ainda roda no robô |

## Consequências

### Positivas

- Cada task tem pasta, imagem e docs próprios.

### Negativas

- Caminhos da task 1 mudam no CI, no `.claude/` e nos docs.
- O mapa do laboratório fica em duas cópias.

### Mitigação

- Caminhos relativos dentro de `task1/` não mudam; o CI confere.
- O README do mapa na task 2 registra a origem e o md5.
