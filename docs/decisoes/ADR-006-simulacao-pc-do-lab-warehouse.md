# ADR-006: Simulação dos três robôs no PC do laboratório, no mundo warehouse oficial

**Status:** Aceito
**Data:** 2026-11-30

## Contexto

A semana 1 da task 2 é em simulação (`docs/plano-task2.md`). Cada TurtleBot 4 simulado tem lidar e câmera RGBD. O manual recomenda GPU dedicada; o notebook tem 7,4 GiB e GPU integrada.

## Decisão

1. O Ignition Fortress roda no PC do laboratório, com os launches oficiais de `turtlebot4_ignition_bringup`.
2. O mundo é o `warehouse` oficial, com o mapa `warehouse.yaml` pronto.
3. O notebook só edita e roda testes sem ROS.

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| Notebook com teto de memória | Três câmeras renderizadas não cabem em 7,4 GiB com GPU integrada |
| Réplica do laboratório gerada do `mapa_lab_novo.pgm` | Cerca de 60% do mapa está sem dados, então faltariam paredes. Fica como opção depois do mapa completo (semana 2) |

## Consequências

### Positivas
- Nenhum código de mundo ou mapa.

### Negativas
- As coordenadas não são as do laboratório.
- Só dá para testar onde o PC estiver.

### Mitigação
- Docas e setores vêm de arquivo, nunca de constante no código.
