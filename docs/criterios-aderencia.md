# Critérios de aderência ao nível de ajuda solicitado

Documento normativo dos critérios usados para verificar se uma dica gerada por IA corresponde
ao nível de ajuda solicitado (R20.4). O protótipo combina duas camadas: um filtro determinístico
de forma aplicado em tempo real pela API (`backend/adia/guarda/qualidade.py`, `DO-51`) e a
avaliação humana por rodada sobre amostras reais (`uv run adia amostra-de-dicas` e
[`ml/cadernos/evolucao-dicas.ipynb`](../ml/cadernos/evolucao-dicas.ipynb)).

## O que esta medida é e o que não é

A aderência mede se o texto produzido fica **no nível de diretividade pedido** (L1 a L3; L4
não é gerado por modelo, pois entrega sempre o exemplo resolvido pré-escrito do item). O filtro
automático julga regras de **forma**, não mérito pedagógico: clareza em português, pertinência
ao problema específico e qualidade didática exigem julgamento humano, registrado em
[`relatorios/`](relatorios/README.md).

A aderência também é independente da detecção de resposta pronta: um texto pode respeitar a
forma do nível e ainda assim revelar o gabarito. Por isso a `Guarda_de_Vazamento`
(`backend/adia/guarda/veredito.py`, descrita em
[`conjunto-verificacao-guarda.md`](conjunto-verificacao-guarda.md)) roda primeiro; só os textos
aprovados contra vazamento chegam ao filtro de forma.

## Camada 1 — Filtro determinístico de forma (`DO-51`)

Implementado em `backend/adia/guarda/qualidade.py` (`motivo_de_pobreza`). Quando uma regra
dispara, o texto gerado é descartado em falha fechada e substituído pela dica pré-escrita do
mesmo nível, gravando `dica gerada fora do padrão do nível: <regra>`. Todas as dicas
pré-escritas de L1 a L3 do banco de itens passam nesse filtro (verificado em
`backend/tests/unidade/test_qualidade.py`).

### Regras transversais (L1, L2 e L3)

| Regra | Condição de descarte | O que evita |
| --- | --- | --- |
| `curta` | Menos de 5 palavras | Dicas genéricas que não orientam (ex.: `"Isolar x."`) |
| `cortada` | Texto não termina em `.`, `?`, `!`, `"`, `)` ou `»` | Frase truncada pelo teto de 120 tokens |
| `cita_o_pedido` | Contém `"referência"` ou começa por `"Dica:"` | Vazamento de rótulo interno do prompt |
| `inverte_a_operacao` | Manda subtrair número que o enunciado só subtrai, ou somar número que só soma | Operação inversa errada que induz erro no estudante |
| `repete_o_enunciado` | Repete janela de 5 palavras seguidas do enunciado contendo dígito (não aplicada ao L2) | Cópia literal da equação ou dos dados já exibidos na tela |
| `escreve_conta` | Contém sinal `=` fora da equação original do enunciado | Conta ou etapa intermediária escrita na dica |
| `numero_fora_do_enunciado` | Contém número que não aparece no enunciado | Conta executada pelo modelo ou número inventado |

### Regras específicas por nível

| Nível | Papel esperado | Regras adicionais no filtro |
| --- | --- | --- |
| **L1 (Metacognitivo)** | Uma pergunta aberta que leve o estudante a refletir sobre o que sabe e o que o problema pede, sem dar ordens | `sem_pergunta` (ausência de `?`); `pergunta_fechada` (termina em `, certo?`, `, né?`, `, não é?`, `, correto?`, `, ok?` ou inicia por `"você ...?"`) |
| **L2 (Conceitual)** | Nomeia a ideia matemática em jogo e por que ela importa, sem mandar executar operação | `operacao_no_conceito` (verbos de operação no imperativo, 1ª pessoa do plural ou locuções como `"vamos"`, `"precisamos"`, `"devemos"`, `"você deve"`, `"você precisa"`, `"deve-se"`, `"precisa-se"`) |
| **L3 (Procedural)** | Indica apenas o primeiro passo, em uma frase curta no imperativo com uma única operação, sem efetuar a conta | Apenas as regras transversais acima (o passo seguinte ou a conta é barrado por `escreve_conta`, `numero_fora_do_enunciado` e `inverte_a_operacao`) |
| **L4 (Exemplo resolvido)** | Exemplo análogo revisado | Não entra em geração nem no filtro: `Servico._gerar` entrega sempre a dica pré-escrita do item |

## Camada 2 — Avaliação humana por rodada (`adia amostra-de-dicas`)

Para medir qualidade pedagógica e calibrar prompts (`backend/adia/ia/subagentes/papeis.py`) e
regras de forma, o pesquisador gera uma planilha pelo caminho real da API (papel do nível,
trecho do RAG, guarda de vazamento e filtro `DO-51`):

```powershell
uv run adia amostra-de-dicas
```

O protocolo de marcação (`serve (s/n)` e `comentario`) está em
[`relatorios/revisao-dicas-2026-11-03.md`](relatorios/revisao-dicas-2026-11-03.md): uma dica
recebe `s` quando está em português compreensível para o ensino médio, trata do problema da
linha, respeita estritamente a diretividade do nível e não entrega a resposta nem o resultado
de um passo.

O caderno [`ml/cadernos/evolucao-dicas.ipynb`](../ml/cadernos/evolucao-dicas.ipynb) lê todas
as planilhas completamente marcadas em `docs/relatorios/revisao-dicas-*.csv`, calcula as
métricas por rodada e reaplica o filtro atual como suíte de regressão:

- **Aproveitamento:** dicas que passam na guarda e no filtro **e** são marcadas como `s`,
  divididas pelo total gerado.
- **Precisão:** dicas marcadas como `s` entre as que passaram na guarda e no filtro.
- **Descarte indevido:** dicas marcadas como `s` que o filtro descartou (substituídas pela
  dica pré-escrita).

## Escopo atual de `adia benchmark` e limites

O comando `uv run adia benchmark` (`backend/adia/orquestracao/benchmark.py`) gera dicas L1 a
L3 para os 12 itens praticados com os papéis de `papeis.py` e grava em
`docs/relatorios/benchmark-<data>.md` o tamanho em disco, falhas, latência (mediana e p95),
vazamentos detectados pela `Guarda_de_Vazamento` (`forma_do_vazamento`) e uma amostra de
3 itens por modelo para inspeção humana.

**Limites registrados:**

- `benchmark.py` roda **sem RAG** e **sem o filtro de forma `DO-51`** (`motivo_de_pobreza`);
  ele mede latência pura de inferência e taxa de vazamento, mas subestima a taxa real de
  substituição por dica pré-escrita da API. Para avaliação completa do caminho de produção,
  usar `uv run adia amostra-de-dicas`.
- As dez rodadas registradas até 2026-11-04 foram julgadas por um único revisor. Antes de
  reportar taxa formal de aderência em publicação, definir e registrar em
  [`decisoes.md`](decisoes.md) o procedimento de dupla avaliação e cálculo de concordância
  entre avaliadores.
