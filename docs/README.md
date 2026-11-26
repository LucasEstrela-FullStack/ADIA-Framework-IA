# Documentação — ADIA-Framework (CognitiveLoop)

Índice dos documentos normativos, operacionais, de decisão e dos artefatos empíricos do protótipo. Para a visão geral do projeto, instalação e execução, ver o [`README.md`](../README.md) na raiz.

## Operação e protocolo

| Documento | Conteúdo |
| --- | --- |
| [`piloto.md`](piloto.md) | Roteiro operacional para preparar a máquina da escola, conduzir a coleta offline, corrigir o projeto STEAM, aplicar a retenção e encerrar o estudo |
| [`protocolo.md`](protocolo.md) | Protocolo experimental, pré-condição ética da Fase 7 (`R25.9`), prazo de retenção de dados de 180 dias (`R25.7`, `DO-14`), janelas temporais (`DO-08`), condições, estrutura de sessão, regra de regulação e métricas |
| [`ambiente.md`](ambiente.md) | Comando `adia doutor`, versões exigidas das ferramentas, códigos de saída da CLI e scripts de apoio em `scripts/` |

## Decisões e auditoria

| Documento | Conteúdo |
| --- | --- |
| [`decisoes.md`](decisoes.md) | Registro rastreável das decisões de design (`D6` a `D14`), decisões operacionais (`DO-01` a `DO-51`), triagem de rede (`DO-17`, verificada pelo portão) e pendências em aberto |

## Contratos, gramáticas e validação

| Documento | Conteúdo |
| --- | --- |
| [`gramatica-itens.md`](gramatica-itens.md) | Gramática normativa e forma canônica dos arquivos `data/itens/*.adia.toml` (`D12`, `DO-23`, `DO-24`) |
| [`gramatica-steam.md`](gramatica-steam.md) | Gramática normativa dos cenários STEAM e rubricas versionadas em `data/steam/*.adia.toml` (`DO-46`), mais a derivação aritmética de `steam-eq-001` |
| [`colunas-csv.md`](colunas-csv.md) | Cabeçalhos, tipos, chave de junção, colunas de proveniência e motivos de indisponibilidade das exportações `eventos_*.csv` e `metricas_*.csv` (`DO-42`) |
| [`conjunto-verificacao-guarda.md`](conjunto-verificacao-guarda.md) | Composição mínima, inventário dos 39 casos declarados e portões da `Guarda_de_Vazamento` (`DO-03`, `DO-40`) |
| [`criterios-aderencia.md`](criterios-aderencia.md) | Critérios de aderência ao nível de ajuda: filtro determinístico de forma (`DO-51`), protocolo de revisão humana e escopo atual de `adia benchmark` |
| [`atalhos-cognitivos.md`](atalhos-cognitivos.md) | Definição provisória dos três padrões mensuráveis de atalho cognitivo e da agregação do mapa de calor no painel do pesquisador (`DO-48`) |

## Diagramas (`diagramas/`)

Os diagramas em [`diagramas/`](diagramas/) foram criados em Excalidraw na Fase 0 e mantidos no repositório sem edição de JSON. Dois deles representam a arquitetura e o escopo iniciais da especificação e foram superados por decisões posteriores:

| Arquivo | Situação frente ao código atual |
| --- | --- |
| [`diagramas/regra-regulacao.excalidraw`](diagramas/regra-regulacao.excalidraw) | Alinhado à implementação (`regra.py`, `DO-45`) |
| [`diagramas/ciclo-cognitiveloop.excalidraw`](diagramas/ciclo-cognitiveloop.excalidraw) | Alinhado na estrutura geral; divergência menor: não explicita que o desafio do ciclo 3 é o pós-teste nem a janela de 168–216 h da retenção (`DO-08`, `DO-43`) |
| [`diagramas/condicoes-experimentais.excalidraw`](diagramas/condicoes-experimentais.excalidraw) | Alinhado nas condições A, B e C; divergência menor: exibe teto de suporte no projeto STEAM, que nesta fatia roda sem IA (`DO-46`) |
| [`diagramas/arquitetura-local.excalidraw`](diagramas/arquitetura-local.excalidraw) | **Histórico (Fase 0):** ainda retrata `shadcn/ui`, painel do estudante, classificador roteador, `llama3.2:1b` e painel do professor com edição de limiares — superado por `D14`, `DO-41`, `DO-44`, `DO-46`, `DO-47` e `DO-51` |
| [`diagramas/mapa-requisitos.excalidraw`](diagramas/mapa-requisitos.excalidraw) | **Histórico (especificação original, Fases 0–6):** preserva o mapa de requisitos antes dos ajustes de `D14`, `DO-41`, `DO-44` e `DO-47` (p.ex., `R18` painel do estudante, `R20` 1–1,5B, `R21` roteador, `R24` 15 s) |

## Relatórios empíricos (`relatorios/`)

Ver [`relatorios/README.md`](relatorios/README.md) para o catálogo dos dois benchmarks de modelos locais (`benchmark-2026-10-30.md` e `benchmark-2026-11-04.md`), do guia de revisão humana (`revisao-dicas-2026-11-03.md`) e das dez rodadas de avaliação manual de dicas (`revisao-dicas-*.csv`) analisadas em [`ml/cadernos/evolucao-dicas.ipynb`](../ml/cadernos/evolucao-dicas.ipynb).
