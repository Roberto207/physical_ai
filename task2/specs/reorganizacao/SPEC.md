# SPEC: trazer o projeto do Isac para `physical_ai/task2/`, enxuto, e mover a task 1 para `task1/`

**Status:** aprovada em 03/12/2026 (portão /sdd); implementação pendente, no PC do laboratório · **Data:** 03/12/2026
**Antes:** `physical_ai` em `08526b5` (só a task 1) · Isac em `github.com/isasthe/turtlebot4` commit `7adf55c` (cópia local em `physical_ai/turtlebot4/`)
**Decisão de layout:** [ADR-003](../../../docs/decisoes/ADR-003-task1-task2.md)
**Análise do escopo:** [`task2/docs/analise-escopo-isac.md`](../../docs/analise-escopo-isac.md)
**Revisão de 03/12, depois do [relatório independente](../../docs/relatorio-escopo.md):** corrigidos o alcance de R4 (chamadas em `orquestrador.py`) e de R5 (variáveis lidas pelo `Dockerfile` e pelo patch); acrescentada a reconciliação doc × código em 5.4 e o alerta sobre o baseline `particao` em R2. Nenhuma decisão aprovada mudou.

## 1. Objetivo

Reproduzir a missão do Isac (três TurtleBots 4 na simulação: docas → busca → confirmação por outro robô → docas, com a LLM orquestrando) a partir de `physical_ai/task2/`, com menos código e menos docs e o mesmo comportamento. A task 1 continua funcionando a partir de `physical_ai/task1/`. Princípio: lei II de Lehman (a complexidade cresce se ninguém a reduz) e cerca de Chesterton (nada que custou depuração sai sem destino).

Fora do escopo: mudar decisões da missão (a volta por prazo continua como o Isac deixou, ver §8), visão para objetos reais, laboratório, robôs físicos.

## 2. Contexto (números de antes)

| Parte | Antes (`7adf55c`) | Referência |
|---|---|---|
| `missao/` código | 4.461 linhas (14 `.py`), `ciclo.py` com 1.090 | Vidal: patrulha de 1 robô em ~840 linhas. Análise geral §7: `coordinator.py`, `robot_agent.py`, `perception.py`, `visualization.py` |
| `missao/` testes | 1.679 linhas (9 arquivos) | Ficam os do que é crítico ou já quebrou |
| `scripts/` + `sim/` + `docker/` | 702 + 687 + 225 | Launches oficiais do TurtleBot 4 incluídos, não copiados |
| Docs `.md` | 4.238 linhas; `docs/registros/` sozinho tem 1.411 | — |
| Arquivos versionados | 129 | — |
| `physical_ai` (task 1) | 212 arquivos, tudo na raiz | — |

O próprio Isac listou o enxugamento para depois da entrega (`docs/sistema/arquitetura.md`, "Tamanho do código"). Esta spec segue essa lista e acrescenta as classes da skill `basico-bem-feito`.

Achado: a árvore de trabalho de `turtlebot4/` tem 23 arquivos com imports trocados para `turtlebot4.missao` (não versionados). **A cópia sai do commit, nunca da árvore de trabalho:** `git -C turtlebot4 archive 7adf55c | tar -x -C task2/`.

## 3. Estrutura nova

