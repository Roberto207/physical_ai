# ADR-008: Um processo coordenador e um processo agente por robô, falando por tópicos ROS

**Status:** Aceito
**Data:** 2026-11-30

## Contexto

O requisito 3 pede um coordenador e um agente por robô. Cada robô tem namespace, Nav2 e AMCL próprios. O `TurtleBot4Navigator` bloqueia em `spin_until_future_complete`, então três no mesmo processo disputam o executor.

## Decisão

1. `coordenador.py`, processo único: memória (objetos e setores), regras do ADR-007 e LLM.
2. `agente.py --robo robotN`, um processo por robô com o próprio `TurtleBot4Navigator(namespace=...)`.
3. A comunicação usa tópicos ROS com JSON em `std_msgs/String`:
   - `/missao/ordens`, de coordenador para agentes;
   - `/<ns>/agente/relato`, de agente para coordenador;
   - `/missao/estado`, a memória publicada.

## Alternativas Consideradas

| Alternativa | Razão da rejeição |
|---|---|
| Tudo num processo, com threads | Três navigators no mesmo executor travam |
| Mensagens `.msg` próprias | Exige pacote colcon. JSON basta para 4 tipos de mensagem |
| LangGraph ou frameworks multiagente | Camada extra para 4 agentes; o laço do Ollama já resolve |

## Consequências

### Positivas
- Cada agente cai e volta sozinho.
- O tráfego pode ser gravado com `ros2 bag`.

### Negativas
- O formato do JSON é validado à mão.

### Mitigação
- Os esquemas ficam numa fonte única, com teste em `tests/`.
