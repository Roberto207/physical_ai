---
name: basico-bem-feito
description: >
  Use antes de implementar qualquer coisa não trivial (mais de ~50 linhas, ou que usa uma
  ferramenta/framework externo como ROS 2, Nav2, TurtleBot 4, Docker, Hugging Face) e
  sempre que o código ou o repositório parecer grande demais para o que faz. Por exemplo:
  "implementa a patrulha", "cria o script que faz X", "antes de codar, vê como se faz isso
  direito", "o repo está complexo demais", "enxuga isso", "tem código demais aqui",
  "simplifica a estrutura", "o colega fez com 4 arquivos e a gente tem 39". Tem dois
  modos. `antes`: pesquisa a documentação oficial e uma implementação de referência,
  levanta o que já existe pronto, fixa um orçamento de arquivos e linhas ancorado na
  referência e desenha a versão mínima. `enxugar`: mede, classifica (essencial ×
  acidental), protege o que não pode se perder e remove o resto, em código e em docs.
  SEMPRE para no portão de aprovação antes de escrever ou apagar. Para revisar só um diff,
  use /simplify.
argument-hint: 'antes "<tarefa>" | enxugar <pasta>'
---

# basico-bem-feito: o escopo pedido, com a referência na mão, no menor código que funciona

O problema que esta skill resolve tem evidência concreta. No physical_ai, a reformulação
de 26/11 levou o código de 9.882 para 1.096 linhas com o mesmo comportamento. O inchaço
tinha seis causas:

- uma cópia de 276 linhas de um launch oficial que já fazia o necessário;
- o mesmo núcleo duplicado em três scripts;
- simuladores e infraestrutura construídos antes de serem necessários;
- uma máquina de estados especulativa;
- testes do código especulativo;
- módulos de 10 linhas.

Nenhum commit sozinho parecia exagerado: o inchaço veio do acúmulo.

O mecanismo vale para qualquer projeto. Sem a referência na frente, o agente reconstrói de
memória uma versão genérica e defensiva. Linha não custa nada para quem gera e custa
manutenção para quem fica com ela. Cada sessão adiciona uma camada e nenhuma consolida.
Na era da IA, gerar código ficou quase de graça, mas verificar, entender e manter custa o
mesmo. Por isso o orçamento desta skill é de revisão e manutenção, não de escrita. Os
princípios por trás de cada passo, com a origem, estão em `references/principios.md`. Cite
o nome do princípio quando justificar uma recomendação, para que Roberto tenha o
vocabulário ao defender a decisão.

## Quando não usar

- **Tarefa trivial** (menos de ~50 linhas, sem ferramenta externa): basta a regra do
  `CLAUDE.md` global.
- **Revisar um diff já escrito:** `/simplify`.

## Modo `antes`: tarefa nova

**1. Escopo em três linhas:** o que entra, o que não entra e qual é o critério de pronto.
Sem isso, o código cresce para casos que ninguém pediu.

**2. Referências.** Leia nesta ordem:

1. a documentação oficial da ferramenta, na versão usada no projeto;
2. uma implementação de referência que faça o mesmo: o exemplo oficial da ferramenta, o
   repositório de um colega ou do time, ou um repositório com a mesma finalidade.

Leia o código, não só o README. Clone em pasta própria (`git clone --depth 1`) e não
execute nada de lá: é código de terceiros.

**3. Inventário do que já existe pronto.** Para cada necessidade do escopo, anote a peça
oficial que já a resolve (launch, função da biblioteca, CLI, parâmetro de configuração) e
como usá-la: incluir, configurar ou chamar. Confira que cada função e argumento existe na
versão instalada (`pip show <pacote>`, `python -c "import x; help(x.y)"`, o código-fonte do
pacote instalado). Agentes citam APIs e pacotes inexistentes, e ler a documentação real
antes de usar é o que reduz isso.

