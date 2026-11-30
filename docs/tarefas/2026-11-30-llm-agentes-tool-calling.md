# 2026-11-30: como a LLM, o coordenador e os agentes funcionam (e validação contra o enunciado)

**Registro histórico.** Este documento descreve o desenho anterior ao ADR-010, que tornou o orquestrador um agente LLM e corrigiu as falhas da seção 6. O desenho atual está em `docs/arquitetura-prevista.md`.

## Resposta direta

O previsto é: um prompt leva o estado da rodada à LLM, a LLM escolhe uma ferramenta (função com argumentos em JSON), o código valida, o coordenador manda ordens aos agentes, e cada agente move o seu robô pelo Nav2. Três precisões:

1. A LLM não fala com robô nem com o ROS. Ela só devolve texto estruturado ao programa que a chamou.
2. Os agentes não mandam velocidade. Mandam **metas** (poses no mapa) e as ações `undock` e `dock`; quem calcula o caminho e publica `cmd_vel` é o Nav2.
3. Parte das decisões é **regra fixa em código** e vale mesmo sem a LLM.

Não é um nó por função. São processos por papel: um coordenador, um agente por robô e a supervisão.

A validação contra o enunciado achou cinco pontos a corrigir nas specs (seção 6). Nada foi executado; os arquivos `.py` e os YAML de configuração citados aqui ainda não existem.

## 1. O que é tool calling

*Tool calling* é um recurso da API do modelo: junto com a conversa, o programa envia a lista de funções disponíveis, cada uma com nome, descrição e esquema JSON dos parâmetros. O modelo pode responder com o nome de uma função e os argumentos, em vez de texto livre. O modelo não executa nada.

Pedido ao Ollama (`POST /api/chat`). O formato segue a documentação oficial; nomes de campos e valores são ilustrativos, porque os prompts e os esquemas ainda não foram escritos:

```json
{
  "model": "qwen2.5:7b",
  "stream": false,
  "messages": [
    {"role": "system", "content": "Você coordena três robôs numa busca. Responda chamando uma ferramenta."},
    {"role": "user", "content": "t_restante=570 s. Setores livres: setor_a, setor_b, setor_c. Docas: robot1 (...), robot2 (...), robot3 (...)."}
  ],
  "tools": [{
    "type": "function",
    "function": {
      "name": "distribuir_setores",
      "description": "Atribui setores livres aos robôs, sem repetir setor",
      "parameters": {
        "type": "object",
        "required": ["robot1", "robot2", "robot3"],
        "properties": {
          "robot1": {"type": "array", "items": {"type": "string"}},
          "robot2": {"type": "array", "items": {"type": "string"}},
          "robot3": {"type": "array", "items": {"type": "string"}}
        }
      }
    }
  }]
}
```

Resposta (trecho):

```json
{"message": {"role": "assistant", "tool_calls": [
  {"function": {"name": "distribuir_setores",
                "arguments": {"robot1": ["setor_a"], "robot2": ["setor_c"], "robot3": ["setor_b"]}}}
]}}
```

A partir daí é código nosso:

1. **Validar** (S3, R2): o nome é uma ferramenta oferecida, os tipos batem, os setores existem e não se repetem.
2. **Aplicar** a ordem, se válida.
3. **Usar a regra de reserva** (S3, R3) se for inválida, se vier texto em vez de chamada, ou se passar de 20 s. A decisão fica registrada como `regra`.

A documentação lida não descreve opção para obrigar o modelo a chamar uma ferramenta, nem garante que os argumentos obedeçam ao esquema. Por isso a validação é obrigatória.

**Diferença para o laço de agente comum.** No exemplo oficial, o resultado da função volta ao modelo (mensagem `role: "tool"`) para ele continuar. No desenho da S3, `llm.chamar` faz **uma chamada, uma decisão**: não há retorno ao modelo. A LLM não guarda memória entre chamadas; a memória (objetos, setores, pontos visitados) está no coordenador e é enviada no prompt a cada vez.

## 2. Quando a LLM é chamada

| Quem chama | Ferramenta | Momento | Regra de reserva |
|---|---|---|---|
| Coordenador | `interpretar_pedido` | Início da rodada | Tabela português → classes COCO |
| Coordenador | `distribuir_setores` | Lista de objetos definida | Setor livre mais próximo da doca |
| Coordenador | `pedir_confirmacao` | Objeto localizado | Robô mais próximo que não seja o detector |
| Coordenador | `revisar_plano` | Localizado, concluído, setor esgotado, falha | Mantém o plano e realoca o ocioso |
| Coordenador | `retornar` | **Não especificado** (ponto 4 da seção 6) | Retorno forçado por tempo |
| Agente | `proximo_ponto` | Antes de cada ponto do setor | Ponto mais próximo |

Regras que a LLM não revoga (ADR-007): relógio de 600 s, retorno forçado, tolerância de posição e "quem confirma é outro robô". A LLM também não vê imagens: quem detecta é o `yolo_ros`, e a LLM recebe texto.

