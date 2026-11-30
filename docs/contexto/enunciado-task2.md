# Enunciado da task 2 (transcrição literal da imagem)

Fonte: `task_multi_agentes.jpeg`, na raiz do repositório (AKCIT, Centro de Competência EMBRAPII em Tecnologias Imersivas). Transcrita em 2026-11-30 para que pessoas e agentes leiam o texto sem abrir a imagem. O texto abaixo segue a imagem palavra por palavra. Em caso de divergência, vale a imagem.

## Desafio: busca colaborativa com três TurtleBots 4

Até 4 objetos por rodada, pedidos em linguagem natural e em posições desconhecidas · a LLM decide busca, confirmação e retorno

## Etapas (fluxo, da esquerda para a direita)

Saída dos docks → Busca distribuída → Detecção e aviso → Confirmação por outro robô → Retorno aos docks

## Requisitos

| # | Requisito | Descrição |
|---|---|---|
| 1 | Mapeamento e localização | Mapa único; três robôs no mesmo referencial |
| 2 | Percepção visual | Identificar os objetos e estimar suas posições no mapa |
| 3 | Arquitetura multiagente | Coordenador + um agente por robô; mesma LLM central |
| 4 | Reasoning | Distribuir a busca, revisar o plano e decidir quando retornar |
| 5 | Memória e comunicação | Áreas visitadas e estados: não encontrado · localizado · concluído |
| 6 | Execução | Metas válidas para o Nav2, da saída ao reacoplamento nos docks |
| 7 | Confirmação cruzada | Outro robô verifica o alvo enquanto a busca continua |
| 8 | Supervisão | Mapa, objetos, tempo restante e decisões numa só visão |

## Entregas

1. Código, configurações e instruções de execução
2. Diagrama dos agentes, ferramentas e comunicação
3. Demonstração completa: docks → busca → confirmação → docks
4. Registro de observações, decisões, objetos concluídos e tempos
5. Relatório: resultados, intervenções, falhas e limitações

## Regras e pontuação (rodadas alternadas)

| Regra | Texto |
|---|---|
| 10 min por rodada | Do comando de início até os três reacoplados |
| Objeto concluído | Detectado por um robô e confirmado por outro, dentro da tolerância |
| Pontuação | Mais objetos concluídos; empate: menor tempo |
| Validação | Retorno dos três aos docks no prazo é obrigatório |

## O que a imagem não diz

Estes pontos não aparecem no enunciado e estão registrados como perguntas em aberto em `docs/contexto/projeto.md`, seção 3:

- o valor da tolerância;
- quais são os objetos;
- onde será a prova;
- qual LLM é aceita;
- se a demonstração precisa ser no robô real.
