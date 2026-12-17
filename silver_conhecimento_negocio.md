# SILVER — Base de conhecimento e contexto: Funil de Aquisição (Power BI v1)

> Camada silver = o que o dev precisa para construir: métricas, regras de negócio, o que mostrar e o que não mostrar, fora de escopo, critério de aceite e próximos passos.
> Detalhes e evidências estão em `bronze_contexto_completo.md`. Regras de trabalho em `AGENTS.md`.
> Status: **[CONFIRMADO]**, **[PROPOSTA]** (aguarda confirmação da Laura), **[PENDENTE]**.

---

## 1. Objetivo da v1

Dashboard Power BI do **funil de aquisição de usuários** do site (Brasil), igual ao mockup `smartfit-funil-aquisicao-v1.html`, usando a view `smart-mkt-prj.database_mkt.cm3_ga4_events_funnel_pbi`. Prazo total: 3 dias. Tudo que o mockup tem e a view não sustenta fica fora e entra no backlog (seção 5).

## 2. Modelo de dados

### 2.1 Tabelas
| Tabela | Origem | Observação |
|---|---|---|
| `fato_funil` | view `cm3_ga4_events_funnel_pbi`, importação **crua** | campos sem alias; só navegação no Power Query |
| `dim_Etapa` | tabela manual (Enter Data), **desconectada** | `event_order` 1–9 + nome exibido + ordem de exibição |
| `dim_Calendario` | gerada no modelo, **desconectada** | alimenta o seletor de período; não tem relacionamento com `fato_funil` |

- **Import mode.** Atualização agendada no serviço (a definir com a engenharia, ver seção 6).
- Sem tabela de dimensão de unidade na v1: atributos `location_*` vêm da própria linha da fato e são usados como segmentadores.

### 2.2 Colunas calculadas (DAX) na `fato_funil`
(Não criar no Power Query: ver Bronze, seção 8, erro de query folding.)

```
event_end_date =
SWITCH(
    fato_funil[granularity],
    "week",  fato_funil[event_date] + 6,
    "month", EOMONTH(fato_funil[event_date], 0),
    fato_funil[event_date]
)

journey_negocio =
SWITCH(
    fato_funil[journey],
    "site", "Nova compra",
    "rebuy", "Recompra",
    "fast-rebuy", "Recompra",
    "Não identificado"
)
```
`event_end_date` define se um período (dia/semana/mês) cabe inteiro no filtro de datas. Se `journey` for vazio, cai no valor padrão "Não identificado". Conferir o resultado ao criar.
Também sugerido: coluna "Sem tier" para `location_tier = "-"`.

## 3. Regras de cálculo

### 3.1 Granularidade automática (KPIs, funil, tabelas de unidade/maturidade)
Usuários únicos **não são aditivos** entre granularidades (somar dias dá +9% a +21% sobre o mês). Para cada período selecionado:
- Se o filtro é composto de **meses inteiros** → usar linhas `month`.
- Senão, se composto de **semanas inteiras (segunda a domingo)** → usar linhas `week`.
- Senão → usar linhas `day`.
- Só contam períodos **totalmente contidos** no filtro (`event_date >= início` e `event_end_date <= fim`).
- Exibir na página: **"totais calculados por: mês / semana / dia"** e a **cobertura** real (ex.: "cobertura: 02/11 a 29/11").
- Nunca somar linhas de granularidades diferentes na mesma medida.
- Combinação gulosa mês + semana + dia para intervalos mistos: **v1.1**, não entra na v1. [CONFIRMADO]

### 3.2 Comparações
- **YoY**: dia e semana deslocam **−364 dias** (mesmo dia da semana); mês desloca **−12 meses**.
- **MoM**: `EDATE(−1)` sobre o mesmo intervalo.
- Granularidade do período comparado = a mesma do período selecionado.
- A comparação do grão dia só existe se a view tiver dia no período anterior (ver Bronze 2.2, corte de data).

### 3.3 Etapas (de `dim_Etapa`) e medidas
Medida base: `SUM(users)` filtrada por `event_order` e pelo período/granularidade da regra 3.1. Medidas via `SWITCH` sobre a etapa selecionada na `dim_Etapa` desconectada.