```text
physical_ai/
├── README.md              índice: o que é cada task, por onde começar
├── AGENTS.md              regras para agentes (Codex), vindas do Isac, caminhos ajustados
├── .codex/agents/testador.toml
├── .claude/               skills (caminhos da task 1 com prefixo task1/)
├── .github/workflows/ci.yml   jobs da task 1 com task1/ + job pytest da task 2
├── .gitignore             + turtlebot4/ (cópia local do Isac, intocada)
├── ruff.toml              vale para as duas tasks
├── task1/                 patrulha + LLM (docs infra workspace specs), só movida
└── task2/                 busca colaborativa com 3 robôs
    ├── README.md          o que é, como rodar (3 comandos), mapa das pastas
    ├── contexto/          enunciado-desafio.png, 01_Analise_geral (.md), 02_Referencias (.md)
    ├── docker/            Dockerfile, simulacao-frota.patch, create3-sensors.patch
    ├── scripts/           build check sim subir rodada falar estado descer llm baixar_visao (.sh)
    ├── sim/               sim.launch.py, esperar_robo.py, retomar_nav2.py, frota.rviz, cyclonedds-sim.xml
    ├── missao/            coordenador, ciclo, ordem, logica, orquestrador, llm, mapa, config,
    │   │                  vigia, percepcao_camera, percepcao_simulada, detectores, falar,
    │   │                  avaliar, gerar_pontos, medir_detector, testar_llm (.py)
    │   │                  preparar.sh, rodada_sim.sh, testar_docas.sh, test_*.py
    │   └── config/        maze*.yaml/png, lab*.yaml/png
    ├── mapas/             mapa_lab_novo.pgm/.yaml (+ origem: igual a task1/workspace/mapas, md5 98bda12a…)
    ├── specs/reorganizacao/SPEC.md   esta spec (sai ao ser cumprida)
    └── docs/
        ├── README.md      sumário
        ├── guias/         1-ambiente-docker, 2-gazebo-e-video, 3-navegacao-um-robo, 4-frota-simulada
        ├── sistema/       arquitetura (.md/.png/.svg), missao-completa, vida-de-uma-rodada, visao,
        │                  registro-e-supervisao, requisitos-do-enunciado, glossario
        ├── laboratorio/   um-robo-no-laboratorio, rede-e-docas-da-frota
        ├── entregas/      entrega-1-relatorio, semana-1-plano-e-diario
        └── analise-escopo-isac.md, relatorio-escopo.md
```

Por que `task2/mapas/` repete o mapa da task 1: o container da task 2 monta só `task2/` em `/work`; um link para `../task1` não existiria lá dentro. O README de `mapas/` registra a origem e o md5.

## 4. Não perder

Comportamentos que custaram depuração (fontes: commits de correção do Isac, `entrega-1-relatorio.md` "Falhas encontradas", comentários do código).

| O quê | Por quê (sintoma) | Antes | Agora |
|---|---|---|---|
| Taxas dos sensores `--lidar-hz`, `--create3-hz`, `--camera-hz` | Simulação a 11–26% do tempo real com Create 3 a 62 Hz | `scripts/subir.sh`, `sim/sim.launch.py`, `docker/create3-sensors.patch` | Mesmos arquivos em `task2/` |
| Patch da frota no pacote oficial | Spawn de vários robôs no Humble | `docker/simulacao-frota.patch` | `task2/docker/` |
| `--cache-ram 512` no llama-server | LLM caía com cache de 6,8 GB | `scripts/llm.sh` | `task2/scripts/llm.sh` |
| Contexto enxuto da LLM com prefixo em cache, `pode_confirmar`, `areas_que_cabem`, esquema restrito pelo estado | LLM lenta (40–60 s) e ações inválidas (4,4 → 1,5 por cenário) | `missao/orquestrador.py` | Igual |
| Regra de reserva após 20 s sem resposta da LLM | Robôs parados esperando o modelo | `ciclo._reserva` | Igual |
| `chegada_falsa`: reenvia a meta | Nav2 dava "chegou" a 4,7 m da doca | `ciclo._chegada_falsa` | Igual |
| Saída em fila com ponto de saída a 1,2 m; `Dock` um por vez; fila no cálculo do prazo (`custo_retorno`) | Robô empurrou o vizinho; acoplou 22 s depois do prazo | `ciclo._desacoplar_em_fila`, `_acoplar_em_fila`, `logica.custo_retorno` | Igual |
| Cancelamento de `Dock` preso; `PAUSA_ACOPLAR_RECUSADO` | Create 3 recusava o `Dock` seguinte | `coordenador.cancelar_todas`, `ciclo.py` | Igual |
| Docas encostadas na parede no `maze.yaml` | Nav2 atravessava a fileira de docas que o lidar não vê | `missao/config/maze.yaml` | Igual |
| Vigia por robô (15 s de silêncio) | Coordenador como ponto único de falha | `missao/vigia.py` | Igual |
| `retomar_nav2.py` e `esperar_robo.py` | "Aborting bringup" derrubava a simulação; subir o próximo robô cedo demais | `sim/` | `task2/sim/` |
| Rede Docker própria para simulação e LLM | Dependência do Wi-Fi do notebook | `scripts/sim.sh`, `scripts/llm.sh` | Igual (nome da rede pode mudar, §5.4) |
| Coordenador sem assinar feedback de navegação (`AcaoLeve`) | Coordenador pesado e tráfego no Wi-Fi | `coordenador.py` | Igual |
| Ordens diretas cumpridas pelo código, LLM só avisada | Ordem do operador desfeita pela LLM | `ciclo._ordem*`, `ordem.py` | Ordens movidas para `ordem.py` (§5.3); comportamento igual |
| Reserva de passagem estreita (um robô por vez) | Necessária para a porta do laboratório; existia só no ensaio do dia 4 | `sim/coordenar.py` | Sai do repositório; fica em `isasthe/turtlebot4@7adf55c:sim/coordenar.py`, citado em `docs/sistema/arquitetura.md` como ponto em aberto |
| Semente dos alvos no log (`--semente`) | Repetir uma rodada | `percepcao_simulada.py`, `rodada.sh` | Igual |