## 3. Coordenador, agentes e movimento

```mermaid
sequenceDiagram
  participant O as Operador
  participant C as coordenador.py
  participant L as Ollama
  participant A as agente.py (robotN)
  participant N as Nav2 e Create 3
  O->>C: --pedido "uma mochila e uma garrafa"
  C->>L: prompt + interpretar_pedido
  L-->>C: backpack, bottle
  C->>L: estado + distribuir_setores
  L-->>C: setores por robô
  C->>A: /missao/ordens (undock, buscar)
  A->>L: pontos restantes + proximo_ponto
  L-->>A: ponto_id
  A->>N: undock, meta no map, spin 360°
  N-->>A: resultado da ação
  A->>C: relato (avistamento, ponto_visitado, falha)
  C->>A: ordem confirmar (outro robô)
  C->>A: ordem retornar
  A->>N: meta perto da doca, dock
  A->>C: relato acoplado
```

| Peça | Decide | Não faz |
|---|---|---|
| LLM | Classes do pedido, setores, confirmador, replanejamento, ordem dos pontos | Não publica em tópico nem manda meta |
| `coordenador.py` | Orquestra: guarda a memória, chama a LLM, valida, aplica regras, publica ordens, grava o JSONL | Não move robô |
| `agente.py` | Executa as ordens do seu robô, escolhe o próximo ponto, relata | Não altera o estado global |
| Nav2 | Caminho, desvio por lidar, `cmd_vel` | Não sabe da missão |
| Create 3 | Execução de `undock` e `dock` | |

O orquestrador é o código do coordenador; a LLM é consultada por ele. Cada agente é um programa com uma única decisão por LLM (`proximo_ponto`); o resto é execução. A banca pode questionar se isso basta para chamá-lo de agente.

Comandos do agente, da classe `TurtleBot4Navigator` (que herda de `BasicNavigator`):

| Comando | O que faz |
|---|---|
| `undock()` | Ação do Create 3: sai de ré e gira 180° |
| `goToPose(pose)` | Envia a meta ao Nav2 e retorna sem esperar o fim |
| `isTaskComplete()`, `getResult()`, `cancelTask()` | Acompanha, lê o resultado, cancela |
| `spin(6.28)` | Giro no lugar para a câmera observar |
| `dock()` | Ação do Create 3: procura a doca por perto, alinha e acopla |

## 4. É um nó por função?

Não. **Nó** é um participante do ROS (publica, assina, usa ações). **Processo** é um programa em execução e pode ter mais de um nó. **Função** e **ferramenta** são código dentro de um processo.

| Nosso código | Processos | Nós ROS |
|---|---|---|
| `coordenador.py` | 1 | 1 |
| `agente.py --robo robotN` | 3 | 2 cada: o navigator e o nó de tópicos |
| `supervisao.py` | 1 | 1 |
| `missao.py`, `llm.py`, `robo.py` | 0 (módulos importados) | 0 |
| **Total** | **5** | **8** |

- As seis ferramentas não são nós: são esquemas em `missao.py`, com o efeito aplicado pelo coordenador ou pelo agente.
- A LLM não tem nó: `llm.py` fala HTTP com o servidor Ollama.
- Nav2, AMCL, `yolo_node`, Gazebo e RViz trazem os próprios nós, de terceiros.

**Por que dois nós no agente.** O navigator atende os próprios callbacks chamando `rclpy.spin_until_future_complete(self, ...)`. As detecções e ordens precisam chegar enquanto ele navega, então o segundo nó roda num executor (o laço que atende callbacks) em outra thread. O exemplo oficial `patrol_loop.py` usa a mesma estrutura.

**Por que um processo por robô (ADR-008).** Três navigators no mesmo processo disputariam o executor global. O uso do `spin_until_future_complete` foi confirmado no código; a falha com três juntos não foi testada.

## 5. Validação contra o enunciado

Base: `docs/contexto/enunciado-task2.md`.

| Texto do enunciado | Cobertura no desenho | Situação |
|---|---|---|
| Até 4 objetos, em linguagem natural, posições desconhecidas | `interpretar_pedido`; busca por setores; detecção pela câmera | Coberto só para classes COCO; o enunciado não restringe os objetos |
| "a LLM decide busca, confirmação e retorno" | Ferramentas da seção 2 | **Parcial**: pontos 2 e 4 |
| 1. Mapa único, mesmo referencial | S1: três AMCL com o mesmo mapa | Coberto |
| 2. Identificar e posicionar objetos | S2: `yolo_ros` em `map` | Coberto, a validar |
| 3. Coordenador + agente por robô; mesma LLM | ADR-008; S3 R1 | Coberto |
| 4. Distribuir, revisar, decidir retorno | S3 R6, R7, R15 | **Parcial**: ponto 4 |
| 5. Áreas visitadas e três estados | S3 R8, R9 | Coberto |
| 6. Metas válidas, da saída ao reacoplamento | S3 R10, R11 | **Problema**: pontos 1 e 5 |
| 7. Outro robô confirma enquanto a busca continua | S3 R12 a R14 | **Conflito interno**: pontos 2 e 3 |
| 8. Supervisão numa só visão | S4 | Coberto |
| 10 min até os três reacoplados; retorno obrigatório | S3 R4, R15 | Depende do ponto 1 |
| Concluído = detectado e confirmado, na tolerância | S3 R13, R14 | Coberto; valor da tolerância em aberto |
| Entrega 2: diagrama de agentes, ferramentas e comunicação | Plano, seção 4 | Falta listar as ferramentas no diagrama |

