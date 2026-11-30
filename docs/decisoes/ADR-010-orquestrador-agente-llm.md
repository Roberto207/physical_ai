# ADR-010: O orquestrador é um agente LLM com laço de ferramentas

**Status:** Aceito (substitui em parte o ADR-007)
**Data:** 2026-11-30

## Contexto

No ADR-007, o código decide quando consultar a LLM e oferece uma ferramenta por ponto de decisão. A LLM só preenche argumentos: não há agente orquestrador, como pedem "Coordenador + um agente por robô" e o reasoning do enunciado.

## Decisão

1. A cada evento, o coordenador abre um turno com estado, eventos, últimas decisões e todas as ferramentas.
2. A LLM escolhe as ferramentas. O código valida, executa e devolve resultado ou motivo da recusa, até `esperar` ou o limite do turno.
3. Continuam como regra: retorno por tempo, tolerância, confirmação por outro robô e metas válidas. Obrigação não cumprida no turno é preenchida por regra.
4. Os agentes dos robôs seguem com uma chamada (`proximo_ponto`). Sem framework.

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| Fluxo fixo do ADR-007 | A LLM não dirige a missão |
| LLM sem regras | Resposta ruim invalidaria a rodada |
| LangGraph | Camada extra; o laço do Ollama basta |

## Consequências

### Positivas
- Um turno combina várias ações; a recusa permite correção.

### Negativas
- Mais chamadas e latência; testes mais difíceis.

### Mitigação
- Limites por turno, modelo medido, laço testado com modelo falso, chamadas registradas.
