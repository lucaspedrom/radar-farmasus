# API Dados Abertos Compras.gov.br — CATMAT, BPS e Pesquisa de Preços

Documentação dos endpoints identificados e validados empiricamente em `https://dadosabertos.compras.gov.br` (Swagger UI: [dadosabertos.compras.gov.br/swagger-ui/index.html](https://dadosabertos.compras.gov.br/swagger-ui/index.html) | [Manual Oficial PDF](https://www.gov.br/compras/pt-br/acesso-a-informacao/manuais/manual-dados-abertos/manual-api-compras.pdf)).

---

## 1. Acesso, Autenticação e Paginação

* **Autenticação:** Não requer cadastro, login ou API Key para consultas (`GET`).
* **Paginação:** Parâmetros `pagina` (base `1`) e `tamanhoPagina` com limite máximo de **500 registros por página**.
* **Formato:** REST / JSON (com endpoints espelho `*_CSV` disponíveis em módulos como Pesquisa de Preços, PGC e UASG).

---

## 2. Módulo Material (`modulo-material`) — Taxonomia CATMAT

O CATMAT organiza materiais na hierarquia: **Grupo → Classe → PDM (Produto Descritivo Básico) → Item (Código BR)**.

### 2.1. O Comportamento Crítico do Parâmetro `bps`

Segundo o Manual do Usuário oficial da API, o parâmetro booleano `bps` indica se o registro está relacionado ao **Banco de Preços em Saúde (BPS)** do Ministério da Saúde (`0` = False/Não, `1` = True/Sim, **valor padrão: `false`**).

> [!IMPORTANT]
> **Pegadinha confirmada em teste real:** Omitir `bps` na URL aplica o default **`bps=false` no backend**, o que **exclui** todos os itens marcados no BPS. Como o Swagger UI já vem com `bps=false` pré-preenchido, uma consulta desatenta perde **89,75% dos itens** da classe de Drogas e Medicamentos.

### 2.2. Números Validados Empiricamente

#### A. `1_consultarGrupoMaterial`
* **Endpoint:** `GET /modulo-material/1_consultarGrupoMaterial?pagina=1`
* **Grupo identificado:** `65` — `"EQUIPAMENTOS E ARTIGOS PARA USO MÉDICO, DENTÁRIO E VETERINÁRIO"`

#### B. `2_consultarClasseMaterial`
* **Endpoint:** `GET /modulo-material/2_consultarClasseMaterial?pagina=1&codigoGrupo=65&bps=false`
* **Classe identificada:** `6505` — `"DROGAS E MEDICAMENTOS"`

#### C. `3_consultarPdmMaterial`
* **Endpoint:** `GET /modulo-material/3_consultarPdmMaterial`
* **Resultados verificados por combinação de filtros:**

| `codigoGrupo` | `codigoClasse` | `bps` | Total de PDMs |
| :---: | :---: | :---: | :---: |
| `65` | `6505` | `false` | `1.904` |
| `65` | `6505` | `true` | **`4.758`** |
| `null` | `null` | `false` | `20.454` |
| `null` | `null` | `true` | **`7.567`** |

**Conclusões sobre PDMs:**
* A Classe `6505` possui **`6.662` PDMs** no total (`4.758` BPS + `1.904` não-BPS) — `71,4%` estão sob `bps=true`.
* Existem **`7.567` PDMs** com `bps=true` no catálogo inteiro: `4.758` dentro da `6505` e **`2.809` fora da `6505`** (insumos hospitalares, cirúrgicos, laboratoriais, odontológicos, reagentes, etc.).
* A união (`Classe 6505` completa + todos os PDMs `bps=true`) totaliza **`9.471` PDMs** (~19 páginas com `tamanhoPagina=500`).

#### D. `4_consultarItemMaterial`
* **Endpoint:** `GET /modulo-material/4_consultarItemMaterial`
* **Resultados verificados para `codigoGrupo=65&codigoClasse=6505`:**

| Parâmetro `bps` | URL testada | Total de Itens | % da Classe `6505` |
| :---: | :--- | :---: | :---: |
| Omitido (`--`) | `?pagina=1&tamanhoPagina=20&codigoGrupo=65&codigoClasse=6505` | `12.427` | 10,25% |
| `false` | `?pagina=1&tamanhoPagina=20&codigoGrupo=65&codigoClasse=6505&bps=false` | `12.427` | 10,25% |
| `true` | `?pagina=1&tamanhoPagina=20&codigoGrupo=65&codigoClasse=6505&bps=true` | **`108.836`** | **89,75%** |

**Conclusões sobre Itens:**
* Confirmado que `bps` omitido ≡ `bps=false`.
* A Classe `6505` completa possui **`121.263` itens** (`108.836` BPS + `12.427` não-BPS).
* Com `tamanhoPagina=500`, a extração completa da Classe `6505` exige apenas **`243` requisições** (`218` páginas para `bps=true` + `25` para `bps=false`).

### 2.3. Endpoints Complementares Mapeados no `modulo-material`

| Endpoint | Finalidade no Projeto |
| :--- | :--- |
| `GET /modulo-material/5_consultarMaterialNaturezaDespesa` | Natureza de despesa associada ao PDM. |
| `GET /modulo-material/6_consultarMaterialUnidadeFornecimento` | Unidades de fornecimento válidas por PDM (essencial para normalizar caixa vs comprimido/ampola). |
| `GET /modulo-material/7_consultarMaterialCaracteristicas` | Características estruturadas do item por PDM (dosagem, concentração, apresentação). |

---

## 3. Módulo Pesquisa de Preços (`modulo-pesquisa-preco`)

Permite consultar preços praticados nas compras públicas diretamente por código PDM ou código de item CATMAT, evitando o *fan-out* de varrer contratações genéricas.

* **Endpoint testado (exemplo PDM `349` — Ampicilina):**
  ```text
  GET https://dadosabertos.compras.gov.br/modulo-pesquisa-preco/1_consultarMaterial?pagina=1&tamanhoPagina=10&tipo=codigoPdm&codigo=349&dataResultado=false
  ```
* **Outros endpoints do módulo:**
  * `GET /modulo-pesquisa-preco/1.1_consultarMaterial_CSV`
  * `GET /modulo-pesquisa-preco/2_consultarMaterialDetalhe`
  * `GET /modulo-pesquisa-preco/2.1_consultarMaterialDetalhe_CSV`

### Pendências de Validação neste Módulo
- [ ] Comparar retorno de `1_consultarMaterial` com `dataResultado=false`, `dataResultado=true` e parâmetro omitido.
- [ ] Verificar se existe filtro `bps` implícito ou explícito nesse módulo.
- [ ] Mapear campos de embalagem/unidade (`unidadeFornecimento`, `capacidadeUnidadeMedida`), data (`dataCompra`, `dataResultado`, `dataHoraAtualizacaoCompra`) e chave de vínculo (`idCompra`).

---

## 4. Outros Módulos Relevantes na Mesma API

* **Contratações Lei 14.133/2021 (`modulo-contratacoes`):**
  * `/modulo-contratacoes/1_consultarContratacoes_PNCP_14133`
  * `/modulo-contratacoes/2_consultarItensContratacoes_PNCP_14133` *(permite busca por CATMAT)*
  * `/modulo-contratacoes/3_consultarResultadoItensContratacoes_PNCP_14133`
* **Atas de Registro de Preços (`modulo-arp`):**
  * `/modulo-arp/1_consultarARP`, `/modulo-arp/2_consultarARPItem`, `/modulo-arp/4_consultarEmpenhosSaldoItem`, `/modulo-arp/5_consultarAdesoesItem`
* **UASG / Órgãos (`modulo-uasg`):**
  * `/modulo-uasg/1_consultarUasg`, `/modulo-uasg/2_consultarOrgao`

> [!NOTE]
> **Ponto de atenção sobre cobertura federativa:** Os dados do `dadosabertos.compras.gov.br` refletem principalmente o ecossistema **SIASG / Compras.gov.br** (compras federais, EBSERH, Ministério da Saúde e entes subnacionais aderentes à plataforma federal, além de registros BPS). Estados e municípios que operam em portais próprios/privados fora do Compras.gov.br devem ser complementados via API direta do **PNCP**.