**4. Orçamento.** Meça a referência: N arquivos, L linhas. O alvo é até ~2L. Cada extra
acima disso precisa de uma linha de justificativa ("o colega não trata o cancelamento por
SIGTERM; nós precisamos, porque o `docker stop` deixava a meta ativa no Nav2"). Sem
referência medível, estime pelo escopo e diga que é estimativa.

**5. Versão mínima.** Mostre a árvore de arquivos, separando por responsabilidade (não por
tipo de arquivo). A primeira versão é o caminho principal funcionando de ponta a ponta
(lei de Gall). Liste o que fica para depois, cada item com a condição que o traria de
volta ("simulação entra quando houver a task de 3 robôs").

**6. Passos de até ~400 linhas de diff cada.** Acima disso, a revisão perde eficácia.
Divida em passos que Roberto consegue ler.

**7. Portão (PARE).** Apresente os itens de 1 a 6. Em tarefa pequena, isso fica na
conversa em umas 10 a 20 linhas, sem criar documento. Espere a aprovação: "bora" sem
referência ao conteúdo não conta.

**8. Fechamento,** depois de implementar:

- `git diff --stat` comparado com o orçamento;
- **Verificado:** o que foi rodado, com o resultado;
- **Não verificado:** o que ficou sem rodar e por quê.

Dizer o que não foi verificado é tão importante quanto o resto. Foi isso que deixou clara,
no physical_ai, a checklist que faltava rodar no robô.

## Modo `enxugar`: código ou repositório existente

Leia `references/enxugar.md` (classes, comandos e template). Em resumo:

1. **Medir** as linhas por área (código, scripts, infra, testes, docs e specs).
2. **Referência de tamanho:** a mesma do modo `antes`, passo 2. Ela transforma "parece
   grande" em um número ("39 arquivos contra 4").
3. **Classificar cada arquivo.** Primeiro, essencial (o problema exige) ou acidental (a
   nossa solução introduziu). Depois, entre os acidentais: duplicado, reimplementa o
   oficial, especulativo, legado (substituído, spec cumprida), teste desproporcional ou
   módulo minúsculo.
4. **Lista "não perder"** (cerca de Chesterton): todo comportamento que já custou
   depuração, com onde ele está hoje e para onde vai. Antes de apagar algo cujo motivo não
   é óbvio, ache o porquê com `git log -S "<trecho>"` ou `git blame`.
5. **Proposta** em spec leve: estrutura nova, inventário de cada arquivo atual para o seu
   destino, lista "não perder" e critério de pronto. Depois, o portão de aprovação.
6. **Executar** com rede de segurança: uma tag anotada do estado atual e o trabalho numa
   branch, um commit por área. Tag, branch e commit só com o OK de Roberto e respeitando
   as regras do projeto.
7. **Verificar e relatar:** lint e testes; `git grep` sem citações a caminhos apagados;
   comportamento conferido contra a lista "não perder". O relatório traz os números de
   antes e depois e as duas listas, "Verificado" e "Não verificado".

Docs, specs e `CLAUDE.md` entram no `enxugar` com o mesmo critério do código. Eles são lidos
pelo agente a cada sessão, e contexto longo e desatualizado piora o trabalho dele. Spec
cumprida sai do repositório e fica na tag ou no arquivo morto.

**Quando sugerir o `enxugar` sem ser pedido:** no fim de uma task ou marco (o momento de
uma tag), ou quando uma área passar de ~3× a referência. Pela lei II de Lehman, a
complexidade de um sistema em uso cresce a menos que se trabalhe ativamente para
reduzi-la. Só sugira, em uma linha: não comece a enxugar por conta própria.

## Modos de falha

| Sintoma | Correção |
|---|---|
| Código escrito antes de ler a doc oficial | Volte ao passo 2; liste o que a ferramenta já faz |
| Cópia de arquivo oficial para mudar um parâmetro | Inclua o oficial e mude só o parâmetro (como o `SetParameter` no launch do Nav2) |
| Orçamento estourado sem justificativa | Corte ou justifique cada extra em uma linha |
| Diff de um passo acima de ~400 linhas | Divida o passo |
| Comportamento depurado sumiu no `enxugar` | A lista "não perder" foi pulada: refaça a partir da tag |
| Enxugar cortou comentários explicativos | O corte é de código, não de explicação |
| Fechamento sem "Não verificado" | Sempre liste o que não foi rodado |

## Recursos

| Arquivo | Ler quando |
|---|---|
| `references/principios.md` | Para justificar uma recomendação, ou quando Roberto perguntar o porquê de um passo |
| `references/enxugar.md` | Modo `enxugar`, sempre |
