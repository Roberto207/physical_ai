# AGENTES.md — regras para agentes de IA neste projeto

Este arquivo reúne as regras que o Roberto já definiu para o Claude Code na máquina dele e que agentes de IA em outra máquina também precisam seguir. Leia inteiro antes de agir. Se uma regra aqui conflitar com um pedido, pare e pergunte ao Roberto.

Origem: memória do Claude Code do Roberto, copiada em 2026-11-16 e revisada em 2026-11-18, 2026-11-26 e 2026-11-30 (recomeço do repositório para a task 2; depois, plano e specs). Se a memória mudar, este arquivo pode ficar desatualizado.

## 1. Guardrails do TurtleBot 4 físico (obrigatórios)

Desde 2026-11-12 os testes são feitos nos robôs reais (TurtleBot 4). Erro em hardware real não se desfaz com reset: o robô pode se danificar, causar acidente ou ficar desconfigurado.

Regras:

- Siga sempre a documentação oficial do TurtleBot 4 (Clearpath) e de qualquer ferramenta usada: ROS 2, Nav2, Create 3 etc.
- Peça permissão explícita ao Roberto antes de qualquer ação crítica, fora das especificações ou que não esteja na documentação oficial.
- Sem permissão, não faça nada disto: enviar comandos que movam o robô; alterar firmware, configuração ou rede do robô; rodar no robô qualquer coisa não documentada.

Como aplicar:

- Antes de qualquer comando que toque o robô físico, cite a página da documentação oficial que o embasa.
- Se não houver documentação, ou se a ação for crítica, pare e peça autorização. São críticos: movimento, velocidades altas, docking e undocking, atualização de firmware, mudança de rede ou DDS, apagar dados.
- Valide sem mover antes de mover (ver seção 3).

## 2. Projeto e prazo

- Roberto é bolsista no projeto AKCIT de Physical AI (INF-UFG, cerca de 10 meses).
- Em andamento desde 2026-11-30: task 2, busca colaborativa com três TurtleBots 4. Enunciado transcrito em `docs/contexto/enunciado-task2.md` (leia o texto, não a imagem); plano em `docs/plano-task2.md`; specs em `docs/specs/`.
- Task 1 (patrulha e LLM no TurtleBot 4): encerrada no repositório, estado na tag `task1-concluida`. O prazo informado para ela era por volta de 20/dez/2026, sem data confirmada. O prazo da task 2 não foi informado.
- Carga: cerca de 8 horas por semana.
- Priorize o que o enunciado da task 2 pede e deixe o resto para depois.
- Desde 2026-11-30: semana 1 em simulação, semana 2 nos robôs reais (`docs/plano-task2.md`). Se a prova exige o robô real continua em aberto.

## 3. Distro, simulação e validação

- Tudo é **ROS 2 Humble**, o mesmo do robô.
- Simulação na task 2: Ignition Fortress no PC do laboratório, mundo `warehouse` oficial (`docs/decisoes/ADR-006-simulacao-pc-do-lab-warehouse.md`). Nunca no notebook.
- Valida-se primeiro sem mover o robô: parte pura em testes sem ROS, depois leitura de tópicos e verificação de localização e Nav2 sem enviar meta.
- Papel de cada máquina: `docs/contexto/maquinas.md`.

## 4. Limite de memória

O limite abaixo vale **só para o notebook do Roberto** (7,4 GiB de RAM e GPU Intel integrada), que só roda Python puro, sem ROS. Ele já travou durante um `docker build` sem limite. O PC do laboratório tem outros recursos.

- No notebook, nunca rode `docker build` nem processos pesados sem limite de memória.
- Use `docker run --memory=X --memory-swap=X`. Para instalar pacotes, use `docker commit` em vez de `docker build`.
- Acompanhe a RAM livre e pare o container se ela cair demais.
- Avise antes de abrir janelas gráficas e testes longos.
- Em outra máquina, confira primeiro quanta RAM há e ajuste o teto. Na dúvida, use o limite acima.

## 5. Como explicar e planejar para o Roberto

Ele é iniciante em robótica. Um plano com termos soltos e sem links já foi criticado. Ele também rejeita analogias e exemplos do dia a dia: não use nenhum.

- Explique a coisa real, tecnicamente: o que é, como funciona por dentro, por que existe e o que acontece de fato (mecanismo, componentes, números, comportamento). Exemplos só do próprio domínio: um comando real, uma saída real, um caso de código ou de robótica.
- Abra com a resposta direta, responda cada dúvida dele em seção própria, na ordem em que perguntou, e termine com o efeito prático.
- Para cada etapa de um plano, diga o que é e por quê, dê o link exato e a ordem de leitura, comandos testados para praticar e o critério de "pronto".
- Diga o que foi e o que não foi verificado em cada fonte.
- Defina todo termo técnico na primeira vez que usar.

## 6. Regras de entrega (desde 2026-11-16)

Pedido do Roberto, que vale para toda tarefa, nesta máquina e no PC do laboratório:

- **Documento por tarefa.** Ao fim de cada tarefa, crie `docs/tarefas/AAAA-MM-DD-<nome>.md` com a data e a explicação detalhada do pipeline: o que foi feito, em qual arquivo, para que serve, como foi verificado e o que não foi. Abra com a resposta direta, e termine com o efeito prático. Sem analogias.
- **Registro.** Uma linha por tarefa (data, tarefa, documento) numa tabela no `README.md` da pasta `docs/tarefas/`, criado junto com o primeiro documento. O que mudou fica no documento da tarefa; a tabela só aponta.
- **Código comentado na medida certa.** Comente o porquê das escolhas e o que não é óbvio. Não comente o que o código já diz.
- **Documentação oficial.** Siga a documentação oficial (TurtleBot 4, ROS 2, Nav2, Create 3, slam_toolbox) e cite a página no código ou no documento quando um comando vier dela.
- **Caminhos citados.** Todo caminho entre crases em documento vivo precisa existir. Ao mover ou apagar um arquivo, procure quem o cita com `git grep`.

## 7. Onde achar o resto

Comece pelo `README.md`. Caminhos relativos à raiz do repositório.

| O que | Arquivo |
|---|---|
| Enunciado da task 2 (transcrição) | `docs/contexto/enunciado-task2.md` (imagem: `task_multi_agentes.jpeg`) |
| Plano, referências e specs da task 2 | `docs/plano-task2.md`, `docs/referencias.md`, `docs/specs/` |
| Escopo, briefing e missões | `docs/contexto/projeto.md` |
| Máquinas, rede, acesso ao robô e itens em aberto | `docs/contexto/maquinas.md` |
| Skills do Claude Code | `.claude/README.md` |
| Mapa do laboratório e pontos medidos | `mapas/` |
| Decisões, guias e documentos por tarefa | `docs/decisoes/`, `docs/guias/`, `docs/tarefas/` |
| Tudo da task 1 (código, guias, ADRs) | a tag `task1-concluida` e a branch `refactor/reformulacao-task1` |
