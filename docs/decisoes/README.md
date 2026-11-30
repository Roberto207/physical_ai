# Decisões de arquitetura (ADRs)

Um ADR registra uma decisão cara de reverter: contexto, decisão, alternativas rejeitadas e consequências, em até 200 palavras. ADR antigo não se apaga; quando é substituído, ganha `Status: Substituído por ADR-NNN`.

A numeração continua a da task 1. Os ADR-001 a ADR-005 estão na tag `task1-concluida`. O ADR-001 (tudo em ROS 2 Humble) continua valendo. O ADR-003 previa que a task 2 remontaria a simulação a partir do launch oficial de vários robôs, e o ADR-006 cumpre isso.

| ADR | Decisão em uma linha | Status |
|---|---|---|
| `ADR-006-simulacao-pc-do-lab-warehouse.md` | Simulação dos 3 robôs no PC do lab, no mundo `warehouse` oficial; réplica do lab depois | Aceito |
| `ADR-007-llm-fora-do-laco-de-controle.md` | A LLM planeja; relógio, retorno, tolerância e "quem confirma" são regras fixas | Substituído em parte pelo ADR-010 |
| `ADR-008-processos-por-robo-e-coordenador.md` | Um processo coordenador e um agente por robô, com JSON em tópicos ROS | Aceito |
| `ADR-009-yolo-ros-como-percepcao.md` | `yolo_ros` (COCO, profundidade e tf2) por robô; plano B com `ultralytics` | Aceito, condicionado ao portão da S2 |
| `ADR-010-orquestrador-agente-llm.md` | O orquestrador é um agente LLM com laço de ferramentas; o código valida, executa e impõe os limites | Aceito |
