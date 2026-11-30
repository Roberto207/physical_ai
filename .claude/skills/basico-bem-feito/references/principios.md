# Princípios

Cada princípio aqui gera uma checagem concreta na skill. Use o nome do princípio ao
justificar uma recomendação.

## SDLC clássico

**Custo de manutenção.** Estimativas clássicas da engenharia de software põem a maior
parte do custo do ciclo de vida (60% a 80%) depois da primeira entrega: correção,
adaptação e evolução. Toda linha escrita entra nessa conta.
Checagem: o orçamento de linhas do modo `antes`.

**Lei II de Lehman** (leis de evolução de software, Lehman, anos 1970–80). A complexidade
de um sistema em uso cresce, a menos que se trabalhe ativamente para mantê-la ou reduzi-la.
Checagem: sugerir o `enxugar` ao fim de cada task ou marco.

**Lei de Gall** (John Gall, *Systemantics*, 1975). Um sistema complexo que funciona
evoluiu de um sistema simples que funcionava. Um sistema complexo projetado do zero não
funciona, e não se conserta depois.
Checagem: a primeira versão é o caminho principal de ponta a ponta; o resto entra com
evidência.

**Complexidade essencial × acidental** (Fred Brooks, *No Silver Bullet*, 1986). Essencial
é a que o problema exige (o `bond_timeout=120`, porque o AMCL caía com 4 s). Acidental é a
que a solução introduziu (um `lab.sh` de 415 linhas para subir contêineres).
Checagem: a primeira classificação do `enxugar`. Só a acidental é candidata a sair.

**YAGNI** ("You Aren't Gonna Need It", Extreme Programming). Não construa o que o escopo
atual não usa. Construir antes custa o código, os testes dele e a manutenção, e a
necessidade futura costuma chegar diferente do que se imaginou.
Checagem: a lista "fica para depois", com a condição de entrada de cada item.

**KISS.** Entre duas soluções que atendem ao escopo, escolha a de menos partes móveis.
Checagem: script em vez de pacote, `docker run` em vez de compose, quando bastam.

**DRY e a regra de três** (*The Pragmatic Programmer*; regra de três via Fowler,
*Refactoring*). Cada conhecimento tem uma fonte única: constante, rotina, ponto do mapa.
Mas a abstração só vem na terceira repetição real. Nas palavras de Sandi Metz (2016),
"duplicação é muito mais barata que a abstração errada".
Checagem: a fonte única no layout; nenhuma abstração com um só uso.

**Cerca de Chesterton.** Não remova algo antes de saber por que ele foi posto ali.
Checagem: a lista "não perder" e o `git log -S` antes de apagar algo de motivo não óbvio.

**Shift-left.** Quanto mais cedo no ciclo um problema é encontrado, mais barato é
corrigi-lo. Ler a referência é design feito antes do código.
Checagem: o modo `antes` inteiro.

**Tamanho de revisão** (estudo da SmartBear com a Cisco, 2006). A eficácia da revisão de
código cai quando se revisa mais de 200 a 400 linhas de uma vez.
Checagem: passos de até ~400 linhas de diff.

**Definition of Done.** Um critério explícito de quando algo está pronto, combinado antes.
Checagem: o critério de pronto no passo 1 e as listas "Verificado / Não verificado" no
fechamento.

## Era da IA

**Gerar ficou barato; verificar e manter, não.** A GitClear analisou 211 milhões de linhas
alteradas entre 2020 e 2024. Os blocos duplicados de 5 ou mais linhas cresceram 8× em
2024, as linhas movidas (o indicador de refatoração deles) caíram 39,9%, e foi o primeiro
ano em que linhas copiadas superaram linhas movidas. Ressalva: a GitClear vende análise de
código. O DORA 2024 associou cada aumento de 25% na adoção de IA a −1,5% de vazão e −7,2%
de estabilidade de entrega, como correlação de survey, não causalidade. As duas fontes
descrevem o mesmo mecanismo: código é adicionado com facilidade e raramente consolidado.
Checagem: o orçamento é de revisão e manutenção, não de escrita.

**Grounding contra API e pacote inventados** (Spracklen et al., *We Have a Package for
You!*, USENIX Security 2025). LLMs geradores de código citam pacotes que não existem. Dar
ao modelo a documentação real (retrieval) reduz bastante o problema.
Checagem: conferir cada função e argumento na versão instalada antes de usar.

**Contexto do agente é um artefato.** `CLAUDE.md`, specs, docs e memórias são lidos pelo
agente a cada sessão. Contexto longo, duplicado ou desatualizado piora o que ele faz, e
ainda induz a seguir decisões que já foram substituídas.
Checagem: docs e specs entram no `enxugar`; spec cumprida sai para a tag ou o arquivo
morto.

**Posse do código** (o padrão 500/50/0: o agente gera 500 linhas, a pessoa entende 50 e
mantém 0). Se Roberto não consegue explicar um trecho, ele está grande demais
ou não deveria existir.
Checagem: passos pequenos e o fechamento explicando o que cada arquivo faz.
