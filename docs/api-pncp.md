# APIs do Portal Nacional de Contratações Públicas (PNCP)

Mapeamento técnico do processo de requisição de dados públicos no PNCP (`https://pncp.gov.br`), cobrindo acesso, autenticação, fluxo de coleta até o nível de item/preço, limites operacionais e riscos.

---

## 1. Portas de Entrada do PNCP

| API | Base URL | Documentação | Autenticação |
| :--- | :--- | :--- | :--- |
| **API de Consulta (Oficial)** | `https://pncp.gov.br/api/consulta/v1` | [Swagger Consulta](https://pncp.gov.br/api/consulta/swagger-ui/index.html) / [OpenAPI JSON](https://pncp.gov.br/api/consulta/v3/api-docs) | Não requer (`GET` público) |
| **API de Integração / PNCP** | `https://pncp.gov.br/api/pncp/v1` | [Manual de Integração v2.6](https://pncp.gov.br/manual/pt-br/latest/) / [Swagger PNCP](https://pncp.gov.br/api/pncp/swagger-ui/index.html?configUrl=/pncp-api/v3/api-docs/swagger-config) | **`GET` público** (não requer token); escrita (`POST`/`PUT`/`PATCH`/`DELETE`) exige credenciamento MGI + JWT Bearer (1h) |
| **API de Busca do Portal** | `https://pncp.gov.br/api/search/` | Não documentada oficialmente (usada pelo frontend) | Não requer (exige `User-Agent`), mas tem limite de ~10.000 resultados por consulta |

---

## 2. Endpoints da API de Consulta (`/api/consulta/v1`)

| Endpoint | Finalidade | Parâmetros Obrigatórios | `tamanhoPagina` |
| :--- | :--- | :--- | :---: |
| `/v1/contratacoes/publicacao` | Contratações por data de publicação | `dataInicial`, `dataFinal`, `codigoModalidadeContratacao`, `pagina` | `10` a `50` |
| `/v1/contratacoes/atualizacao` | Contratações por data de atualização global *(incremental)* | `dataInicial`, `dataFinal`, `codigoModalidadeContratacao`, `pagina` | `10` a `50` |
| `/v1/contratacoes/proposta` | Contratações com propostas em aberto | `dataFinal`, `pagina` *(não aceita `dataInicial`)* | `10` a `50` |
| `/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}` | Detalhe de uma contratação específica | Chaves no path | — |
| `/v1/atas` | Atas de Registro de Preços por vigência | `dataInicial`, `dataFinal`, `pagina` | `10` a `500` |
| `/v1/atas/atualizacao` | Atas por atualização global | `dataInicial`, `dataFinal`, `pagina` | `10` a `500` |
| `/v1/contratos` | Contratos/Empenhos por publicação | `dataInicial`, `dataFinal`, `pagina` | `10` a `500` |
| `/v1/contratos/atualizacao` | Contratos por atualização global | `dataInicial`, `dataFinal`, `pagina` | `10` a `500` |
| `/v1/instrumentoscobranca/inclusao` | Instrumentos de cobrança / NFs | `dataInicial`, `dataFinal`, `pagina` | `10` a `100` |
| `/v1/pca/` | Itens de PCA por ano e classificação | `anoPca`, `codigoClassificacaoSuperior`, `pagina` | `10` a `500` |
| `/v1/pca/usuario` | Itens de PCA por ano e usuário | `anoPca`, `idUsuario`, `pagina` | `10` a `500` |
| `/v1/pca/atualizacao` | PCA por atualização global | `dataInicio`, `dataFim`, `pagina` | `10` a `500` |

### Códigos de `codigoModalidadeContratacao`
O parâmetro é obrigatório nos endpoints de publicação e atualização (não há consulta única para todas as modalidades):
* `1` Leilão - Eletrônico | `2` Diálogo Competitivo | `3` Concurso | `4` Concorrência - Eletrônica | `5` Concorrência - Presencial
* **`6` Pregão - Eletrônico** | `7` Pregão - Presencial | **`8` Dispensa de Licitação** | **`9` Inexigibilidade**
* `10` Manifestação de Interesse | `11` Pré-qualificação | `12` Credenciamento | `13` Leilão - Presencial

---

## 3. Fluxo em 3 Níveis para Chegar a Preços e Vencedores

O endpoint `/api/consulta/v1/contratacoes/*` retorna apenas os metadados da contratação (sem itens). Para análise de preços unitários no PNCP é necessário executar um fluxo em 3 etapas usando `(cnpj, ano, sequencial)` ou `numeroControlePNCP` (`CNPJ(14)-1-SEQUENCIAL(6)/ANO(4)`):

1. **Capa da Contratação (`/api/consulta/v1/contratacoes/publicacao` ou `/atualizacao`):**
   * Obtém `orgaoEntidade.cnpj`, `anoCompra`, `sequencialCompra`, `objetoCompra`, `unidadeOrgao` (UF/município IBGE), `valorTotalEstimado`, `valorTotalHomologado`, `dataAtualizacaoGlobal`.
2. **Itens da Contratação (`/api/pncp/v1` — público para `GET`):**
   * `GET /api/pncp/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}/itens/quantidade`
   * `GET /api/pncp/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}/itens`
   * Traz `numeroItem`, `materialOuServico`, `descricao`, `informacaoComplementar`, `quantidade`, `unidadeMedida`, `valorUnitarioEstimado`, `orcamentoSigiloso` (retorna `0` antes do resultado se sigiloso), `temResultado`, `catalogoCodigoItem` (CATMAT quando preenchido) e `ncmNbsCodigo`.
3. **Resultados Homologados (`/api/pncp/v1` — público para `GET`):**
   * Para itens com `temResultado == true`:
   * `GET /api/pncp/v1/orgaos/{cnpj}/compras/{ano}/{sequencial}/itens/{numeroItem}/resultados`
   * Traz `quantidadeHomologada`, `valorUnitarioHomologado`, `percentualDesconto`, `tipoPessoa` (`PJ`/`PF`/`PE`), `niFornecedor`, `nomeRazaoSocialFornecedor`, `porteFornecedorNome`, `localidadeFornecedor` (`uf`, `codigoIbge`), `dataResultado` e `situacaoCompraItemResultadoId`.

> [!WARNING]
> **Limitação estrutural em Contratos:** Os endpoints de `/v1/contratos` informam apenas o valor global do contrato, sem detalhar itens e quantidades contratadas em JSON (que frequentemente ficam apenas em PDFs anexos de empenhos). Por isso, o par **Item + Resultado** é a fonte estruturada principal de preços unitários no PNCP.

---

## 4. Limites, Pegadinhas e Riscos Operacionais

1. **Formato de data:** Obrigatoriamente `yyyyMMdd` sem hífens (ex.: `20261217`). Datas com hífen retornam `422`. *(Atenção: `/v1/pca/atualizacao` usa `dataInicio`/`dataFim` em vez de `dataInicial`/`dataFinal`.)*
2. **`pagina` obrigatório (base 1):** Omitir `pagina` ou ultrapassar o teto de `tamanhoPagina` retorna `400 Bad Request`.
3. **`204 No Content` em consultas vazias:** Quando não há registros no filtro, a API devolve HTTP `204` com corpo vazio (não `200` com `[]`). O cliente HTTP deve tratar `204` antes de tentar decodificar JSON.
4. **Rate limiting (`429 Too Many Requests`):** O WAF do `gov.br` limita requisições por IP sem cota fixa documentada (chamadas rápidas em sequência disparam `429`). Recomenda-se intervalo entre chamadas (`0,5s`–`1,0s`), baixa concorrência e *backoff* exponencial com *jitter*.
5. **Bloqueio de IPs de Cloud Estrangeira:** O host `pncp.gov.br` frequentemente descarta pacotes TCP (*SYN timeout*) vindos de data centers fora do Brasil (US/EU). Pipelines em nuvem devem rodar em região no Brasil (ex.: São Paulo — `sa-east-1` / `southamerica-east1`) ou usar egresso em IP brasileiro.
6. **Instabilidade e latência:** A API de consulta opera com infraestrutura separada do Portal web e apresenta instabilidades periódicas e latência alta em janelas longas, exigindo ingestão incremental com *checkpointing* e camada Bronze (raw) idempotente.
7. **Esquema e LGPD:**
   * **CNPJ Alfanumérico (julho/2026+):** tipar `cnpj` sempre como texto (`VARCHAR(14)`), nunca inteiro.
   * **CPFs (`tipoPessoa == "PF"`):** mascarar/anonimizar CPFs de fornecedores pessoa física antes de expor painéis públicos.
