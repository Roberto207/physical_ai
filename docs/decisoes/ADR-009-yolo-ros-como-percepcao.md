# ADR-009: Percepção com yolo_ros (COCO, profundidade e tf2 para o mapa)

**Status:** Aceito, condicionado ao portão de validação da spec S2
**Data:** 2026-11-30

## Contexto

O requisito 2 pede identificar objetos e estimar a posição no mapa. O `yolo_ros` (mgonzs13) detecta com modelos Ultralytics e, com `use_3d`, projeta cada caixa para um frame via profundidade e tf2.

## Decisão

1. Roda um `yolo_ros` por robô no PC, com `target_frame=map`.
2. Os objetos da simulação são de classes COCO.
3. A spec S2 começa por um portão que confere
argumentos no ramo humble, licença, FPS na CPU e detecção de modelos renderizados. Se falhar: plano B, nó próprio com `ultralytics`, `image_geometry` e `tf2`.

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| Pose verdadeira do Gazebo | Não existe no robô real |
| Vocabulário aberto (YOLO-World, OWL-ViT) | Sem pacote Humble com profundidade, e mais pesado |
| Detecção embarcada na OAK-D | Não existe na simulação; reavaliar na semana 2 |

## Consequências

### Positivas
- O mesmo pipeline serve à simulação e ao robô real.

### Negativas
- As classes são fixas: o pedido em linguagem natural precisa cair numa classe COCO.
- Os pesos da Ultralytics são AGPL-3.0.

### Mitigação
- A LLM mapeia o pedido para uma classe; fora da lista, recusa registrada.