| Etapa no mockup | `event_order` | Evento | Status |
|---|---|---|---|
| Visualizaram academia (`view_gym`) | 1 | `01_view_item` | [PROPOSTA] |
| `select_item` | — | não existe | fora da v1 |
| `add_to_cart` | 2 | `02_add_to_cart` | [CONFIRMADO] |
| `begin_checkout` | 3 | `03_begin_checkout` | [CONFIRMADO] |
| `document_validation` | 5 | `05_document_validation` | [CONFIRMADO] |
| Leads / `add_personal_info` | 6 | `06_add_person_info_2` | [PROPOSTA] |
| `add_payment_info` | 7 | `07_add_payment_info` | [CONFIRMADO] |
| `purchase` | 8 | `08_purchase` | [CONFIRMADO] |
| (não usar no mockup) | 4 e 9 | `04_add_person_info_1`, `09_purchase_confirmed` | fora da v1 |

Definições:
- **Conversão entre etapas** = usuários da etapa ÷ usuários da etapa anterior (anterior = a etapa anterior **disponível**).
- **Abandono** = etapa anterior − etapa atual (volume) e 1 − conversão (%).
- **Conversão por jornada** = `08_purchase` ÷ `05_document_validation` da jornada, com `validate = true`.
- **Conversão geral** = `08_purchase` (nova + recompra) ÷ `01_view_item`. Compras sem jornada ("Não identificado", ~2,5%) ficam **fora** do cartão de conversão geral e o total aparece ao lado como nota.
- **Leads** = usuários em `06_add_person_info_2`.
- **Compras online** = usuários em `08_purchase`. Novos × recompra = por `journey_negocio`.

### 3.4 Filtros e disponibilidade de etapas
- **Unidade/estado/cidade/tier/maturidade/propriedade**: `05_document_validation` e `04` não têm unidade; ao filtrar por unidade a etapa 05 fica **"n/d"** e as taxas partem da primeira etapa disponível. O topo (view) passa a ser só as views com unidade (~31% do total).
- **Jornada, validate, pendencies**: valem **só da etapa 05 em diante**; etapas 01–03 ignoram esses filtros (`REMOVEFILTERS`/`ALL` nas medidas dessas etapas) e se exibem como "n/d" quando o filtro de jornada está ativo.
- **Da etapa 05 em diante** aplicar `validate = true` (CPF com match) nas medidas de funil por jornada.
- **Bloqueados × livres** (recompra): `pendencies` = `block` / `free` na etapa 05, jornada Recompra. Bloqueados contam em `document_validation` e aparecem como abandono na etapa seguinte.
- **Hostname**: atributo disponível (hoje só `www.smartfit.com.br`). Pode ser segmentador oculto/fixo.
- **País**: fixo **Brasil** (a tabela só tem BR).

## 4. O que mostrar e o que não mostrar na v1

### 4.1 MOSTRAR
**Segmentadores:** Período (calendário desconectado), Estado, Cidade, Unidade, Tier (com "Sem tier"), Maturidade (6 valores, [PROPOSTA]), Propriedade (Própria/Franquia, útil e disponível), Jornada (Nova compra / Recompra / Não identificado).

**Página Funil**
- 5 KPIs com YoY e MoM: Visualizaram academia · Compras online · Conversão geral · CPF validado (match TRUE) · Compras novos × recompra.
- Funil: view → add_to_cart → begin_checkout → document_validation → bifurca Nova compra / Recompra → Dados pessoais (leads) → Dados de pagamento → Compra. Conversão e abandono entre etapas, por jornada.
- Recompra: pizza **bloqueado × livre** + **evolução** bloqueado × livre (com "Visualizar por").
- Rótulo "totais calculados por: …" e cobertura do período.

**Tendência histórica (único lugar com "Visualizar por" dia/semana/mês):** Evolução das taxas de conversão (5 gráficos), período selecionado × mesmo período do ano anterior. Semana parcial nas bordas: ver [PROPOSTA] 14 no Bronze (semana inteira que cruza o período, com asterisco).

**Desempenho por maturidade** (expansível): Visualizações, Leads, Compras, taxas Vis→Leads, Leads→Compras, Vis→Compras, participação, YoY, MoM.

**Desempenho por unidade**: sigla (crua) + nome, mesmas métricas, alternância Ano anterior / Mês anterior. ~1.100 unidades: tabela rolável com busca.

