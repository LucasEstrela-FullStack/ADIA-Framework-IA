# Protocolo experimental — ADIA-CognitiveLoop

Protocolo do estudo, janelas temporais e regime de retenção de dados.

> **Estado deste documento.** Todas as seções abaixo descrevem o protocolo implementado nas
> Fases 0 a 6 do protótipo, em consonância com [`decisoes.md`](decisoes.md) (`D8` a `D10`,
> `DO-05` a `DO-08`, `DO-14`, `DO-37` a `DO-46`). As seções
> [Fase 7](#fase-7--piloto-com-estudantes-reais-depende-de-aprovação-externa) e
> [Retenção e exclusão](#retenção-e-exclusão-de-dados-de-estudante) cumprem R25.9 e R25.7.
> O único parâmetro temporal ainda pendente de implementação é a janela de inatividade.

---

## Fase 7 — piloto com estudantes reais depende de aprovação externa

**Cumpre R25.9.**

A **Fase 7 do roteiro — o piloto com estudantes reais — está fora do escopo desta spec e
não pode começar com base em nenhuma autorização concedida dentro deste software.** Ela
depende de duas condições obtidas **fora** do protótipo:

1. **Consentimento informado** de cada participante e, para participante menor de idade,
   consentimento do responsável legal somado ao assentimento do próprio participante.
2. **Aprovação ética institucional**, emitida pelo comitê competente da instituição
   responsável pelo estudo, cobrindo o instrumento, o protocolo, o tratamento de dados e o
   prazo de retenção.

Três consequências que o leitor precisa levar daqui:

- **Nenhum controle deste software substitui essas condições.** O protótipo não tem tela de
  consentimento, não grava termo assinado e não verifica aprovação de comitê. A ausência
  dessas funções é deliberada: um registro de consentimento dentro da aplicação criaria a
  aparência de conformidade sem o processo que a produz, e seria a pior das duas falhas
  possíveis.
- **O que esta spec entrega é o instrumento, não a autorização para usá-lo com pessoas.**
  As Fases 0 a 6 tornam o protótipo capaz de coletar dados válidos. A decisão de coletar
  com estudantes reais é externa, anterior e de outra natureza.
- **Dados sintéticos não dependem de nada disso.** As trajetórias do `Simulador_de_Alunos`
  são geradas e marcadas como sintéticas, e as exportações permitem separá-las de sessões
  humanas. Validação técnica, análise de poder e treino exploratório do `Modelo_DKT` rodam
  inteiramente sobre esses dados, sem participante humano.

O piloto será tratado em **spec separada**, cuja primeira pré-condição é a existência
documentada das duas aprovações acima.

---

## Retenção e exclusão de dados de estudante

**Cumpre R25.7.** O valor e a justificativa do prazo estão registrados em
[`decisoes.md`](decisoes.md) como **DO-14**.

**Prazo de retenção: 180 dias contados da conclusão do teste de retenção da sessão.**

| Aspecto | Regra |
| --- | --- |
| Marco inicial da contagem | Conclusão do teste de retenção da sessão do participante, não a criação do participante |
| Prazo padrão | 180 dias |
| Onde o prazo é gravado | Campo `retencao_ate` do registro de participante (`NULL` na criação, gravado provisoriamente no fim dos ciclos/projeto STEAM e atualizado para 180 dias após a conclusão da retenção; `DO-38`, `DO-43`) |
| Ação ao expirar | Exclusão dos dados de estudante daquele participante, por comando dedicado da interface de linha de comando |
| Registro da exclusão | A execução da exclusão é ela própria registrada, com data e escopo do que foi excluído |
| Prevalência | Prazo menor imposto pela aprovação ética institucional **prevalece** sobre os 180 dias |

Pontos de regime que acompanham o prazo:

- **Processamento exclusivamente local.** Todos os dados de estudante são processados e
  armazenados na máquina local. Nenhum serviço externo ou em nuvem participa de nenhum
  caminho de código (R25.1).
- **Pseudonimização em todo registro operacional.** O log de eventos armazena apenas
  pseudônimos gerados pelo sistema, sem nome, documento, endereço de e-mail ou qualquer
  outro identificador direto (R25.2, R25.3).
- **Mapa de identidade fora do banco e fora das exportações.** A associação entre
  pseudônimo e identidade, quando necessária, vive em arquivo separado do banco
  operacional, em `data/identidade/`, fora do escopo de qualquer exportação (R25.4, R25.5).
  Esse diretório é mantido fora do controle de versão (ver DO-13 em
  [`decisoes.md`](decisoes.md)).
- **Minimização.** São coletados apenas os dados necessários ao cálculo das métricas
  declaradas e ao registro de proveniência (R25.6).
- **Limite de interpretação declarado na interface.** Onde métrica de confiança ou de
  desempenho é apresentada, a interface declara que as métricas descrevem desempenho em
  tarefas do estudo e **não** constituem diagnóstico psicológico, avaliação clínica nem
  medida de inteligência (R25.8). Como a tela do estudante oculta acerto e métricas
  (`DO-41`), esse aviso aparece no painel do pesquisador (`adia painel`, `DO-44`) e junto ao
  mapa de calor de atalhos cognitivos (`DO-48`).

---

## Janelas temporais do protocolo

A janela do teste de retenção é decisão registrada e já vale como especificação:

| Janela | Regra | Origem |
| --- | --- | --- |
| Teste de retenção | Abaixo de 168 h após a entrega do projeto STEAM (ou do pós-teste, quando não há cenário da habilidade) não libera; de 168 a 216 h libera dentro do protocolo; acima de 216 h libera, aceita as respostas e registra o desvio em horas (`retencao_desvio_horas` / `horas_alem_da_janela`) como fora de protocolo | R12.4 a R12.6; DO-08, DO-43, DO-46 |
| Inatividade que interrompe a sessão | A definir | DO pendente |

---

## Condições experimentais

O estudo compara até três condições experimentais, sorteadas pelo servidor na criação da
sessão com balanceamento por coorte (diferença máxima de 1 entre as contagens) e semente
registrada em `sessao` (`DO-07`, `DO-37`). O estudante não escolhe nem vê a própria condição
(`DO-41`).

| Condição | Teto de ajuda por ciclo | Efeito da regra de regulação | Função no estudo |
| --- | --- | --- | --- |
| **A — Suporte constante** | Fixo em `L4` em todos os ciclos (com guarda ativa; sem botão de revelar resposta) | Registro sombra (`decisao_aplicada = 0`); sem onloading nem exigência de justificativa | Controle com acesso constante aos quatro níveis de dica |
| **B — ADIA** | Inicia em `L4` e é ajustado pela regra ao fim de cada ciclo | Aplicada (`decisao_aplicada = 1`), incluindo onloading e justificativa por excesso de confiança | Condição adaptativa proposta |
| **C — Fading fixo** | Desce um nível por ciclo (`L4 → L3 → L2`), independentemente do desempenho | Registro sombra (`decisao_aplicada = 0`); sem onloading nem exigência de justificativa | Separa o efeito de adaptar do efeito de reduzir (inclusão no piloto em aberto, ver [`piloto.md`](piloto.md)) |

As três condições gravam os mesmos eventos e calculam as mesmas métricas. O diagrama de
referência é [`diagramas/condicoes-experimentais.excalidraw`](diagramas/condicoes-experimentais.excalidraw)
(nota: nesta fatia o projeto STEAM roda sem IA, conforme `DO-46`).

---

## Estrutura de uma sessão

Cada participante (`P-NNNN`, pré-cadastrado pelo pesquisador) percorre uma única sessão
determinística gerida por `Gestor_de_Sessão` (`backend/adia/nucleo/sessao/gestor.py`).
Se o navegador recarregar ou fechar, entrar com o mesmo código retoma o ponto exato por
replay dos eventos gravados (`DO-38`).

1. **`linha_de_base` (ciclo 0, sem IA):** 4 itens inéditos; registra acerto, tempo e
   confiança de 0 a 10 (sem valor pré-selecionado, `DO-41`).
2. **Três ciclos (ciclos 1 a 3):**
   - **`pratica_assistida` (com IA):** 4 itens praticados por ciclo, com botões de dica de
     `L1` até o teto vigente. L1 a L3 passam por sub-agentes locais (L2 e L3 recebem trecho
     do RAG filtrado pela guarda, `DO-47`), seguidos de guarda de vazamento (`DO-40`) e filtro
     de forma (`DO-51`); L4 entrega sempre o exemplo pré-escrito. Qualquer falha ou descarte
     cai na dica pré-escrita do mesmo nível.
   - **`desafio_independente` (sem IA):** 4 equivalentes isomorfos aos praticados no ciclo +
     1 item de transferência da mesma habilidade (`DO-32`, `DO-33`). Ao fim de cada desafio,
     a regra de regulação roda de forma síncrona e grava a decisão do ciclo. O desafio do
     ciclo 3 atua como pós-teste.
3. **`projeto_steam` (sem IA nesta fatia, `DO-46`):** abre após o pós-teste para o cenário
   de `data/steam/` com a mesma `habilidade_alvo` dos itens praticados (`steam-eq-001`,
   *"A cisterna da horta da escola"*). As partes numéricas têm correção automática e a
   justificativa segue para avaliação cega por rubrica do professor em `/#professor`. O
   envio do projeto encerra a etapa inicial e dispara a contagem da janela de retenção.
4. **`teste_retencao` (sem IA, `DO-08`, `DO-43`):** reabre a mesma sessão após 168 h com
   4 itens inéditos. Antes de 168 h a tela informa a data de abertura; entre 168 e 216 h abre
   dentro do protocolo; acima de 216 h abre e registra `retencao_desvio_horas` (igualar os
   4 itens de retenção aos 5 do pós-teste é decisão de pesquisa em aberto, `DO-43`).

| Etapa | Dicas | Confiança (0–10) | Explicação / Justificativa |
| --- | --- | --- | --- |
| `linha_de_base` | Recusadas | Obrigatória | Não exigidas |
| `pratica_assistida` | Permitidas até o teto | Obrigatória | Explicação antes da 1ª dica se onloading ativo (só B); justificativa se `viés > 0,25` (só B) |
| `desafio_independente` | Recusadas | Obrigatória | Justificativa se `viés > 0,25` (só B) |
| `projeto_steam` | Recusadas (`DO-46`) | Não se aplica | Justificativa obrigatória do cenário (rubrica) |
| `teste_retencao` | Recusadas | Obrigatória | Não exigidas |

---

## Regra de regulação do teto de suporte

Ao fechar cada ciclo (`backend/adia/nucleo/regulacao/regra.py`), o sistema calcula, em
`Decimal` com quantização a quatro casas (`ROUND_HALF_UP`) antes das comparações (`DO-45`):

- `gap = acerto_assistido − acerto_independente`
- `viés = confiança_média − acerto_independente` (com confiança de 0 a 10 normalizada para 0 a 1, `D9`, `D10`)

Todas as condições começam no teto `L4` no ciclo 1 (`DO-45`). A regra avalia as condições na
ordem abaixo e para na primeira satisfeita:

| Ordem | Condição (limiares padrão `readme-v1`) | Decisão | Efeito no teto (Condição B) |
| --- | --- | --- | --- |
| 1 | `gap > 0,25` | `onloading` | Mantém o teto e exige explicação antes da primeira dica do ciclo seguinte |
| 2 | `independente ≥ 0,8` e `\|viés\| ≤ 0,2` | `fading` | Teto desce um nível (satura em `L1`) |
| 3 | `independente < 0,4` | `escalonar` | Teto sobe um nível (satura em `L4`) |
| 4 | Qualquer outro caso | `manter` | Teto inalterado |

Regras complementares:

- **Excesso de confiança:** independentemente da decisão acima, `viés > 0,25` liga a
  exigência de justificativa da resposta no ciclo seguinte (somente na Condição B).
- **Saturação nas bordas:** `fading` em `L1` mantém `L1` e `escalonar` em `L4` mantém `L4`,
  preservando a decisão gravada com `saturacao = True`.
- **Evidência incompleta:** se alguma métrica de entrada estiver indisponível (denominador
  zero), a regra decide `manter`, preserva o teto e grava `evidencia_incompleta` (`DO-45`).
- **Versionamento de limiares:** o pesquisador edita limiares via `uv run adia limiares`,
  criando uma nova versão (`v2`, `v3`...) que vale apenas para sessões criadas depois
  (`DO-44`).

O diagrama canônico é [`diagramas/regra-regulacao.excalidraw`](diagramas/regra-regulacao.excalidraw).

---

## Métricas do estudo

Todas as métricas são calculadas em `Decimal` exato (`backend/adia/nucleo/metricas/calculo.py`).
Sem base de cálculo (denominador zero), a métrica sai como `Indisponivel(motivo)` — nunca
como `0`. O armazenamento e a exportação CSV preservam no mínimo seis casas decimais sem
arredondamento ([`colunas-csv.md`](colunas-csv.md)); a apresentação em tela no painel do pesquisador usa duas
casas decimais com `ROUND_HALF_UP` (`DO-06`).

| Métrica | Cálculo implementado | Escopo e observações |
| --- | --- | --- |
| `TAI` | Acertos sem IA ÷ itens corrigidos sem IA | Linha de base, desafio independente de cada ciclo (inclui transferência, `D10`) e teste de retenção |
| `TT` | Acertos em itens de transferência ÷ itens de transferência corrigidos | Desafio independente de cada ciclo (1 item por ciclo, `DO-33`) |
| `ICM` (`brier`) | Média de `(confiança/10 − acerto)²` sobre itens corrigidos | 0 indica calibração perfeita; calculado na linha de base, no desafio independente (`DO-42`) e na retenção |
| `DSS` | Níveis distintos de dica usados ÷ `(4 × itens praticados)` | Prática assistida; divisor fixo em `4` independente do teto do ciclo (`D8`, provisório) |
| `IIC` | `min(1, TAI ÷ acerto_assistido)` | Sempre apresentado ao lado da `TAI`; com `IIC ≥ 0,8` e `TAI < 0,4`, dispara o aviso de `DO-05` |
| `Retenção` | `TAI` do teste de retenção ÷ `TAI` do pós-teste (desafio do ciclo 3) | Calculada na conclusão da retenção (`DO-43`) |
| `steam_partes` | Partes numéricas certas ÷ total de partes do cenário | Projeto STEAM (`DO-46`); exportada separada da rubrica |
| `steam_rubrica` | Média de `(pontos ÷ pontos_máximos)` entre avaliações concluídas | Projeto STEAM (`DO-46`); fica indisponível (`aguardando_rubrica`) até a primeira avaliação |

As escolhas marcadas como provisórias (`D8`–`D10`, `DO-41`, `DO-43`, `DO-46`, `DO-48`) estão
listadas para fechamento pela pesquisa em [`decisoes.md`](decisoes.md) e [`piloto.md`](piloto.md).
