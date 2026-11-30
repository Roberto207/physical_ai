# Modo enxugar: classes, comandos e template

## 1. Medir

Medição por área, só arquivos versionados. Ajuste as extensões ao projeto.

```bash
# linhas por pasta de primeiro nível (código e scripts)
git ls-files | grep -E '\.(py|sh|ts|tsx|js|cpp|hpp)$|Dockerfile|compose.*\.ya?ml$' \
  | xargs wc -l | awk '$2!="total"{n=split($2,p,"/"); a[n>1?p[1]:"."]+=$1} END{for(k in a) print a[k], k}' \
  | sort -rn

# os 20 maiores arquivos
git ls-files | grep -E '\.(py|sh|ts|js)$' | xargs wc -l | sort -rn | sed -n '2,21p'

# docs e specs
git ls-files '*.md' | xargs wc -l | sort -rn | head -20
```

Registre os números de antes: eles vão para a spec e para o relatório.

## 2. Classes

Primeiro decida se o arquivo é **essencial** (o problema exige) ou **acidental** (a
solução introduziu). Os acidentais caem numa das classes abaixo.

| Classe | Sinal | Exemplo (physical_ai, 26/11) | Destino |
|---|---|---|---|
| Duplicado | A mesma rotina ou constante em 2 ou mais lugares | Núcleo de navegação em `patrol_loop.py`, `patrol_loop2.py` e `loop.py` | Fonte única (`robo.py`) |
| Reimplementa o oficial | Cópia ou reescrita de algo que a ferramenta já entrega | Cópia de 276 linhas do `navigation_launch.py` | Incluir o oficial e mudar só o parâmetro |
| Especulativo | Trata casos que o escopo não tem | Máquina de estados `missao.py` (412), coordenadas livres | Sai; vira item de "fica para depois" se houver condição real |
| Infra antes da hora | Ferramenta, simulador ou camada sem uso atual | Simulador L1, loopback, Gazebo maze, Docker em 4 estágios | Sai (ADR registrando a decisão) |
| Legado | Substituído, versão antiga ou spec cumprida | Patrulha v1, specs `patrol-inf` e `migracao-humble` | Sai; fica na tag |
| Teste desproporcional | Testa código especulativo ou o que nunca quebrou | Ensaios com robô falso (620 linhas) | Ficam só os testes do que é crítico ou já quebrou |
| Módulo minúsculo | Arquivo com uma função ou poucas linhas, sem fronteira real | `recursos.py` (10), `entrada.py` (13) | Funde no módulo que o usa |
| Doc desatualizada ou duplicada | Guia que repete outro ou descreve estrutura que não existe | 4 guias substituídos por 2 | Consolida; o resto sai |

## 3. Lista "não perder"

Para cada comportamento que já custou depuração, ou que não é óbvio no código, registre:

| O quê | Por quê (sintoma que resolveu) | Onde está hoje | Para onde vai |
|---|---|---|---|

De onde tirar os itens:

- **Mensagens de commit com fix ou correção:**
  `git log --oneline -i -E --grep 'fix|corrige|correção|bug'`.
- **Docs de tarefa e pendências do projeto.**
- **Comentários do tipo "porque", "senão" ou "workaround" no código.**
- **Motivo de um trecho específico:** `git log -S "<trecho>" --oneline` e depois
  `git show <commit>`.

Um item sem destino na estrutura nova bloqueia a remoção do arquivo que o contém.

## 4. Template da spec leve

Segue o formato da reformulação do physical_ai (`specs/reformulacao-task1/SPEC.md`, na branch
`refactor/reformulacao-task1`).

```markdown
# SPEC: enxugar <área>

**Antes:** tag `<nome>` (commit `<hash>`)

## 1. Objetivo
<o que fica, no estilo de qual referência, e o que precisa continuar funcionando>

## 2. Contexto
| Parte | Antes | Referência |
|---|---|---|

## 3. Estrutura
<árvore nova, com uma linha por arquivo>

## 4. Não perder
| O quê | Antes | Agora |
|---|---|---|

## 5. Inventário
| Antes | Destino |
|---|---|

## 6. Pronto quando
1. <lint e testes passam>
2. `git grep -nE "<caminhos apagados>"` volta vazio (fora dos docs históricos)
3. <comportamentos da seção 4 conferidos, e onde>
```

## 5. Execução

1. Tag anotada do estado atual e envio dela ao remoto, **com o OK de Roberto**. Ela é o
   ponto de volta.
2. Uma branch para a reformulação.
3. Na ordem: primeiro criar a estrutura nova (o comportamento migra), depois remover a
   antiga, depois os docs. Um commit por etapa. Remoção pode ser um diff grande; código
   novo fica em passos de até ~400 linhas.
4. Apague as sobras locais não versionadas (caches, builds) só depois de listá-las a
   Roberto.

## 6. Relatório

Os números de antes e depois por área, a tabela do que foi feito (arquivo, para que
serve, de onde veio), as mudanças de comportamento (mesmo as intencionais), a lista
**Verificado**, a lista **Não verificado** e como voltar (`git switch main` ou a tag).
