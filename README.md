# Radar FarmaSUS

Projeto de engenharia e análise de dados para monitoramento, padronização e inteligência de preços de **medicamentos e insumos de saúde** nas compras públicas brasileiras (SUS), integrando as APIs abertas do **Compras.gov.br (CATMAT/BPS)** e do **Portal Nacional de Contratações Públicas (PNCP)**.

## Status Atual

Fase inicial de descoberta e mapeamento técnico das fontes de dados oficiais.

## Documentação Técnica

* [Mapeamento da API Compras.gov.br (CATMAT, BPS e Pesquisa de Preços)](docs/api-compras-gov-catmat.md) — estrutura do catálogo de medicamentos (Grupo `65`, Classe `6505`), comportamento empírico do filtro `bps` (`true` vs `false` vs omitido), endpoints de preços praticados e próximos testes.
* [Mapeamento das APIs do PNCP](docs/api-pncp.md) — portas de entrada (`/api/consulta/v1`, `/api/pncp/v1`, `/api/search/`), fluxo em 3 níveis para itens e resultados homologados, limites de paginação, códigos de erro, rate limiting, bloqueio de egress estrangeiro e limitações estruturais.

## Estratégia Inicial Definida

1. **Eixo de Domínio (CATMAT-first):** construir a dimensão mestra de medicamentos (`dim_catmat`) a partir do `modulo-material` do Compras.gov.br, realizando obrigatoriamente **duas passagens explícitas** (`bps=true` e `bps=false`) na Classe `6505` (total de `121.263` itens distribuídos em `6.662` PDMs) e opcionalmente nos insumos correlatos (`bps=true` fora da `6505`, somando `7.567` PDMs no total).
2. **Preços Praticados e Benchmarking:** validar e extrair o histórico indexado por PDM/CATMAT via `modulo-pesquisa-preco` e `modulo-contratacoes` do `dadosabertos.compras.gov.br`.
3. **Expansão Federativa (PNCP):** integrar o pipeline incremental do PNCP (`pncp.gov.br`) para alcançar compras estaduais e municipais realizadas fora da plataforma Compras.gov.br, usando a dimensão CATMAT como referência de padronização.

## Próximos Passos

- [ ] Validar os parâmetros `dataResultado`, `bps` e o schema de retorno de `/modulo-pesquisa-preco/1_consultarMaterial` (ex.: PDM `349` — Ampicilina).
- [ ] Verificar a cobertura federativa de `/modulo-contratacoes/2_consultarItensContratacoes_PNCP_14133` frente à API direta do PNCP.
- [ ] Estruturar o projeto Python (`pyproject.toml`), extrator inicial do catálogo CATMAT (`Classe 6505` + `bps=true`) e armazenamento local em Parquet/DuckDB.
