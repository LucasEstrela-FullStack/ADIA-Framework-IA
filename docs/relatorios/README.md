# Relatórios empíricos — ADIA-CognitiveLoop

Registro das medições de modelos locais e das rodadas de revisão humana das dicas geradas. Os arquivos permanecem diretamente nesta pasta porque `uv run adia benchmark` e `uv run adia amostra-de-dicas` (`backend/adia/cli.py`) gravam aqui, e o caderno [`ml/cadernos/evolucao-dicas.ipynb`](../../ml/cadernos/evolucao-dicas.ipynb) lê todas as planilhas `revisao-dicas-*.csv` deste diretório.

## Benchmarks de modelos (`uv run adia benchmark`)

Cada benchmark gera 36 dicas (níveis L1 a L3 nos 12 itens praticados) em CPU (`num_gpu: 0`, até 120 tokens, `temperature 0.3`). O nível L4 não entra porque é sempre o exemplo pré-escrito. Nota de escopo: `backend/adia/orquestracao/benchmark.py` gera sem RAG e avalia apenas a guarda de vazamento (`forma_do_vazamento`), sem aplicar o filtro de qualidade de `DO-51`.

| Relatório | Modelos comparados | Resultado principal | Decisão registrada |
| --- | --- | --- | --- |
| [`benchmark-2026-10-30.md`](benchmark-2026-10-30.md) | `llama3.2:1b`, `qwen2.5:1.5b`, `gemma3:1b` | `llama3.2:1b`: 12 vazamentos, mediana 10,2 s; `qwen2.5:1.5b`: 2 vazamentos, mediana 3,4 s (p95 6,0 s); `gemma3:1b`: 0 vazamentos, mediana 3,7 s, erros conceituais em L2 | Escolha inicial de `qwen2.5:1.5b` (`D14`) |
| [`benchmark-2026-11-04.md`](benchmark-2026-11-04.md) | `qwen2.5:1.5b`, `qwen2.5:3b` | `qwen2.5:1.5b`: 3 vazamentos, mediana 3,3 s (p95 5,5 s); `qwen2.5:3b`: 0 vazamentos, mediana 9,6 s (p95 15,2 s) | Troca do padrão para `qwen2.5:3b` (teto 30 s), mantendo `qwen2.5:1.5b` como recuo (`D14`) |

## Rodadas de revisão humana de dicas (`uv run adia amostra-de-dicas`)

Cada planilha usa separador `;`, contém dicas geradas pelo caminho completo da API (papel do nível, trecho do RAG, guarda de vazamento e filtro de qualidade `DO-51`) e foi marcada manualmente (`serve (s/n)` e `comentario`) segundo o protocolo descrito em [`revisao-dicas-2026-11-03.md`](revisao-dicas-2026-11-03.md). A série histórica e a reaplicação de regressão do filtro atual ficam em [`ml/cadernos/evolucao-dicas.ipynb`](../../ml/cadernos/evolucao-dicas.ipynb).

| Planilha | Modelo | Geradas | Passaram no filtro | Aproveitamento | Precisão | Descartes indevidos |
| --- | --- | --- | --- | --- | --- | --- |
| [`revisao-dicas-2026-11-03.csv`](revisao-dicas-2026-11-03.csv) | `qwen2.5:1.5b` | 58 | 44 | 53% | 70% | 3 |
| [`revisao-dicas-2026-11-04.csv`](revisao-dicas-2026-11-04.csv) | `qwen2.5:1.5b` | 61 | 43 | 49% | 70% | 5 |
| [`revisao-dicas-2026-11-04b.csv`](revisao-dicas-2026-11-04b.csv) | `qwen2.5:1.5b` | 61 | 46 | 46% | 61% | 0 |
| [`revisao-dicas-2026-11-04c.csv`](revisao-dicas-2026-11-04c.csv) | `qwen2.5:1.5b` | 61 | 43 | 48% | 67% | 0 |
| [`revisao-dicas-2026-11-04d-3b.csv`](revisao-dicas-2026-11-04d-3b.csv) | `qwen2.5:3b` | 62 | 54 | 74% | 85% | 1 |
| [`revisao-dicas-2026-11-04e-3b.csv`](revisao-dicas-2026-11-04e-3b.csv) | `qwen2.5:3b` | 65 | 54 | 62% | 74% | 2 |
| [`revisao-dicas-2026-11-04f-3b.csv`](revisao-dicas-2026-11-04f-3b.csv) | `qwen2.5:3b` | 61 | 55 | 70% | 78% | 3 |
| [`revisao-dicas-2026-11-04g-3b.csv`](revisao-dicas-2026-11-04g-3b.csv) | `qwen2.5:3b` | 59 | 44 | 47% | 64% | 3 |
| [`revisao-dicas-2026-11-04h-3b.csv`](revisao-dicas-2026-11-04h-3b.csv) | `qwen2.5:3b` | 113 | 97 | 63% | 73% | 3 |
| [`revisao-dicas-2026-11-04i-3b.csv`](revisao-dicas-2026-11-04i-3b.csv) | `qwen2.5:3b` | 101 | 84 | 67% | 81% | 5 |

Definições usadas no caderno (`evolucao-dicas.ipynb`):

- **Aproveitamento:** dicas que passam na guarda e no filtro **e** recebem `s` na revisão humana, sobre o total gerado.
- **Precisão:** entre as dicas que passam na guarda e no filtro, proporção que recebe `s`.
- **Descartes indevidos:** dicas marcadas com `s` que foram barradas pelo filtro e substituídas pela dica pré-escrita.
