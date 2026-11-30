# ADR-007: LLM decide o plano; relógio, retorno e confirmação são regras fixas

**Status:** Substituído em parte pelo ADR-010 (itens 1 e 2); o item 3 continua valendo
**Data:** 2026-11-30

## Contexto

O enunciado diz que "a LLM decide busca, confirmação e retorno" e exige os três robôs nas docas em 10 min. A LLM local leva segundos por resposta e pode devolver ação inválida.

## Decisão

1. Coordenador e agentes usam a mesma LLM pelo tool calling do Ollama: interpretar o pedido, distribuir setores, pedir confirmação, revisar o plano, retornar.
2. Toda chamada é validada por esquema antes de virar ordem; se inválida ou atrasada, vale uma regra determinística.
3. Regras fora da LLM, que ela não revoga:
   - o relógio de 10 min;
   - o retorno forçado pelo tempo estimado de volta;
   - a tolerância;
   - "quem confirma é sempre outro robô".

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| LLM no laço de controle (decide cada meta) | Latência de segundos e risco de não voltar a tempo |
| Sem LLM (só heurística) | Contraria o requisito 3 e o "a LLM decide" do enunciado |

## Consequências

### Positivas
- O retorno no prazo não depende da LLM.

### Negativas
- Duas fontes de decisão para explicar no relatório.

### Mitigação
- Cada decisão é registrada com a origem (`llm` ou `regra`).
