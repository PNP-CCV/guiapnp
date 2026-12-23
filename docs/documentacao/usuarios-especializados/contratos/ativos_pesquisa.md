---
layout: default
title: "Ativos de Pesquisa"
toc: true
---
# Ativos de Pesquisa

* TOC
{:toc}

> **Para quem é:** 🔌 integradores externos · 👔 gestores · 🛠️ desenvolvedores

**Slug:** `ativos_pesquisa` · **Versão:** `1.1.2` · **Owner:** SETEC
**Status:** `active` · **Spec:** `dataContractSpecification: "1.2.0"`
**Área Temática:** Pesquisa e Inovação

## Resumo de negócio

Este **[Contrato de Dados]({{site.baseurl}}/documentacao/coletor/glossario#contrato-de-dados)** descreve os **ativos de propriedade intelectual** depositados e concedidos à instituição: patentes, marcas, desenhos industriais, cultivares, topografias de circuitos integrados, programas de computador e organismos geneticamente modificados. Cada registro representa um ativo com processo junto ao **INPI**, sua situação de registro e a eventual transferência, licenciamento ou cessão a terceiros.

A **[PNP]({{site.baseurl}}/documentacao/coletor/glossario#pnp)** coleta este contrato para mensurar a **inovação e a transferência de tecnologia** da rede federal — quanto se deposita, quanto se concede e quanto efetivamente chega ao setor produtivo.

Este contrato é composto por um único **[Modelo de Dados]({{site.baseurl}}/documentacao/coletor/glossario#modelo-de-dados)**, e ele é obrigatório — diferente de [Acordos de Parceria]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/acordos_de_parceria), cujo modelo único é opcional.

## Modelos contidos

- **`ativos_pesquisa`** *(obrigatório no fluxo)* — ativos de propriedade intelectual com número de processo no INPI, titularidade, datas de depósito e concessão, validade, situação do registro e totais de contratos de transferência, licenciamento e cessão.

> ℹ️ **Atenção ao vocabulário:** *obrigatório / opcional / desabilitado* acima é atributo do **modelo**, declarado no bloco `meta` do contrato — não confundir com a coluna **Obrigatório** da tabela de campos, que diz se aquela *coluna* precisa vir preenchida. Ver [Anatomia do YAML]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/anatomia_yaml) e [Status do contrato]({{site.baseurl}}/documentacao/coletor/status_do_contrato).

## Modelo `ativos_pesquisa`

> ℹ️ **No fluxo do Coletor:** modelo **obrigatório** (`meta.required: true`) e **habilitado** (`meta.disabled: false`). O Coletor cobra a configuração e a extração dele: enquanto isso não acontece, o [status do contrato]({{site.baseurl}}/documentacao/coletor/status_do_contrato) não avança.

### Resumo do modelo

Tabela única do contrato. Cada linha é um ativo de propriedade intelectual identificado por `id_ativo_pesq`, com o número do processo no INPI como identificador externo. O modelo tem dependência de outros conjuntos de dados da instituição — em especial o de projetos de pesquisa que originou o ativo —, mas essa relação não é declarada como `references` no YAML.

> ℹ️ **Modelo fechado:** `additionalFields: false` — qualquer coluna não declarada abaixo é rejeitada na validação de schema.

### Tabela de campos

| Campo | Tipo | Obrigatório | Constraints | Descrição |
|---|---|---|---|---|
| `id_ativo_pesq` | `integer` | sim | `primaryKey` | Identificador único para cada ativo de propriedade intelectual |
| `num_inpi_ativo_pesq` | `string` | sim | — | Número do processo de registro do ativo junto ao órgão competente |
| `tipo_ativo_pesq` | `string` | sim | `enum` (8 valores — ver legenda abaixo) | Tipo de propriedade intelectual correspondente ao ativo |
| `titular_inpi_ativo_pesq` | `boolean` | não | — | A instituição que informa o ativo registrou-se como titular junto ao INPI |
| `cotitular_inpi_ativo_pesq` | `boolean` | não | — | A instituição que informa o ativo registrou-se como co-titular junto ao INPI |
| `data_deposito_ativo_pesq` | `date` | não | — | Data em que a instituição depositou o pedido de registro do ativo no INPI |
| `data_concessao_ativo_pesq` | `date` | não | — | Data em que o INPI concedeu o registro do ativo à instituição |
| `validade_ativo_pesq` | `integer` | não | — | Prazo de validade do registro do ativo, em anos |
| `sit_registro_ativo_pesq` | `string` | sim | `enum: [Ativo, Inativo, Pedido em análise]` | Situação atual do registro de propriedade intelectual |
| `ativo_pesq_transferido` | `boolean` | sim | — | O ativo foi transferido, licenciado e/ou cedido para outra instituição |
| `total_transf_ativo_pesq` | `integer` | sim | — | Número total de contratos de transferência de tecnologia não patenteada, não patenteável e de know-how relacionados ao ativo |
| `total_licenc_ativo_pesq` | `integer` | sim | — | Número total de contratos de licenciamento de propriedade industrial relacionados ao ativo |
| `total_cessao_ativo_pesq` | `integer` | sim | — | Número total de contratos de cessão de propriedade industrial relacionados ao ativo |
| `estrutura` | `string` | sim | `referencia_pnp: campi` (conferido na extração — ver nota) | Estrutura à qual vinculam-se os ativos. Formato: `{codigo}`, fornecido pelo Coletor PNP |

#### Valores de `tipo_ativo_pesq`

Propriedade industrial: `Patente de Invenção`, `Patente de Modelo de Utilidade`, `Marca`, `Desenho Industrial`, `Topografia de Circuitos Integrados`.

Demais regimes: `Cultivar`, `Programa de Computador`, `Organismo Geneticamente Modificado`.

> ℹ️ **`referencia_pnp` agora é conferido na extração.** O campo `estrutura` declara `referencia_pnp: {recurso: campi, tipo: codigo, severidade: erro}`, e o Coletor confere esse código contra o espelho local de estruturas antes de gravar o Parquet — a mesma checagem que a PNP faz depois do envio, antecipada. Como a `severidade` declarada é `erro`, um código que não existe no cadastro **reprova o teste do contrato** — a extração conclui, mas o apontamento aparece em **Ver resultados de teste**, com o campo e as linhas envolvidas, e o envio à PNP fica barrado. Ver [Validação referencial]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/validacao_referencial).

### Regras de qualidade

Além do schema (colunas obrigatórias, tipos e rejeição de colunas extras via `additionalFields: false`), o modelo declara regras `quality` do tipo `sql`:

| Regra | Consulta | Espera |
|---|---|---|
| Os totais de contratos não podem ser negativos | `SELECT COUNT(*) FROM ativos_pesquisa WHERE total_transf_ativo_pesq < 0 OR total_licenc_ativo_pesq < 0 OR total_cessao_ativo_pesq < 0` | `mustBe: 0` |
| `num_inpi_ativo_pesq` (processo no órgão competente) deve ser único e não vazio | `SELECT COUNT(*) FROM (SELECT id_ativo_pesq FROM ativos_pesquisa WHERE NULLIF(TRIM(num_inpi_ativo_pesq), '') IS NULL UNION ALL SELECT MIN(id_ativo_pesq) FROM ativos_pesquisa WHERE NULLIF(TRIM(num_inpi_ativo_pesq), '') IS NOT NULL GROUP BY UPPER(TRIM(num_inpi_ativo_pesq)) HAVING COUNT(*) > 1) violacoes` | `mustBe: 0` |
| A concessão não pode anteceder o depósito | `SELECT COUNT(*) FROM ativos_pesquisa WHERE data_concessao_ativo_pesq < data_deposito_ativo_pesq` | `mustBe: 0` |
| `data_deposito_ativo_pesq`, quando informada, não pode ser posterior ao fim do ano de referência; `data_concessao_ativo_pesq`, quando informada, não pode estar no futuro | `SELECT COUNT(*) FROM ativos_pesquisa WHERE (data_deposito_ativo_pesq IS NOT NULL AND data_deposito_ativo_pesq > DATE '#ANO_REFERENCIA#-12-31') OR (data_concessao_ativo_pesq IS NOT NULL AND data_concessao_ativo_pesq > current_date)` | `mustBe: 0` |
| Pedidos em análise devem ter concessão e validade vazias | `SELECT COUNT(*) FROM ativos_pesquisa WHERE sit_registro_ativo_pesq = 'Pedido em análise' AND (data_concessao_ativo_pesq IS NOT NULL OR validade_ativo_pesq IS NOT NULL)` | `mustBe: 0` |
| Registros ativos devem ter data de concessão | `SELECT COUNT(*) FROM ativos_pesquisa WHERE sit_registro_ativo_pesq = 'Ativo' AND data_concessao_ativo_pesq IS NULL` | `mustBe: 0` |
| `ativo_pesq_transferido` deve ser coerente com a soma dos três totais | `SELECT COUNT(*) FROM ativos_pesquisa WHERE (ativo_pesq_transferido = TRUE AND total_transf_ativo_pesq + total_licenc_ativo_pesq + total_cessao_ativo_pesq = 0) OR (ativo_pesq_transferido = FALSE AND total_transf_ativo_pesq + total_licenc_ativo_pesq + total_cessao_ativo_pesq > 0)` | `mustBe: 0` |
| A estrutura não pode ser titular e co-titular do mesmo ativo | `SELECT COUNT(*) FROM ativos_pesquisa WHERE titular_inpi_ativo_pesq = TRUE AND cotitular_inpi_ativo_pesq = TRUE` | `mustBe: 0` |
| O prazo de validade, quando informado, deve ser maior que zero | `SELECT COUNT(*) FROM ativos_pesquisa WHERE validade_ativo_pesq <= 0` | `mustBe: 0` |
| `estrutura` deve vir preenchida com valor não vazio | `SELECT COUNT(*) FROM ativos_pesquisa WHERE NULLIF(TRIM(estrutura), '') IS NULL` | `mustBe: 0` |

São condicionalidades que o schema sozinho não expressa — a principal delas é a coerência entre a indicação de transferência e a contagem de contratos: quem marca `ativo_pesq_transferido: true` precisa declarar pelo menos um contrato nos três totais, e quem marca `false` não pode declarar nenhum. Quando `sit_registro_ativo_pesq` é `Pedido em análise`, `data_concessao_ativo_pesq` e `validade_ativo_pesq` devem ser vazios (`NULL`); quando é `Ativo`, `data_concessao_ativo_pesq` é obrigatória. Um pedido em análise **pode** estar transferido: a LPI permite licenciar e ceder pedido de patente (arts. 58 e 61), então a transferência de pedidos não é restringida. Essas regras rodam uma vez, sobre o contrato inteiro, ao fim da extração ([validação e qualidade]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/validacao_e_qualidade)) — uma violação **não** reprova a extração deste modelo (o Parquet fica gravado normalmente); ela deixa o contrato em "Qualidade Reprovada" e bloqueia o envio até a linha ser corrigida na origem.

