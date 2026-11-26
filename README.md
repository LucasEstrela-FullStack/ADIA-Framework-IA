# ADIA-Framework (CognitiveLoop)

Adaptive Decremental Assistance in AI-Supported Learning. Protótipo de pesquisa local que mede quanto um estudante resolve sozinho depois de praticar com IA e, a partir dessa evidência, ajusta o teto de ajuda de forma determinística.

> Estado e limites éticos: as Fases 0 a 6 estão implementadas e validadas com testes automatizados e alunos simulados. A Fase 7 (piloto com estudantes reais) depende de aprovação ética institucional e de consentimento/assentimento obtidos fora deste software ([`docs/protocolo.md`](docs/protocolo.md)). As métricas descrevem apenas o desempenho nas tarefas do estudo e não constituem diagnóstico psicológico, avaliação clínica nem medida de inteligência (R25.8).

Sumário: [Problema e tese](#problema-e-tese) | [Ciclo CognitiveLoop](#ciclo-cognitiveloop) | [Regra de regulação e condições](#regra-de-regulação-e-condições-experimentais) | [Métricas](#métricas-do-estudo) | [Arquitetura e papéis](#arquitetura-local-telas-e-papéis) | [Como rodar](#como-rodar) | [CLI](#referência-rápida-da-cli) | [Estrutura e documentação](#estrutura-do-repositório-e-documentação) | [Roteiro](#roteiro)

## Problema e tese

A IA generativa eleva o desempenho imediato na prática, mas o uso sem limites incentiva a terceirização do raciocínio (*cognitive offloading*) e reduz o monitoramento do próprio entendimento. Quando uma atividade conta o acerto obtido com apoio da IA como prova de aprendizado, mistura o que a ferramenta produziu com o que o estudante sabe fazer sozinho. Bastani et al. (2025) observaram esse padrão em matemática: alunos com acesso livre ao GPT-4 se saíram melhor na prática e pior na prova sem IA.

O ADIA separa essas duas medidas: o acerto assistido entra apenas no cálculo da distância (*gap*) entre o desempenho com ajuda e o desempenho autônomo. O teto de suporte só desce quando o estudante demonstra domínio em tarefas feitas sem IA.

## Ciclo CognitiveLoop

```text
   1. Linha de base (4 itens, sem IA)
      |
+---> 2. Prática assistida (4 itens, botões de dica L1 a L4 até o teto)
|     |
|  3. Desafio independente (5 itens, sem IA; ciclo 3 = pós-teste)
|     |
+---- 4. Regra de regulação (ajusta o teto do ciclo seguinte)        x 3 ciclos
      |
   5. Projeto STEAM (sem IA; 4 partes numéricas + justificativa por rubrica cega)
      |
   6. Teste de retenção (4 itens, sem IA; janela de 168 a 216 h / 7 a 9 dias)
```

1. Linha de base (4 itens, sem IA). O estudante resolve problemas de referência e informa a confiança em cada resposta numa escala de 0 a 10 sem valor pré-marcado (DO-41). O sistema registra conhecimento prévio, tempo entre respostas e calibração.
2. Prática assistida (4 itens por ciclo, com IA). O estudante pede dicas por botões fixos de nível, de L1 até o teto vigente, sem chat livre. O sistema conta quantos níveis distintos foram usados por item e registra o acerto assistido.
3. Desafio independente (5 itens por ciclo, sem IA). O conjunto reúne quatro itens equivalentes isomorfos aos praticados e um item de transferência. Nenhuma chamada ao modelo ocorre nesta etapa, e somente este desempenho alimenta o cálculo de proficiência. O desafio independente do ciclo 3 atua como pós-teste.
4. Regra de regulação. Ao fechar cada ciclo, código determinístico compara o desempenho assistido, o desempenho independente e a confiança média para definir o teto do ciclo seguinte.
5. Projeto STEAM (sem IA nesta fatia, DO-46). Depois do pós-teste, abre-se um cenário interdisciplinar associado à habilidade praticada. O cenário inicial (`steam-eq-001`, "A cisterna da horta da escola") traz quatro partes numéricas corrigidas automaticamente e uma justificativa textual avaliada de forma cega pelo professor pela rubrica versionada `rub-modelagem-ecologica` (4 critérios, 0 a 12 pontos).
6. Teste de retenção (4 itens, sem IA, DO-08 e DO-43). Entre 168 h e 216 h (7 a 9 dias) após a entrega do projeto STEAM (ou do pós-teste, quando não há cenário da habilidade), o estudante reabre a mesma sessão com o mesmo código. Antes de 168 h, a tela informa a data e a hora de abertura; acima de 216 h, o sistema aceita as respostas e registra o atraso como fora de protocolo (`retencao_desvio_horas` no banco e `horas_alem_da_janela` no CSV).

### Níveis de ajuda (L1 a L4)

| Nível | Tipo | O que a dica faz | Origem da dica |
| --- | --- | --- | --- |
| L1 | Metacognitivo | Faz uma pergunta aberta sobre o que o estudante já sabe e o que o problema pede | LLM local, sem RAG |
| L2 | Conceitual | Explica a ideia matemática envolvida, sem indicar operação | LLM local + trecho do RAG (`bge-m3`) filtrado pela guarda |
| L3 | Procedural | Indica apenas o primeiro passo de resolução, sem fazer a conta | LLM local + trecho do RAG (`bge-m3`) filtrado pela guarda |
| L4 | Exemplo | Mostra um exemplo resolvido análogo ao item | Sempre pré-escrito do catálogo, sem chamada ao LLM |

Nenhuma dica revela a resposta do item em nenhuma condição experimental. Se o Ollama estiver indisponível, estourar o tempo limite ou produzir texto descartado pela guarda de vazamento ou pelo filtro de qualidade (DO-51), o sistema entrega a dica pré-escrita do mesmo nível.

## Regra de regulação e condições experimentais

Ao fim de cada ciclo, `confiança_média` é normalizada de 0 a 10 para o intervalo de 0 a 1, e todas as medidas de entrada são arredondadas a quatro casas decimais com `ROUND_HALF_UP` antes das comparações (DO-45):

- `gap = acerto_assistido - acerto_independente`
- `viés = confiança_média - acerto_independente`

As condições são avaliadas na ordem exata abaixo, parando na primeira regra satisfeita:

| Ordem | Condição | Decisão | Efeito no ciclo seguinte (Condição B) |
| --- | --- | --- | --- |
| 1 | Alguma medida de entrada indisponível | Manter | Teto inalterado; registra `evidencia_incompleta` (R9.13) |
| 2 | `gap > 0,25` | Onloading | Mantém o teto e exige explicação antes da primeira dica |
| 3 | `independente >= 0,8` e `viés` entre `-0,2` e `0,2` | Fading | Teto desce um nível (satura em L1) |
| 4 | `independente < 0,4` | Escalonar | Teto sobe um nível (satura em L4) |
| 5 | Demais casos | Manter | Teto inalterado |

Independentemente da decisão sobre o teto, quando `viés > 0,25` (excesso de confiança), o sistema exige justificativa da resposta no ciclo seguinte. Todas as sessões iniciam no teto `L4`. A regulação do teto, o onloading e a exigência de justificativa valem apenas na Condição B; nas condições A e C, o sistema calcula e grava a decisão como registro sombra (`decisao_aplicada = 0`). Os limiares padrão (`readme-v1`) podem ser alterados via `uv run adia limiares`: cada mudança grava uma versão nova em tabela append-only, válida apenas para sessões criadas depois (DO-44).

```mermaid
flowchart TD
    A["Fim do ciclo: arredonda medidas (4 casas, ROUND_HALF_UP)"] --> I{"Alguma medida indisponível?"}
    I -->|sim| M0["Manter (teto igual, evidencia_incompleta)"]
    I -->|não| B{"gap > 0,25?"}
    B -->|sim| C["Onloading (mantém teto; exige explicação antes da 1ª dica)"]
    B -->|não| D{"independente >= 0,8 e viés entre -0,2 e 0,2?"}
    D -->|sim| E["Fading (teto desce 1 nível; satura em L1)"]
    D -->|não| F{"independente < 0,4?"}
    F -->|sim| G["Escalonar (teto sobe 1 nível; satura em L4)"]
    F -->|não| H["Manter (teto igual)"]
    I -.->|"medidas disponíveis e viés > 0,25"| J["Excesso de confiança: exige justificativa da resposta (Condição B)"]
```

### Condições experimentais

| Condição | Trajetória do teto | Função no estudo |
| --- | --- | --- |
| A (Suporte constante) | Fixo em L4 em todos os ciclos, com a mesma guarda contra vazamento e sem opção de ver a resposta | Controle com acesso contínuo aos quatro níveis de dica |
| B (ADIA) | Regulado pela regra acima, com onloading e justificativa por excesso de confiança | Condição experimental proposta |
| C (Fading fixo) | Desce um nível por ciclo (L4, depois L3, depois L2), independentemente do desempenho | Separa o efeito de adaptar do efeito de apenas reduzir (inclusão no piloto em aberto) |

O servidor sorteia a condição de forma balanceada por coorte com semente registrada, mantendo diferença máxima de um participante entre grupos (DO-07 e DO-37). As três condições registram as mesmas métricas e o mesmo histórico de decisões.

## Métricas do estudo

| Sigla ou nome | Definição operacional | Observações |
| --- | --- | --- |
| TAI (Taxa de Acerto Independente) | Acertos sem IA / itens corrigidos sem IA | Calculada na linha de base, em cada desafio independente e na retenção |
| TT (Taxa de Transferência) | Acertos em itens de transferência / itens de transferência | Calculada por ciclo sobre o item de transferência do desafio |
| ICM (Índice de Calibração Metacognitiva) | Brier score: média de `(confiança/10 - acerto)²` sobre respostas corrigidas | 0 indica calibração perfeita; o viés sai em métrica separada (`vies`, DO-42) |
| DSS (Dose de Suporte Solicitada) | Níveis distintos de dica pedidos / (`4 x itens praticados`) | Divisor fixo em 4 (L4), independentemente do teto do ciclo (D8) |
| IIC (Índice de Independência Cognitiva) | `TAI / acerto_assistido`, limitado a 1 | Exibido sempre ao lado da TAI; gera alerta se `IIC >= 0,8` e `TAI < 0,4` (DO-05) |
| Retenção | `TAI` no teste de retenção / `TAI` no pós-teste (ciclo 3) | Exportada junto com `horas_alem_da_janela` (DO-08 e DO-43) |
| `steam_partes` e `steam_rubrica` | Proporção de partes numéricas certas; média de pontos / máximo na rubrica | Exportadas separadamente, sem nota composta; rubrica fica `aguardando_rubrica` até a avaliação (DO-46) |

Métricas sem base (denominador zero) nunca são convertidas em zero: ficam registradas como indisponíveis com motivo explícito. Na apresentação em tela, os valores são arredondados para duas casas decimais com `ROUND_HALF_UP` (DO-06); no banco e nos CSV, permanecem em `Decimal` exato com no mínimo seis casas decimais (DO-42). As decisões provisórias ainda abertas para revisão antes do piloto (D8 a D10, DO-41, DO-43, DO-46, DO-48 e DO-49) estão documentadas em [`docs/decisoes.md`](docs/decisoes.md) e resumidas em [`docs/piloto.md`](docs/piloto.md).

## Arquitetura local, telas e papéis

Todo o protótipo roda na máquina local, em `127.0.0.1`, sem chamadas a serviços externos e sem envio de dados de estudante pela rede (DO-17 e DO-39).

| Camada | Implementação atual |
| --- | --- |
| Frontend | React 19, Vite 8, TypeScript 7 e CSS puro (`frontend/src/estilo.css`), sem `shadcn/ui` nem Tailwind. |
| Backend e persistência | Python 3.13, FastAPI restrito a `127.0.0.1` com validação de `Host` (DO-39) e SQLite em modo WAL (`data/adia.db`), com tabelas append-only protegidas por triggers e exclusão auditada (DO-38). |
| IA local (Ollama) | Inferência em CPU (`num_gpu: 0`) em `127.0.0.1:11434`. Modelo padrão `qwen2.5:3b` (tempo limite de 30 s, temperatura 0,3, limite de 120 tokens), com recuo para `qwen2.5:1.5b` se o p95 ultrapassar 20 s na máquina do piloto (D14). |
| Sub-agentes sem roteador | Os papéis L1 (metacognitivo), L2 (conceitual) e L3 (procedural) são selecionados diretamente pelo nível pedido nos botões, sem classificador roteador (DO-47). L4 não chama o LLM e entrega sempre o exemplo pré-escrito do item. |
| RAG local | `uv run adia indexar` segmenta `data/corpus/*.md` (400 a 600 caracteres, sobreposição de 80) com embeddings `bge-m3` em `data/indice_rag/indice.db`. A busca exaustiva em NumPy alimenta apenas L2 e L3, filtrando o trecho pela guarda antes de compor o pedido (DO-11 e DO-47). |
| Guarda em duas camadas | Camada 1: detector determinístico de vazamento (literal, número com tolerância, expressão aritmética sem `eval` e equação linear, orçamento de 2 s; DO-02, DO-03, DO-10 e DO-40). Camada 2: filtro determinístico de qualidade do nível (`adia.guarda.qualidade`, DO-51). Qualquer falha ou rejeição recorre à dica pré-escrita do mesmo nível. |
| Modelagem e simulação (`ml/`) | `ml.simulador`, `ml.poder` (Monte Carlo com teste de Welch) e `ml.dkt` (LSTM por item em PyTorch CPU, extra `ml`) operam apenas sobre dados sintéticos (`sintetico=1`), isolados do servidor pelo contrato `torch-fora-do-servidor` do `import-linter` (DO-49 e DO-50). |

```mermaid
flowchart LR
    subgraph EXT["Superfícies de acesso local"]
        EST["Estudante (/)<br/>Inicio, Item, Steam, Fim"]
        PROF["Professor (/#professor)<br/>Chave + PROF-NN (rubrica cega)"]
        PESQ["Pesquisador (CLI adia)<br/>Limiares, painel, CSV, backup"]
    end

    subgraph API["Backend FastAPI (127.0.0.1:8000)"]
        ORQ["Orquestrador (Servico)"]
        NUC["Núcleo puro<br/>Sessão, Regra, Correção, Métricas"]
        CAT["Catálogo pré-escrito (L1 a L4)"]
        PAP["Papéis por nível (L1 a L3)<br/>sem classificador (DO-47)"]
        RAG["RAG bge-m3 (data/indice_rag)<br/>trecho filtrado pela guarda"]
        GRD["Guarda em 2 camadas<br/>Vazamento + Qualidade (DO-51)"]
    end

    LLM["Ollama CPU (127.0.0.1:11434)<br/>qwen2.5:3b (recuo 1.5b)"]
    DB[("SQLite WAL append-only<br/>data/adia.db")]
    EXP["exportacoes/<br/>painel HTML e CSVs"]

    EST -->|"respostas e pedidos de dica"| ORQ
    ORQ --> NUC
    ORQ --> DB
    ORQ -->|"L4 direto"| CAT
    ORQ -->|"L1 a L3"| PAP
    RAG -->|"somente L2 e L3"| PAP
    PAP --> LLM
    LLM --> GRD
    LLM -.->|"falha ou timeout"| CAT
    GRD -->|"dica aprovada"| EST
    GRD -->|"rejeição"| CAT
    CAT --> EST

    PROF -->|"rubrica STEAM"| ORQ
    PESQ -->|"acesso fora da API (DO-44)"| DB
    PESQ --> EXP
```

### Papéis e superfícies

| Papel | Acesso | O que vê e faz |
| --- | --- | --- |
| Estudante | Navegador em `/` (`Inicio`, `Item`, `Steam`, `Fim`) | Entra com o código `P-NNNN`, percorre o ciclo usando botões de dica na prática assistida e retorna entre 7 e 9 dias depois para a retenção. Não há chat livre nem painel do estudante; condição, acerto e métricas ficam ocultos (DO-41). |
| Professor | Navegador em `/#professor` com a chave de `uv run adia professor chave` e código `PROF-NN` | Avalia de forma cega apenas a justificativa do projeto STEAM pela rubrica versionada. Não vê participante, condição nem respostas numéricas (DO-46). |
| Pesquisador | CLI `uv run adia` e arquivos em `exportacoes/` | Cadastra códigos, versiona limiares, gera o painel HTML estático fora da API (`adia painel`, com métricas por sessão e mapa de calor de atalhos cognitivos; DO-44 e DO-48), exporta CSVs, gera backups e executa exclusões. |

## Como rodar

### Pré-requisitos

Windows (plataforma auditada de `uv.lock`), Python 3.13 com `uv`, Node.js 24 (`npm` 11) e [Ollama](https://ollama.com). O Ollama só é necessário para dicas geradas, indexação do RAG e benchmarks; as etapas sem IA e o portão local rodam com o serviço desligado. A inferência roda em CPU (`num_gpu: 0`) por decisão de estabilidade registrada no hardware de referência (D14).

### Desenvolvimento local

```powershell
uv sync
ollama pull qwen2.5:3b                                           # ~1,9 GB; recuo opcional: qwen2.5:1.5b
ollama pull bge-m3                                               # ~1,2 GB; embeddings do RAG
uv run adia indexar                                              # indexa data/corpus/ em data/indice_rag/
uv run adia participantes criar --coorte piloto --quantidade 30  # códigos P-NNNN para distribuir
.\scripts\dev-backend.ps1                                        # API em http://127.0.0.1:8000
.\scripts\dev-frontend.ps1                                       # outro terminal; Vite em http://127.0.0.1:5173
```

No modo de desenvolvimento, o Vite encaminha `/api` para `127.0.0.1:8000`. O estudante acessa `http://127.0.0.1:5173` e o professor acessa `http://127.0.0.1:5173/#professor` usando a chave gerada por `uv run adia professor chave`. Sem o Ollama em execução, a sessão continua funcionando com as dicas pré-escritas do catálogo.

### Modo piloto (máquina da escola, sem Vite)

```powershell
.\scripts\piloto.ps1 preparar    # uma vez, com rede: dependências, build do frontend, modelos, RAG e benchmark
.\scripts\piloto.ps1 verificar   # antes da coleta: ambiente, guarda e teste real do Ollama
.\scripts\piloto.ps1 subir       # sobe a API servindo frontend/dist em http://127.0.0.1:8000
.\scripts\piloto.ps1 backup      # cópia do banco em data/backups/
.\scripts\piloto.ps1 parar       # encerra a API
```

Com o build em `frontend/dist/`, o estudante entra em `http://127.0.0.1:8000` e o professor avalia as justificativas em `http://127.0.0.1:8000/#professor`. O roteiro operacional completo, com BitLocker, critério de recuo para `qwen2.5:1.5b` e encerramento do estudo, está em [`docs/piloto.md`](docs/piloto.md).

### Portão de verificação local

Antes de cada commit, rode `.\scripts\verificar.ps1` com o Ollama desligado. Dos oito passos do portão, sete executam atualmente: `ruff`, `mypy --strict`, contratos do `import-linter`, `adia itens validar`, `adia guarda verificar`, `pytest` com cobertura mínima de 95% em `adia.nucleo` e `adia.guarda` (DO-12), além de `typecheck` e `vitest` no frontend. O passo 8 (`playwright`) permanece pulado porque a suíte E2E ainda não existe. Para rodar o portão automaticamente antes de cada commit, ative o gancho uma vez por clone:

```powershell
git config core.hooksPath scripts/ganchos
```

Para conferir as versões instaladas sem modificar o ambiente, rode `uv run adia doutor` ou `.\scripts\doutor.ps1`.

### Privacidade, retenção e backups

O banco `data/adia.db` guarda apenas pseudônimos `P-NNNN`. O vínculo entre código e estudante fica restrito a `data/identidade/`, fora do banco e fora do Git (DO-19). A chave do professor fica em `data/privado/` e as cópias geradas por `adia backup` ficam em `data/backups/`, ambos ignorados pelo Git. O prazo padrão de retenção é de 180 dias após a conclusão do teste de retenção (DO-14):

```powershell
uv run adia excluir-dados --participante P-0001   # exclusão a pedido, registrada em auditoria
uv run adia excluir-dados --expirados             # aplica o prazo de 180 dias
```

### Validação sintética, poder estatístico e DKT

```powershell
uv run python -m ml.simulador                     # gera alunos.csv e trajetorias.csv em exportacoes/sinteticos/
uv run python -m ml.poder                         # análise de poder por Monte Carlo (teste de Welch)
uv sync --extra ml                                # instala PyTorch em CPU (opcional, fora da API)
uv run --extra ml python -m ml.dkt                # treina LSTM por item sobre trajetorias.csv sintético
```

A análise longitudinal das revisões humanas das dicas geradas está em [`ml/cadernos/evolucao-dicas.ipynb`](ml/cadernos/evolucao-dicas.ipynb).

## Referência rápida da CLI

Todos os comandos rodam com `uv run adia <comando>`:

| Comando | Opções principais | Função |
| --- | --- | --- |
| `doutor` | nenhuma | Verifica Python, `uv`, Node.js, `npm`, `git` e Ollama sem alterar nada |
| `itens validar` | `--diretorio CAMINHO` | Valida a gramática e as relações de `data/itens/*.adia.toml` |
| `itens formatar` | `--diretorio CAMINHO` | Reescreve cada arquivo de item na forma canônica TOML (D12) |
| `guarda verificar` | `--diretorio CAMINHO` | Executa o conjunto declarado e o catálogo pré-escrito nos portões da guarda |
| `indexar` | nenhuma | Segmenta `data/corpus/*.md` e gera `data/indice_rag/indice.db` com `bge-m3` |
| `participantes criar` | `--coorte NOME --quantidade N` | Cadastra pseudônimos `P-NNNN` para uma coorte |
| `professor chave` | nenhuma | Gera nova chave para `/#professor` em `data/privado/` e revoga a anterior |
| `limiares` | `--independente-fading`, `--gap-maximo`, `--vies-maximo-fading`, `--independente-escalonar`, `--vies-justificativa` | Mostra a versão vigente ou grava nova versão para sessões futuras |
| `painel` | nenhuma | Gera o painel HTML estático do pesquisador em `exportacoes/painel-<data>.html` |
| `exportar` | `--destino CAMINHO` | Valida o replay e exporta `eventos_<id>.csv` e `metricas_<id>.csv` |
| `backup` | `--destino CAMINHO` | Cria cópia consistente do SQLite em `data/backups/` |
| `excluir-dados` | `--participante P-NNNN` ou `--expirados` | Exclui dados de estudante e registra a operação na tabela `exclusao` |
| `benchmark` | `--modelos M1,M2` | Mede latência e vazamento dos modelos no Ollama (sem RAG nem filtro DO-51) e grava em `docs/relatorios/` |
| `amostra-de-dicas` | `--destino CAMINHO --por-nivel N --modelo M` | Gera planilha CSV de revisão humana passando por RAG, guarda e filtro DO-51 |

Os comandos `adia migrar` e `adia replay` permanecem declarados como pendentes (código de saída 3): hoje as migrações do SQLite aplicam-se na inicialização do repositório e o replay de verificação executa automaticamente na reconstrução e na exportação das sessões.

## Estrutura do repositório e documentação

```text
ADIA-Framework-IA/
├─ backend/
│  ├─ adia/        núcleo puro, guarda, IA/RAG, orquestração, persistência, exportação, API e CLI
│  └─ tests/       testes de unidade, propriedades (Hypothesis) e conjuntos de contrato
├─ frontend/       interface React + Vite + TypeScript (telas do estudante e /#professor)
├─ ml/             simulador de alunos, análise de poder, DKT em PyTorch e caderno de dicas
├─ data/
│  ├─ itens/       banco inicial de 36 itens e 24 relações (*.adia.toml)
│  ├─ steam/       cenário STEAM (cisterna da horta) e rubrica versionada (*.adia.toml)
│  ├─ corpus/      textos da disciplina usados pelo RAG (7 arquivos .md)
│  └─ guarda/      conjunto declarado de verificação da guarda (39 casos JSONL)
├─ docs/
│  ├─ diagramas/   diagramas fonte em Excalidraw
│  └─ relatorios/  benchmarks locais e planilhas de revisão humana de dicas
└─ scripts/        scripts PowerShell (dev, doutor, piloto, verificar) e gancho pre-commit
```

Os arquivos operacionais `data/adia.db`, `data/indice_rag/`, `data/identidade/`, `data/privado/`, `data/backups/` e `exportacoes/` ficam fora do controle de versão.

### Mapa da documentação

| Documento | Conteúdo |
| --- | --- |
| [`docs/README.md`](docs/README.md) | Índice geral da documentação, diagramas e relatórios |
| [`docs/piloto.md`](docs/piloto.md) | Roteiro operacional de preparo, coleta, rubrica, retenção e encerramento |
| [`docs/protocolo.md`](docs/protocolo.md) | Protocolo experimental, pré-condições éticas (R25.9), retenção de dados e janelas |
| [`docs/decisoes.md`](docs/decisoes.md) | Registro auditável das decisões de design e operacionais (D6 a D14, DO-01 a DO-51) |
| [`docs/ambiente.md`](docs/ambiente.md) | Versões exigidas, `adia doutor`, códigos de saída e scripts de apoio |
| [`docs/gramatica-itens.md`](docs/gramatica-itens.md) | Gramática normativa e forma canônica de `data/itens/*.adia.toml` |
| [`docs/gramatica-steam.md`](docs/gramatica-steam.md) | Gramática dos cenários STEAM, rubricas versionadas e derivação do cenário inicial |
| [`docs/colunas-csv.md`](docs/colunas-csv.md) | Esquema de colunas, proveniência e chave de junção das exportações CSV |
| [`docs/conjunto-verificacao-guarda.md`](docs/conjunto-verificacao-guarda.md) | Portões e inventário dos casos de verificação da guarda de vazamento |
| [`docs/atalhos-cognitivos.md`](docs/atalhos-cognitivos.md) | Definição provisória dos três padrões do mapa de calor (DO-48) |
| [`docs/criterios-aderencia.md`](docs/criterios-aderencia.md) | Critérios de aderência ao nível de ajuda (filtro DO-51 e revisão humana) |
| [`docs/relatorios/README.md`](docs/relatorios/README.md) | Resumo dos benchmarks de modelos e das 10 rodadas de revisão humana das dicas |

## Roteiro

- [x] Fase 0, fundação: estrutura versionada, fixação de versões, triagem de rede e registro de decisões
- [x] Fase 1, núcleo: banco inicial de 36 itens em TOML canônico, correção automática, regra de regulação, métricas e sessão
- [x] Fase 2, API e persistência: FastAPI em laço local, SQLite append-only, replay verificado e exportação CSV
- [x] Fase 3, interface e STEAM: telas do estudante, cenário STEAM sem IA, retenção em 7 a 9 dias e rubrica cega em `/#professor`
- [x] Fase 4, IA local: benchmark (`qwen2.5:3b` com recuo `1.5b`), sub-agentes por nível sem classificador, RAG `bge-m3`, guarda de vazamento e filtro de qualidade
- [x] Fase 5, painel e operação: limiares versionados, painel HTML do pesquisador fora da API, mapa de calor de atalhos e `scripts/piloto.ps1`
- [x] Fase 6, validação sintética: simulador de alunos, análise de poder (Welch) e DKT com PyTorch CPU
- [ ] Fase 7, piloto: coleta com estudantes reais após aprovação ética institucional e consentimento/assentimento ([`docs/protocolo.md`](docs/protocolo.md) e [`docs/piloto.md`](docs/piloto.md))

## Referências principais

- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: evidence from high school mathematics. *PNAS*, 122(26).
- Hefter, M. H. (2026). The illusion of outsourcing learning: A learner-centered perspective on AI in education.
- Koedinger, K. R., & Aleven, V. (2007). Exploring the assistance dilemma in experiments with cognitive tutors. *Educational Psychology Review*, 19(3).
- Kozachek, D., & Janson, A. (2026). Orchestrating Scaffolding AI Agents: Design Principles for Mechanism-Specific Support.
- Li, X., Fan, Y., Gašević, D., et al. (2026). FLoRA: an advanced AI-powered engine to facilitate hybrid human-AI regulated learning. *Computers & Education*, 243.
- Renkl, A., & Atkinson, R. K. (2003). Structuring the transition from example study to problem solving in cognitive skill acquisition. *Educational Psychologist*, 38(1).
- Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving. *Journal of Child Psychology and Psychiatry*, 17(2).
- Referências temáticas do BRACIS / ENIAC 2026: Gouvêa et al. (agente de RL em tutor inteligente), Victorio et al. (roteadores de LLM destilados, referência inicial antes de DO-47) e Medeiros et al. (LLMs locais em tutoria).

## Autor

Lucas Abreu Estrela