### 4.2 NÃO MOSTRAR (fora da v1)
- Compra física, conversão consolidada, barras digital × física × consolidada (decisão com head de dados, 16/12/2026).
- `select_item`.
- Filtros País (exibir só como fixo Brasil), Plano, Dispositivo, Navegador, Promoção.
- Sessões, canal (`macro_growth`, `canal_agrupado`), `customer`, `banned`.
- Etapas `04_add_person_info_1` e `09_purchase_confirmed`.
- Qualquer coluna de pessoa (CPF, e-mail, telefone): **não existe e não deve ser trazida**.
- Dados fictícios do mockup (dispositivo/navegador/promoção simulados, unidades MX/CO).

Onde o mockup exibe algo fora da v1, **remover o visual**, não deixar placeholder com número inventado. Se for útil, mostrar um aviso discreto "em breve".

## 5. Fora de escopo / backlog
| Item | Por quê | Depende de |
|---|---|---|
| Compra física que começou no digital; conversão consolidada | `cm3` não tem chave de pessoa; precisa cruzar por CPF com `cm2_purchases` | decisão do head de dados (adiado); dado por usuário |
| Plano, dispositivo, navegador, promoção | não existem na tabela | engenharia/upstream |
| País (MX, CO) | tabela só BR | expansão da tabela |
| `select_item` | não existe na tabela | upstream |
| Combinação gulosa mês+semana+dia | complexidade | v1.1 |
| Dimensão de unidade com atributos atuais | atributos variam no tempo | v1.1 |
| Sessões e canal | mockup v1 não usa | v2 |

## 6. Critérios de aceite da v1

**Dados / modelo**
1. Importação crua de `cm3_ga4_events_funnel_pbi` concluída sem erro de conversão.
2. **Cartão de reconciliação** (mês 2026-11-01, `granularity = month`, soma de `users`): etapa 8 = **54.060**; etapa 1 = **3.057.194**; etapa 5 = **156.310**.
3. Funil por jornada (nov/2026), `validate=true`: nova compra 57.973 → 55.995 → 27.302 → 26.849 (etapas 05→08); recompra livre 60.463 → 46.032 → 25.981 → 25.747; recompra bloqueada na 05: 20.426.
4. Compras sem jornada = **1.339** em nov/2026, exibidas como nota ao lado da conversão geral.
5. Para um período de mês inteiro, o dashboard usa linhas `month` e mostra "totais calculados por: mês"; para semanas inteiras, `week`; senão `day`.
6. Nenhuma medida soma linhas de granularidades diferentes.

**Comportamento**
7. Selecionar unidade/estado: etapa 05 vira "n/d" e as taxas partem da primeira etapa disponível.
8. Selecionar jornada: etapas 01–03 aparecem "n/d" e o funil parte da 05.
9. "Visualizar por" só afeta gráficos de tendência histórica.
10. YoY = −364 dias (dia/semana) e −12 meses (mês); MoM = −1 mês.

**Entrega**
11. Visuais, ordem e rótulos iguais ao mockup, exceto itens da seção 4.2.
12. Tempo de abertura e de interação aceitáveis; atualização completa conhecida e documentada (custo ~US$ 0,08 por leitura da view).
13. Publicado no workspace combinado, com atualização agendada e documentação de handoff.

## 7. Próximos passos (3 dias)
**Dia 1 — base**
1. Confirmar a definição da view no BigQuery (corte de data, `hostname`).
2. Concluir a importação crua e rodar o teste do cartão (critério 2). **Parar e avisar a Laura se não bater.**
3. Criar `dim_Etapa`, `dim_Calendario`, colunas calculadas (2.2).
4. Prova de conceito: funil + um cartão com números reconciliados.

**Dia 2 — construção**
5. Medidas: granularidade automática, YoY/MoM, taxas, abandono, conversão por jornada.
6. Páginas: Funil (KPIs, funil, bloqueados × livres), tendência histórica, maturidade, unidade.
7. Regras de "n/d" por filtro (seção 3.4).

**Dia 3 — fechamento**
8. Reconciliação final contra o BigQuery (critérios 2–4) e performance.
9. Publicação, atualização agendada, documentação de handoff.
10. Registrar backlog v1.1 (seção 5).

**Decisões que a Laura ainda precisa fechar (se o dev encontrar impacto, perguntar):**
topo do funil = `01_view_item`; Leads = 06 (vs. 04); agrupamento de maturidade; desvio de semana parcial; corte de data do grão dia; aval de quem aprova o mockup para os cortes.