> ℹ️ **Ano de referência.** As datas de depósito e concessão continuam opcionais: a regra só as confere quando vêm preenchidas. O token `#ANO_REFERENCIA#` é substituído pelo Coletor antes de o contrato chegar ao motor: é o **ano-base** da coleta, `ciclo.ano - 1` (o ciclo de 2026 aceita depósitos até 2025-12-31). Já a concessão é comparada com a data corrente (`current_date`), não com o ano de referência.

### Exemplo válido

```json
{
  "id_ativo_pesq": 811,
  "num_inpi_ativo_pesq": "BR 10 2023 012345 6",
  "tipo_ativo_pesq": "Patente de Invenção",
  "titular_inpi_ativo_pesq": true,
  "cotitular_inpi_ativo_pesq": false,
  "data_deposito_ativo_pesq": "2023-06-19",
  "data_concessao_ativo_pesq": "2025-11-04",
  "validade_ativo_pesq": 20,
  "sit_registro_ativo_pesq": "Ativo",
  "ativo_pesq_transferido": true,
  "total_transf_ativo_pesq": 0,
  "total_licenc_ativo_pesq": 1,
  "total_cessao_ativo_pesq": 0,
  "estrutura": "12"
}
```

### Exemplos inválidos

| Payload (resumido) | Erro |
|---|---|
| `{"num_inpi_ativo_pesq": "BR 10 ...", "tipo_ativo_pesq": "Marca"}` (sem `id_ativo_pesq`) | `Required field 'id_ativo_pesq' is missing` |
| `{"id_ativo_pesq": 811, "tipo_ativo_pesq": "Marca"}` (sem `ativo_pesq_transferido`) | `Required field 'ativo_pesq_transferido' is missing` |
| `{..., "tipo_ativo_pesq": "Patente"}` (valor fora do `enum`) | `Value 'Patente' for field 'tipo_ativo_pesq' not in enum` |
| `{..., "data_deposito_ativo_pesq": "19/06/2023"}` (formato errado, `date` espera ISO 8601) | `Type mismatch on 'data_deposito_ativo_pesq': expected date, got string '19/06/2023'` |
| `{..., "validade_ativo_pesq": "20 anos"}` (`string` em vez de `integer`) | `Type mismatch on 'validade_ativo_pesq': expected integer, got string` |
| `{..., "inventor": "Ana Souza"}` (coluna não declarada) | `Field 'inventor' not in schema (additionalFields: false)` |
| `{..., "ativo_pesq_transferido": true, "total_transf_ativo_pesq": 0, "total_licenc_ativo_pesq": 0, "total_cessao_ativo_pesq": 0}` (transferência declarada sem contrato nenhum) | `Se o ativo foi transferido, o total de contratos de transferência, licenciamento e cessão, somados, não podem ser zero. Mesma coisa para ativos não transferidos.: Actual custom_sql(ativos_pesquisa) was 1, expected = 0` |
| `{..., "sit_registro_ativo_pesq": "Pedido em análise", "data_concessao_ativo_pesq": "2025-11-04", "validade_ativo_pesq": null}` | Regra de qualidade violada: pedidos em análise devem ter a data da concessão e o prazo de validade vazios. |
| `{..., "sit_registro_ativo_pesq": "Pedido em análise", "data_concessao_ativo_pesq": null, "validade_ativo_pesq": 20}` | Regra de qualidade violada: pedidos em análise devem ter a data da concessão e o prazo de validade vazios. |
| `{..., "sit_registro_ativo_pesq": "Ativo", "data_concessao_ativo_pesq": null}` | Regra de qualidade violada: registro ativo deve ter data de concessão. |
| `{..., "data_deposito_ativo_pesq": "2026-02-10"}` (ciclo 2026, ano de referência 2025) | Regra de qualidade violada: depósito, quando informado, não pode ser posterior ao ano de referência; concessão, quando informada, não pode ser futura. |