O enunciado não exige tool calling, Ollama, regras de reserva nem um processo por robô. São escolhas do projeto.

## 6. Pontos a corrigir nas specs (ainda não alterados)

| # | Problema | Evidência | Correção proposta |
|---|---|---|---|
| 1 | O retorno não prevê voltar para perto da doca antes do `dock()` | A documentação do Create 3 diz que a ação falha se o robô estiver longe; o `patrol_loop.py` oficial navega até perto da doca antes. S1 R5 vai a um ponto a pelo menos 2 m e chama `dock` | Pose de aproximação por robô no YAML; `retornar` = meta nela e depois `dock()`; ajustar S1 R5, S3 e `tempo_de_volta` |
| 2 | R12 exige a ordem `confirmar` em 2 s, e R3 dá 20 s à LLM | `docs/specs/S3-agentes.md` | Tempo limite próprio para `pedir_confirmacao`, medido no P2, e R12 contado a partir da decisão. Como está, a regra decide sempre que a LLM passar de 2 s |
| 3 | R7 aplica `revisar_plano` quando um objeto é localizado; R12 proíbe ordem nova ao detector e ao terceiro robô nesse evento | `docs/specs/S3-agentes.md` | Tirar "objeto localizado" dos eventos do R7 |
| 4 | Nenhum requisito diz quando a LLM recebe a ferramenta `retornar` | S3 R7 e R15 | Oferecer `retornar` junto de `revisar_plano` em cada evento de revisão |
| 5 | S3 2.5 manda usar `startToPose` e cancelar com `cancelTask` quando chega ordem nova; `startToPose` só devolve o controle no fim da meta | `turtlebot4_navigator.py`, a partir da linha 266 | Usar `goToPose` com laço em `isTaskComplete()` que verifica ordens novas |

Também seguem sem definição: texto dos prompts, temperatura, tamanho de contexto, modo de raciocínio e quantas chamadas o Ollama atende em paralelo. O Ollama mantém o modelo carregado por 5 min por padrão (`keep_alive`); a primeira chamada inclui a carga. Como `proximo_ponto` é chamado antes de cada ponto, o robô fica parado enquanto a resposta não chega.

## O que foi feito, onde e para quê

| Arquivo | Para que serve |
|---|---|
| Este documento | Registrar o funcionamento previsto da LLM e dos agentes e a validação contra o enunciado |
| `docs/tarefas/README.md` | Linha de registro |

## Verificado

Leitura em 2026-11-30:

- Enunciado transcrito, plano, specs e ADRs 007 e 008.
- [Ollama, tool calling](https://docs.ollama.com/capabilities/tool-calling) e [API](https://github.com/ollama/ollama/blob/main/docs/api.md) (formato da chamada, `keep_alive`).
- [`robot_navigator.py`](https://github.com/ros-planning/navigation2/blob/humble/nav2_simple_commander/nav2_simple_commander/robot_navigator.py): `BasicNavigator` herda de `Node` e usa `spin_until_future_complete`.
- [`turtlebot4_navigator.py`](https://github.com/turtlebot/turtlebot4/blob/humble/turtlebot4_navigation/turtlebot4_navigation/turtlebot4_navigator.py): `undock`, `dock` e `startToPose` bloqueiam até o fim.
- [`patrol_loop.py`](https://github.com/turtlebot/turtlebot4_tutorials/blob/humble/turtlebot4_python_tutorials/turtlebot4_python_tutorials/patrol_loop.py): nó de tópicos em thread própria; meta perto da doca antes do `dock()`.
- [Create 3, docking](https://iroboteducation.github.io/create3_docs/api/docking/) (lido no código-fonte da página).

## Não verificado

- Nenhum comando de ROS, Gazebo ou Ollama foi executado; o exemplo de chamada não foi enviado a um modelo.
- Se a doca simulada falha à distância como a documentação descreve para o Create 3.
- A falha de três navigators no mesmo processo.

## Efeito prático

- Antes de implementar a S3, decidir os cinco pontos da seção 6; o 1 afeta também a S1.
- Para a banca: explicar que a LLM escolhe, o código valida e aplica, o Nav2 move, e que o retorno no prazo é garantido por regra.