## 5. Inventário e mudanças

### 5.1 Task 1 → `task1/` (só mover)

| Antes | Destino | Ajuste |
|---|---|---|
| `docs/`, `infra/`, `workspace/`, `specs/` | `task1/` | `git mv`. Caminhos relativos internos (`../../workspace` no compose, `parents[4]` em `checar_rastreio.py`, `cd ../..` em `lab.sh`) continuam válidos porque a árvore se move inteira |
| `README.md` | `task1/README.md` | Novo `README.md` na raiz, índice das duas tasks |
| `.github/workflows/ci.yml` | fica na raiz | `working-directory: task1/...`; `checar_caminhos.py` com `task1/`; job novo `pytest task2/missao` (§5.5) |
| `.claude/` | fica na raiz | Caminhos `workspace/`, `infra/`, `docs/`, `specs/` da task 1 ganham `task1/` (9 arquivos, ~40 ocorrências; `git grep` lista) |
| `ruff.toml`, `.gitignore` | ficam na raiz | `.gitignore`: prefixo `task1/` nas regras de `workspace/` e `infra/`; acrescentar `turtlebot4/`, `task2/logs/`, `task2/.cache/` |
| `estudo/` (não versionada) | fica onde está | — |

### 5.2 Task 2: arquivos do Isac

