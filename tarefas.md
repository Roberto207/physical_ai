Nenhuma das duas frentes tem tarefa com prazo registrado para 30/11 a 06/12. A ordem abaixo é uma sugestão, baseada nas dependências e no que já está parado.

Aferes (trilha CNT-33)

CNT-34 a CNT-38 são os cinco cards da trilha, e você lidera o 34 e o 37. A coluna Origem usa T = tasks/trilha_task33 e R = T/01_CNT34_Li2018/implementacao/resumo_implementacao.md.

#: 1
Tarefa: Marcar o debate do 34 e do 37 e fazer a ata
Situação registrada: Não marcado em 23/11; ata do 34 ainda pendente
Origem: T/00_regras_specs_trilha.md:115-121, R:146
────────────────────────────────────────
#: 2
Tarefa: Medir o tempo na GPU T4 do Kaggle (no 34: 1 época com d=10 e d=1.000, a
  dimensão do subespaço treinado)
Situação registrada: Pendente
Origem: R:143
────────────────────────────────────────
#: 3
Tarefa: Decidir taxa de aprendizado e épocas do 34 e fechar os planos
Situação registrada: Em aberto
Origem: R:144
────────────────────────────────────────
#: 4
Tarefa: Pedir aprovação ao Fabiano, com o recurso de GPU da equipe
Situação registrada: Depende de 1 a 3
Origem: R:147
────────────────────────────────────────
#: 5
Tarefa: Marcar no Linear os itens do passo 6 do 34
Situação registrada: Pendente na última anotação
Origem: R:153
────────────────────────────────────────
#: 6
Tarefa: Alinhar com Gustavo e Matheus: planos do 35 e 38 de Gustavo "a preencher";
  Matheus usa versão antiga dos planos 34 e 37
Situação registrada: Pendente
Origem: relatório do subagente

- Bloqueado: a varredura completa (cerca de 25 execuções no 34) e o relatório final só vêm depois da aprovação.
- Também é sua parte: o README diz que o líder faz o plano, mas todos implementam, "até o fim da sprint", sem data (repo/experiments/README.md). O código das 5 tasks já está versionado.
- Antes de usar o Kaggle: os notebooks incluem uma "avaliação realista", mas a regra só permite conferir o código e medir poucos passos (T/00_regras_specs_trilha.md:40).
- Para conferir: o 34 aparece como "não iniciado", mas há 7 execuções em CPU registradas. Os planos em T também diferem dos de experiments/roberto/, revisados depois.
- Sexta, 04/12: o documento do time prevê status semanal, entrega semanal e KTX.

TJGO (Observatório das Comunidades Quilombolas)

O plano de tarefas é o quadro OGQ no GitHub, com 48 itens concluídos, 44 no backlog e nenhum em andamento. Nenhum item está atribuído a você. O que é seu vem do repositório e das weeklies:

┌─────┬──────────────────────────────────────┬────────────────────────────────────┐
│  #  │                Tarefa                │              Situação              │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│ 1   │ PR #112 (análise de IA)              │ Aberto, sem revisão, CI com 1 job  │
│     │                                      │ falhando                           │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│     │                                      │ Não commitada; o commit 4445eec    │
│ 2   │ Levar a revisão local de             │ está só na sua dev local;          │
│     │ docs/analise-ia.md para o PR         │ analise-ia.pdf e                   │
│     │                                      │ bugs-encontrados.md não rastreados │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│     │ Revisar e fechar as weeklies de      │                                    │
│ 3   │ 02/10, 09/10 e 16/10 (issues #20,    │ Atrasadas e abertas                │
│     │ #29 e #28 da Plataforma de Gestão)   │                                    │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│ 4   │ Confirmar se existem áudios e GPU    │ Ponto em aberto no seu documento   │
│     │ (docs/analise-ia.md:86)              │                                    │
└─────┴──────────────────────────────────────┴────────────────────────────────────┘

Falha do CI: os testes de banco (pgTAP) passam, e o job quebra depois, em "Conferir a carga de dados", com esperadas 74 comunidades (.github/workflows/ci.yml:42). Como o PR é de documentação, a causa provavelmente vem da dev. O subagente suspeita da migração 20261116120000 (São José), o que não confirmei.

Há ainda itens sem responsável (entre eles o #149, de que outras cinco issues dependem) e pendências de João Victor, Sarah e Thaynara, detalhadas no relatório.

Verificado e não verificado

- Verificado por mim: estado do git no OGQ, PR #112 e o log do CI, e os trechos das 
│     │ docs/analise-ia.md para o PR         │ analise-ia.pdf e                   │
│     │                                      │ bugs-encontrados.md não rastreados │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│     │ Revisar e fechar as weeklies de      │                                    │
│ 3   │ 02/10, 09/10 e 16/10 (issues #20,    │ Atrasadas e abertas                │
│     │ #29 e #28 da Plataforma de Gestão)   │                                    │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│ 4   │ Confirmar se existem áudios e GPU    │ Ponto em aberto no seu documento   │
│     │ (docs/analise-ia.md:86)              │                                    │
└─────┴──────────────────────────────────────┴────────────────────────────────────┘

Falha do CI: os testes de banco (pgTAP) passam, e o job quebra depois, em "Conferir a carga de dados", com esperadas 74 comunidades (.github/workflows/ci.yml:42). Como o PR é de documentação, a causa provavelmente vem da dev. O subagente suspeita da migração
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│ 4   │ Confirmar se existem áudios e GPU    │ Ponto em aberto no seu documento   │
│     │ (docs/analise-ia.md:86)              │                                    │
└─────┴──────────────────────────────────────┴────────────────────────────────────┘

Falha do CI: os testes de banco (pgTAP) passam, e o job quebra depois, em "Conferir a carga de dados", com esperadas 74 comunidades (.github/workflows/ci.yml:42). Como o PR é de documentação, a causa provavelmente vem da dev. O subagente suspeita da migração 20261116120000 (São José), o que não confirmei.

Há ainda itens sem responsável (entre eles o #149, de que outras cinco issues  20261116120000 (São José), o que não confirmei.

Há ainda itens sem responsável (entre eles o #149, de que outras cinco issues 
│ 3   │ 02/10, 09/10 e 16/10 (issues #20,    │ Atrasadas e abertas                │
│     │ #29 e #28 da Plataforma de Gestão)   │                                    │
├─────┼──────────────────────────────────────┼────────────────────────────────────┤
│ 4   │ Confirmar se existem áudios e GPU    │ Ponto em aberto no seu documento   │
│     │ (docs/analise-ia.md:86)              │                                    │
└─────┴──────────────────────────────────────┴────────────────────────────────────┘