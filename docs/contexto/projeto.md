# O projeto: briefing, escopo e missões

## 1. Briefing original (mensagem do coordenador)

Projeto AKCIT sobre Physical AI com gêmeos digitais (INF-UFG).

- Problemas com diferentes tipos de robôs e plataformas (humanoides, quadrúpedes, com rodas etc.).
- Objetivo: combinar sensores, gêmeos digitais e atuação no mundo físico, com agentes capazes de agir, planejar e interagir.
- Objetivo secundário: formar mais pessoas em robótica e Physical AI.

Definido na primeira reunião:

- Nossa equipe (pouca base em robótica) estuda: ROS, Docker, Linux e, principalmente, a documentação do TurtleBot.
- TurtleBot é o robô de aprendizado inicial.

## 2. Escopo

- Duração: cerca de 10 meses (a confirmar com o coordenador).
- Produto final: ainda indefinido.
- Robôs previstos: humanoides, quadrúpedes, com rodas etc. Os TurtleBots são o aprendizado inicial.
- Gêmeo digital do INF já existe. A plataforma não foi confirmada, mas o Gazebo foi citado.
- Os robôs estão fisicamente no INF.

Dois níveis de objetivo na equipe:

| Nível | Quem | Objetivo |
|---|---|---|
| Iniciante | quem está começando | Entender como o robô funciona (hardware, software, IA) e saber operá-lo |
| Avançado | parte mais experiente da equipe, e nós depois | Pesquisar e aplicar o que funciona e o que não funciona em cada área de Physical AI, com possibilidade de publicar |

## 3. Task 2 (atual): busca colaborativa com três TurtleBots 4

O enunciado é a imagem `task_multi_agentes.jpeg`, na raiz do repositório. Ela está no `.gitignore`: não chega a outra máquina por `git pull`. O resumo abaixo é uma transcrição dela; em caso de divergência, vale a imagem.

Até 4 objetos por rodada, pedidos em linguagem natural e em posições desconhecidas. A LLM decide busca, confirmação e retorno. Etapas: saída dos docks → busca distribuída → detecção e aviso → confirmação por outro robô → retorno aos docks.

| # | Requisito | Enunciado |
|---|---|---|
| 1 | Mapeamento e localização | Mapa único; três robôs no mesmo referencial |
| 2 | Percepção visual | Identificar os objetos e estimar suas posições no mapa |
| 3 | Arquitetura multiagente | Coordenador + um agente por robô; mesma LLM central |
| 4 | Reasoning | Distribuir a busca, revisar o plano e decidir quando retornar |
| 5 | Memória e comunicação | Áreas visitadas e estados: não encontrado, localizado, concluído |
| 6 | Execução | Metas válidas para o Nav2, da saída ao reacoplamento nos docks |
| 7 | Confirmação cruzada | Outro robô verifica o alvo enquanto a busca continua |
| 8 | Supervisão | Mapa, objetos, tempo restante e decisões numa só visão |

**Entregas:** código, configurações e instruções de execução; diagrama dos agentes, ferramentas e comunicação; demonstração completa (docks → busca → confirmação → docks); registro de observações, decisões, objetos concluídos e tempos; relatório com resultados, intervenções, falhas e limitações.

**Regras e pontuação (rodadas alternadas):**

- 10 min por rodada, do comando de início até os três reacoplados.
- Objeto concluído: detectado por um robô e confirmado por outro, dentro da tolerância.
- Mais objetos concluídos vence; no empate, o menor tempo.
- O retorno dos três aos docks no prazo é obrigatório.

### Perguntas em aberto

- [ ] Data de entrega, e se "pronto" é em simulação ou no robô real
- [ ] Onde será a prova (o laboratório atual?) e quais são os objetos
- [ ] A "LLM central" pode ser um modelo local (Ollama), ou a prova exige outro
- [ ] O terceiro robô já está disponível? Qual é o namespace dele
- [ ] Qual é a tolerância de posição da confirmação cruzada
- [ ] Modelo do TurtleBot 4 (o log diz `OAK-D-PRO`, a câmera do modelo padrão)

## 4. Task 1 (histórico)

Patrulha do TurtleBot 4 (`patrol_loop`, sobre o `TurtleBot4Navigator`) e comandos em português interpretados por uma LLM local (Ollama, `qwen2.5:1.5b`). Código, guias, decisões e o que não chegou a ser validado no robô estão na tag `task1-concluida` e, na versão enxuta posterior, na branch `refactor/reformulacao-task1`. Nada disso foi trazido para a task 2.

## 5. Fontes oficiais

Quando não souber como fazer uma atividade, ou ao planejar uma etapa, comece por elas. Use o ramo `humble`, a distro do robô.

| Link | O que há |
|---|---|
| [Manual do TurtleBot 4](https://turtlebot.github.io/turtlebot4-user-manual/) | Setup, rede e tutoriais, inclusive o do TurtleBot 4 Navigator |
| [Resources do manual](https://turtlebot.github.io/turtlebot4-user-manual/overview/resources.html) | Índice dos repositórios e documentos: ROS 2, Nav2, SLAM Toolbox, pacotes do TurtleBot 4, Create 3, câmera e lidar |
| [Vários robôs](https://turtlebot.github.io/turtlebot4-user-manual/tutorials/multiple_robots.html) | Tutorial oficial de múltiplos TurtleBots 4 |
| [turtlebot4_tutorials](https://github.com/turtlebot/turtlebot4_tutorials/tree/humble) | Código de exemplo oficial |