| Antes (`7adf55c`) | Destino | Classe / motivo |
|---|---|---|
| `missao/*.py` (exceto os da 5.3), `missao/*.sh`, `missao/config/*` | `task2/missao/` | Essencial |
| `missao/test_*.py` | `task2/missao/` | Testes do que já quebrou (docas, ordens, LLM, vigia, detectores) |
| `missao/README.md`, `scripts/README.md`, `sim/README.md` | `task2/` mesmos caminhos | Atualizados aos arquivos que ficam |
| `sim/sim.launch.py`, `esperar_robo.py`, `retomar_nav2.py` | `task2/sim/` | Essencial |
| `sim/frota.rviz` + `sim/frota-visao.rviz` | `task2/sim/frota.rviz` (uma só) | Duplicado ("ao mudar uma, mude a outra"). Fica a com câmeras; com `--sem-visao` os painéis de imagem ficam vazios |
| `sim/coordenar.py`, `sim/preparar_coordenacao.sh` | sai (fica no repo do Isac) | Legado: ensaio do dia 4, coberto pela missão |
| `scripts/*.sh` | `task2/scripts/` | Essencial |
| `scripts/patrulha.py`, `config/rotas-maze.json` | sai | Legado: ensaio do guia 4, anterior à missão; a patrulha da task 1 cobre |
| `scripts/capturar_janela.py` | sai | Utilitário de documentação, sem uso no fluxo |
| `config/cyclonedds-sim.xml` | `task2/sim/` | Essencial (Dockerfile e `sim.sh`); pasta `config/` some |
| `docker/*` | `task2/docker/` | Essencial |
| `mapas/*` | `task2/mapas/` | Essencial (ver §3) |
| `contexto/*.md`, `enunciado-desafio.png` | `task2/contexto/` | Escopo |
| `contexto/*.docx` | sai | Duplicado: os `.md` são a conversão; os originais ficam no repo do Isac |
| `README.md` | `task2/README.md` | Reescrito sem `../roberto`, `../vidal` e `physical_ai/isac` |
| `AGENTS.md`, `.codex/agents/testador.toml` | raiz | Ajustar caminhos (`physical_ai/isac` → `physical_ai/task2`, referências `../roberto` → `task1/`) |
| `.gitattributes` (`* text=auto eol=lf`) | raiz | Vale para as duas tasks |
| `.gitignore` do Isac | mesclado no `.gitignore` da raiz | — |
| `docs/guias/1,2,3,5` | `task2/docs/guias/1..4` | Guia 5 vira 4 |
| `docs/guias/4-patrulha-e-llm.md`, `6-coordenacao-ensaio-dia-4.md` | sai | Legado (acompanham `patrulha.py` e `coordenar.py`) |
| `docs/sistema/*`, `docs/laboratorio/*`, `docs/entregas/*` | mesmos caminhos em `task2/docs/` | Links para `registros/` viram permalinks `github.com/isasthe/turtlebot4/blob/7adf55c/...` |
| `docs/registros/**` (inclui `bancada.py`, `analisar_rodada.py`, evidências) | sai | Spec cumprida e registros datados: ficam no commit `7adf55c` do Isac |
| `docs/referencias/*`, `docs/estudo_isac_humano.md`, `docs/guia-de-leitura.md` | sai; `guia-de-leitura` funde no `docs/README.md` | Material pessoal ou de leitura; a ordem de leitura cabe no sumário |
| `docs/sistema/requisitos-do-enunciado.md` | `task2/docs/sistema/` | Corrigir o link quebrado para `docs/contexto/enunciado-task2.md` (aponta para `../../contexto/enunciado-desafio.png`) |

Conferência: as 129 entradas de `git ls-files` em `7adf55c` caem numa linha desta tabela.

### 5.3 Refatoração do código (a parte arriscada)