## Histórico de versões

| Versão | Data | Mudança | Breaking? |
|---|---|---|---|
| `1.0.0` | 2026-08-13 | Versão inicial documentada nesta data. | — |
| `1.1.0` | 2026-10-02 | Pedidos em análise exigem concessão e validade vazias e indicação de transferência igual a `false`. | Sim — registros que violem as novas regras são reprovados no teste de qualidade. |
| `1.1.1` | 2026-10-29 | Removida a regra que exigia `ativo_pesq_transferido = false` em pedidos em análise — a LPI permite licenciar e ceder pedido de patente (arts. 58 e 61), e a regra induzia a zerar transferências reais, subnotificando o PIPROTR. | Não — só afrouxa a validação. |
| `1.1.2` | 2026-12-23 | Mensagem da regra de `estrutura` reescrita; a consulta não mudou. | Não |

## YAML completo

```yaml
dataContractSpecification: "1.2.0"
id: "ativos_pesquisa"
info:
  title: "Ativos de Pesquisa"
  version: "1.1.2"
  status: "active"
  description: >
    Este contrato descreve o modelo de dados dos ativos de propriedade intelectual

servers:
  local:
    type: "local"
    description: "Datalake local do PNP:Coletor"
    path: "./storage/extracoes/ativos-de-pesquisa/{model}/*.parquet"
    format: "parquet"

models:
  ativos_pesquisa:
    type: table
    title: "Ativos de propriedade intelectual depositados e concedidos"
    description: >
      ativos_pesquisa é um dos conjuntos de dados necessários para cálculo dos
      indicadores de pesquisa e inovação da Rede Federal. Neste modelo há dados
      com dependências de outros conjuntos.
    meta:
      required: true
      disabled: false
    quality:
      - type: sql
        description: "As quantidades de contratos de transferência, licenciamento e cessão não podem ser negativas."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE total_transf_ativo_pesq < 0
             OR total_licenc_ativo_pesq < 0
             OR total_cessao_ativo_pesq < 0
        mustBe: 0
      - type: sql
        description: "O número do processo no órgão competente deve ser único e não vazio."
        query: >
          SELECT COUNT(*) FROM (
            SELECT id_ativo_pesq FROM ativos_pesquisa
            WHERE NULLIF(TRIM(num_inpi_ativo_pesq), '') IS NULL
            UNION ALL
            SELECT MIN(id_ativo_pesq) FROM ativos_pesquisa
            WHERE NULLIF(TRIM(num_inpi_ativo_pesq), '') IS NOT NULL
            GROUP BY UPPER(TRIM(num_inpi_ativo_pesq)) HAVING COUNT(*) > 1
          ) violacoes
        mustBe: 0
      - type: sql
        description: "A data de concessão não pode anteceder a data de depósito."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE data_concessao_ativo_pesq < data_deposito_ativo_pesq
        mustBe: 0
      - type: sql
        description: "Depósito, quando informado, não pode ser posterior ao ano de referência; concessão, quando informada, não pode ser futura."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE (
            data_deposito_ativo_pesq IS NOT NULL
            AND data_deposito_ativo_pesq > DATE '#ANO_REFERENCIA#-12-31'
          ) OR (
            data_concessao_ativo_pesq IS NOT NULL
            AND data_concessao_ativo_pesq > current_date
          )
        mustBe: 0
      - type: sql
        description: "Pedidos em análise devem ter a data da concessão e o prazo de validade vazios."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE sit_registro_ativo_pesq = 'Pedido em análise'
            AND (
              data_concessao_ativo_pesq IS NOT NULL
              OR validade_ativo_pesq IS NOT NULL
            )
        mustBe: 0
      - type: sql
        description: "Registro ativo deve ter data de concessão."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE sit_registro_ativo_pesq = 'Ativo' AND data_concessao_ativo_pesq IS NULL
        mustBe: 0
      - type: sql
        description: "Se o ativo foi transferido, o total de contratos de transferência, licenciamento e cessão, somados, não podem ser zero. Mesma coisa para ativos não transferidos."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE (
            ativo_pesq_transferido = TRUE
            AND total_transf_ativo_pesq + total_licenc_ativo_pesq + total_cessao_ativo_pesq = 0
          ) OR (
            ativo_pesq_transferido = FALSE
            AND total_transf_ativo_pesq + total_licenc_ativo_pesq + total_cessao_ativo_pesq > 0
          )
        mustBe: 0
      - type: sql
        description: "A estrutura vinculada ao ativo não pode ser titular e co-titular ao mesmo tempo."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE titular_inpi_ativo_pesq = TRUE AND cotitular_inpi_ativo_pesq = TRUE
        mustBe: 0
      - type: sql
        description: "O prazo de validade do registro, quando informado, deve ser maior que zero."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE validade_ativo_pesq <= 0
        mustBe: 0
      - type: sql
        description: "Todo ativo de pesquisa deve informar o código da estrutura."
        query: >
          SELECT COUNT(*) FROM ativos_pesquisa
          WHERE NULLIF(TRIM(estrutura), '') IS NULL
        mustBe: 0
    fields:
      id_ativo_pesq:
        type: integer
        title: "ID do ativo"
        primaryKey: true
        required: true
        description: "Identificador único para cada ativo de propriedade intelectual."

      num_inpi_ativo_pesq:
        type: string
        title: "Número do processo no órgão competente"
        required: true
        description: "Número do processo de registro do ativo junto ao órgão competente."

      tipo_ativo_pesq:
        type: string
        title: "Tipo de propriedade intelectual"
        required: true
        enum:
          - "Patente de Invenção"
          - "Patente de Modelo de Utilidade"
          - "Marca"
          - "Desenho Industrial"
          - "Cultivar"
          - "Topografia de Circuitos Integrados"
          - "Programa de Computador"
          - "Organismo Geneticamente Modificado"
        description: "Tipo de propriedade intelectual correspondente ao ativo."

      titular_inpi_ativo_pesq:
        type: boolean
        title: "É instituição titular do ativo no INPI?"
        required: false
        description: >
          A instituição que está informando o ativo registrou-se
          como titular junto ao INPI.

      cotitular_inpi_ativo_pesq:
        type: boolean
        title: "É instituição co-titular no INPI?"
        required: false
        description: >
          A instituição que está informando o ativo registrou-se
          como co-titular junto ao INPI.

      data_deposito_ativo_pesq:
        type: date
        title: "Data do depósito"
        required: false
        description: "Data em que a instituição depositou pedido de registro do ativo intelectual junto ao INPI."

      data_concessao_ativo_pesq:
        type: date
        title: "Data da concessão"
        required: false
        description: "Data em que o INPI concedeu o registro do ativo intelectual à instituição."

      validade_ativo_pesq:
        type: integer
        title: "Prazo de validade em anos"
        required: false
        description: "Prazo de validade do registro do ativo intelectual, em anos."

      sit_registro_ativo_pesq:
        type: string
        title: "Situação do registro de propriedade intelectual"
        required: true
        enum: ["Ativo", "Inativo", "Pedido em análise"]
        description: "Situação atual do registro de propriedade intelectual."

      ativo_pesq_transferido:
        type: boolean
        title: "O ativo foi transferido, licenciado e/ou cedido para outra instituição?"
        required: true
        description: "Indica se o ativo de propriedade intelectual foi transferido, licenciado e/ou cedido para outra instituição."

      total_transf_ativo_pesq:
        type: integer
        title: "Número total de contratos de transferência de tecnologia não patenteada, não patenteável e de know-how."
        required: true
        description: "Número total de contratos de transferência de tecnologia não patenteada, não patenteável e de know-how relacionados ao ativo."

      total_licenc_ativo_pesq:
        type: integer
        title: "Número total de contratos de licenciamento de propriedade industrial."
        required: true
        description: "Número total de contratos de licenciamento de propriedade industrial relacionados ao ativo."

      total_cessao_ativo_pesq:
        type: integer
        title: "Número total de contratos de cessão de propriedade industrial."
        required: true
        description: "Número total de contratos de cessão de propriedade industrial relacionados ao ativo."

      estrutura:
        type: string
        title: "Estrutura à qual vinculam-se os ativos"
        required: true
        description: >
          Formato: {codigo}. Código fornecido pelo Coletor PNP.
        referencia_pnp:
          recurso: campi
          tipo: codigo
          severidade: erro
    additionalFields: false
```

## Veja também

- [Conceito de Contrato de Dados]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/conceito)
- [Anatomia do YAML]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/anatomia_yaml)
- [Produção Intelectual]({{site.baseurl}}/documentacao/usuarios-especializados/contratos/producao_intelectual) — contrato vizinho, cobre a produção acadêmica e técnica (incluindo `PATENTE`, `MARCA` e `DESENHO-INDUSTRIAL` como classificação de produção)
