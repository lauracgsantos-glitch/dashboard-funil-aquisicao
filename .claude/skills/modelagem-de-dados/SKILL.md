---
name: modelagem-de-dados
description: Regras e padrões de modelagem do modelo semântico PBIP do Funil de Aquisição v1 (tabelas, Power Query cru, colunas calculadas, tabelas desconectadas, tabela de medidas, edição de TMDL). Use ao criar ou alterar tabelas, colunas, relacionamentos, partições/Power Query ou propriedades do modelo em "dashboard funil de aquisição v1.SemanticModel".
---

# Modelagem de dados — Funil de Aquisição v1 (PBIP / TMDL)

Leia antes: `AGENTS.md` (regras invioláveis) e `Silver/silver_conhecimento_negocio.md` seção 2. Bus matrix na skill `bus-matrix`.

## 1. Desenho do modelo

```
dim_Calendario (desconectada) ─┐
                               ├─ medidas (filtragem por DAX) ─► fato_funil (view crua)
dim_Etapa      (desconectada) ─┘
_Medidas (tabela só de medidas)
```

- **Import mode.** Sem DirectQuery.
- **Sem relacionamentos** entre `dim_Calendario`/`dim_Etapa` e `fato_funil` (`relationships.tmdl` não deve ganhar relações para essas tabelas). Motivo: usuários únicos não são aditivos; a medida escolhe a granularidade (Silver 3.1).
- Sem dimensão de unidade na v1: segmentadores usam `fato_funil[location_*]` direto.

## 2. `fato_funil` — importação crua

Power Query **apenas navegação** (AGENTS.md, regras 4–6):

```m
let
    Source = GoogleBigQuery.Database(),
    Projeto = Source{[Name = "smart-mkt-prj"]}[Data],
    Dataset = Projeto{[Name = "database_mkt", Kind = "Schema"]}[Data],
    View = Dataset{[Name = "cm3_ga4_events_funnel_pbi", Kind = "View"]}[Data]
in
    View
```

Proibido nessa consulta: `Table.AddColumn`, `Date.AddDays`, `Date.EndOfMonth`, `if/else` de datas, renomear colunas, consulta de staging/referência (cada leitura ≈ 12 GB ≈ US$ 0,08). Erro histórico: *"No matching signature for operator CASE … DATE, TIMESTAMP"*.

Colunas da fonte (inglês, sem alias): `event_date`, `granularity`, `hostname`, `location_acronym`, `location_name`, `location_city`, `location_state`, `location_tier`, `location_maturity`, `location_property`, `journey`, `validate` (string `"true"`/`"false"`/vazio), `pendencies`, `event_order`, `users`.

### Colunas calculadas (DAX, Silver 2.2)

```dax
event_end_date =
SWITCH (
    fato_funil[granularity],
    "week",  fato_funil[event_date] + 6,
    "month", EOMONTH ( fato_funil[event_date], 0 ),
    fato_funil[event_date]
)

journey_negocio =
SWITCH (
    fato_funil[journey],
    "site", "Nova compra",
    "rebuy", "Recompra",
    "fast-rebuy", "Recompra",
    "Não identificado"
)
```

Sugestão (Silver): `tier_negocio = IF ( fato_funil[location_tier] = "-", "Sem tier", fato_funil[location_tier] )`. Confirme o nome com a Laura antes de criar.

Propriedades recomendadas na fato:
- `users`: `summarizeBy: none` (força uso de medidas); ocultar.
- `event_date`/`event_end_date`: formato `dd/MM/yyyy`.
- Ocultar colunas técnicas não usadas em segmentadores (`event_order`, `validate`, `pendencies`, `hostname`) se não forem filtro na página.
- `discourageImplicitMeasures` no modelo, se a Laura concordar.

## 3. `dim_Etapa` (manual, desconectada)

Só as etapas da v1. Pode ser Enter Data (como diz o Silver) ou tabela calculada equivalente:

```dax
dim_Etapa =
DATATABLE (
    "event_order", INTEGER,
    "Etapa", STRING,
    "Evento", STRING,
    "Ordem Exibicao", INTEGER,
    {
        { 1, "Visualizaram academia", "01_view_item", 1 },        -- [PROPOSTA]
        { 2, "Adicionaram ao carrinho", "02_add_to_cart", 2 },
        { 3, "Iniciaram checkout", "03_begin_checkout", 3 },
        { 5, "Validação de documento", "05_document_validation", 4 },
        { 6, "Dados pessoais (leads)", "06_add_person_info_2", 5 }, -- [PROPOSTA]
        { 7, "Dados de pagamento", "07_add_payment_info", 6 },
        { 8, "Compra", "08_purchase", 7 }
    }
)
```

- `Etapa` ordenada por `Ordem Exibicao` (`sortByColumn`).
- Rótulos finais devem seguir o mockup; confira o texto exato no HTML antes de fixar.
- Etapas 04 e 09 **não entram**.

## 4. `dim_Calendario`

Ver skill `tabela-calendario`.

## 5. Tabela de medidas

- Tabela `_Medidas` (sem colunas visíveis) com `displayFolder`: `KPIs`, `Funil`, `Taxas`, `Comparações` (+ `Rótulos` e `Validação` se necessário).
- Padrões DAX na skill `medidas-dax`.

## 6. Higiene do modelo

- Desligar **Data/hora automática** (as tabelas `LocalDateTable_*` e `DateTableTemplate_*` em `definition/tables` vêm dela). Remova-as só depois de desligar a opção e com o aval da Laura.
- Sem PII: nenhuma coluna de pessoa entra no modelo.
- Não renomear colunas da fonte. Medidas/colunas novas seguem nomenclatura do Silver.

## 7. Editando TMDL no PBIP

- Arquivos em `dashboard funil de aquisição v1.SemanticModel/definition/`; uma tabela por arquivo em `tables/`.
- Indentação com **tabs**; propriedades (`dataType`, `formatString`, `displayFolder`, `sortByColumn`, `isHidden`) um nível abaixo do objeto.
- Expressões DAX de várias linhas ficam indentadas abaixo de `measure Nome =` / `column Nome =`.
- Não editar `lineageTag` existentes; para objetos novos, deixe o Power BI gerar ao abrir ou use um GUID novo.
- Depois de editar, a Laura precisa abrir o `.pbip` no Power BI Desktop para validar. **Não diga que funcionou sem essa confirmação.**
- Evite atualizar o modelo inteiro à toa (custo da view). Tabelas calculadas (`dim_*`) recalculam sem ler o BigQuery quando se atualiza só elas.

## 8. Checklist ao alterar o modelo

1. Alguma regra do AGENTS.md foi tocada (Power Query, alias, PII, relacionamento)? Se sim, pare.
2. Teste de reconciliação (mês 2026-11-01, `month`): etapa 8 = 54.060; etapa 1 = 3.057.194; etapa 5 = 156.310.
3. Resuma o que mudou, como foi validado e o que a Laura precisa decidir.