| Mudança | Hoje | Depois | Risco e como conferir |
|---|---|---|---|
| R1. Ordens do operador e pedido novo saem de `ciclo.py` | `ciclo.py` linhas 166–510: `comando`, `_pedido_novo`, `_recusar_pedido`, `_robos_para_busca`, `_ordem`, `_ordem_doca`, `_ordem_parar`, `estado_texto`, `_destino_da_ordem`, `_aceitar_ordem`, `_largar_para_ordem`, `_retomar`, `responder` (~345 linhas) | Em `ordem.py`, junto da interpretação que já está lá, como funções que recebem o `Ciclo` | Mover sem mudar lógica. `test_ordem.py` (615 linhas) e `test_orquestrador.py` têm de passar sem alteração de asserts |
| R2. Estratégias `proxima` e `particao` saem | `logica.ESTRATEGIAS`, `particionar` (~20 linhas), ramos em `proxima_busca`, `avaliar.py`, YAMLs | `ESTRATEGIAS = ('llm', 'plano', 'gulosa')` | Só comparação; `avaliar.py --estrategias llm plano` igual ao de antes. Atenção (relatório independente): a análise geral §5 chama a divisão fixa (`particao`) de "baseline mensurável"; sair com ela tira essa comparação do relatório final. Confirmar com o trio no P5 |
| R3. `gulosa` sai e `--sem-llm` passa a usar `plano` | `gulosa` é o padrão de `Missao` e de `config.py`, é o que `--sem-llm` usa (`coordenador.py:273`) e roda o laço de `ciclo._passo` (linha ~1016) | `ESTRATEGIAS = ('llm', 'plano')`; padrão `plano` | Os testes que dependem do padrão `gulosa` (`test_ciclo.py`, `test_logica.py`) migram para `plano`. **Só entra se** o `avaliar.py` der `plano` ≥ `gulosa` nos mesmos 8 cenários e uma rodada `--sem-llm` no Gazebo for válida. Senão, R3 fica fora e a `gulosa` permanece como fallback |
| R4. `Missao.cabe` (sempre `True`) | "Mantida para não mexer nos chamadores" | Remover a função e as 11 chamadas: `logica.py` (4), `orquestrador.py` (5: linhas 136, 273, 388, 398, 409), `ciclo.py` (1). Com `cabe` sempre `True`, o `areas_que_cabem` de `orquestrador.py:273` hoje lista todas as áreas | **Esperar a decisão D1 (§8).** Se o trio religar a volta por prazo, `cabe` volta a ter corpo e fica. Se sair, `test_orquestrador.py` confere o contexto da LLM sem `areas_que_cabem` |
| R5. Nomes `isac-*` | Imagem `isac-tb4:humble`, rede e container `isac`, `isac-llm`, `ISAC_*`, `HOME=/home/isac`, `model: 'isac'` | Prefixo `busca` (`busca-tb4:humble`, `busca-llm`, `BUSCA_*`) | **Não é só mecânico:** `ISAC_LIDAR_HZ`, `ISAC_CREATE3_HZ`, `ISAC_CAMERA_HZ` são lidas por `optenv` dentro dos xacro alterados no `Dockerfile` (linhas 37–55); `ISAC_SIM_CAMERA` e `ISAC_SIM_BOND_TIMEOUT` estão no `simulacao-frota.patch` e no `sim.launch.py`; o volume e o alias do modelo em `llm.sh` mudam (o modelo é baixado de novo). Renomear em todos de uma vez, reconstruir a imagem e conferir as taxas (`estado.sh` mostra o fator de tempo real, 85–96% com `--lidar-hz 10 --create3-hz 10`). `git grep -i isac` vazio fora de créditos. Último passo, separado |

Não muda: `logica.py` além de R2–R4, `orquestrador.py` além das chamadas de `cabe` (R4), `coordenador.py` além do `--sem-llm` (R3), `vigia.py`, percepção, detectores, YAMLs de docas e tempos.

### 5.4 Docs

Sumário único em `task2/docs/README.md` (com a ordem de leitura do `guia-de-leitura.md`). Cada guia diz o comando e o resultado esperado; repetições entre `missao-completa.md`, `vida-de-uma-rodada.md` e `arquitetura.md` são cortadas para uma fonte (critério: o "como rodar" fica só em `missao-completa.md`; o "por que decide assim" em `arquitetura.md`). Alvo: docs da task 2 abaixo de ~2.000 linhas (hoje 4.238). Comentários explicativos no código ficam.

Reconciliar doc e código (achado do relatório independente): os docs e o diagrama ainda dizem que o sistema volta por prazo e que o vigia age "se o prazo encostar" (`README.md`, `missao/README.md`, `docs/sistema/arquitetura.md`, `missao-completa.md`, `vida-de-uma-rodada.md`, `arquitetura.svg`), e o SVG dá o detector como "cor (HSV) hoje" quando o `maze.yaml` usa `yoloe_hsv`. Na consolidação, cada afirmação sobre prazo, vigia e detector segue o código; o prompt da LLM (`orquestrador.py`, linha 26, "é obrigatório") fica como está até a decisão D1.

### 5.5 CI

Job novo no `ci.yml`: Python 3.10, `pip install pytest numpy pyyaml opencv-python-headless` (conferir as dependências reais dos testes no passo P2), `python -m pytest -q task2/missao`. Os testes já rodam sem ROS (o `missao/README.md` diz que só a lógica é testada).

## 6. Passos de implementação (no PC do laboratório)

Numa branch `task2-reorganizacao`, com uma tag anotada `antes-task1-task2` em `08526b5` (só com OK do Roberto). Um commit por passo. Cada passo registra comando, commit e resultado. Testes no Gazebo entram junto da implementação quando o passo mexe em comportamento de execução (marcado "Gazebo").

| Passo | O quê | Diff aprox. | Conferência |
|---|---|---|---|
| P1 | Task 1 → `task1/` (5.1), CI, `.claude/`, `.gitignore`, README da raiz | grande, mas só `git mv` + ~60 linhas | CI verde; `infra/docker/lab.sh` e `checar_rastreio.py` rodam de `task1/` |
| P2 | Cópia do Isac por `git archive 7adf55c` para `task2/`, sem mudar nada; `AGENTS.md`, `.codex/`, `.gitattributes` na raiz | cópia | `build.sh`, `check.sh`, `pytest missao` na imagem; **Gazebo:** `subir.sh --lidar-hz 10 --create3-hz 10` + `rodada.sh '<pedido>' --semente 258` válida (linha de base da task 2 no repo novo) |
| P3 | Remoções da 5.2 (legado, registros, docx, rviz único, `config/` → `sim/`) | remoção | `pytest`; `git grep` sem os caminhos apagados; **Gazebo:** `subir.sh` abre o RViz com e sem `--sem-visao` |
| P4 | R1 (ordens para `ordem.py`) | ~400 | `pytest` (sem mudar asserts); **Gazebo:** rodada com `falar.sh 'mande robô 2 para a doca'` e `'quanto tempo falta?'` no meio |
| P5 | R2 (+ R3 se passar no critério) | ~150 | `avaliar.py missao/config/maze.yaml --estrategias llm plano` (antes × depois; referência do Isac: `llm` 3,75 objetos, 8/8 válidas); R3: rodada `--sem-llm` no Gazebo |
| P6 | Docs (5.4) | ~-2.000 | Links verificados (`checar_caminhos.py` estendido a `task2/` ou `grep` dos links) |
| P7 | R5 (nomes) e job do CI (5.5) | ~100 | `build.sh` nova imagem; `pytest`; CI verde |
| P8 | R4, só depois da decisão D1 | ~20 | `pytest`; **Gazebo** se a volta por prazo for religada |

## 7. Pronto quando

1. `pytest task2/missao` passa (na imagem e no CI) e os jobs da task 1 passam a partir de `task1/`.
2. Uma rodada completa no Gazebo a partir de `task2/` é válida (três acoplados no prazo), com a mesma configuração de entrega do Isac (`--semente 258`, LLM orquestrando, vigias), registrada com commit, imagem e log.
3. `avaliar.py` com `llm` e `plano` não piora em relação ao `7adf55c` nos mesmos cenários.
4. `git grep -nE "coordenar\.py|patrulha\.py|rotas-maze|frota-visao|docs/registros|\.\./roberto|\.\./vidal|physical_ai/isac"` vazio, fora dos permalinks.
5. Cada linha da §4 conferida no código novo (nome da função ou constante presente) e, as de docas e ordens, na rodada do item 2.
6. `turtlebot4/` intocado: `git -C turtlebot4 status` igual ao de 03/12 e HEAD `7adf55c`.

## 8. Decisões em aberto (do trio, não desta spec)

- **D1. Volta por prazo.** Desligada pelo Isac em 02/12 (`26b5392`). O enunciado exige os três nas docas no prazo. O Isac sugere uma opção no YAML que religue a volta automática. Decide R4.
- **D2. Tolerância de confirmação** (0,5 m provisório) e **relógio** da rodada (ROS × monotônico): confirmar com o professor.
- **D3. Nome do prefixo** em R5 (`busca` é a proposta).
