# SILVER — Métricas e regras de negócio por elemento da dashboard (v1)

> Complementa `silver_conhecimento_negocio.md`. Este arquivo define **o que cada elemento da dash é, qual métrica usa, de quais campos vem e quais regras valem**.
> Fonte única: `fato_funil` (view `cm3_ga4_events_funnel_pbi`, importada crua). Campos usados sem alias.
> Escopo v1: **Brasil + site** (`hostname = www.smartfit.com.br`).
> Os **DAX são esboços** para o dev validar e ajustar; a regra de negócio é o que vale. Pontos marcados **[DECISÃO ABERTA]** precisam de resposta da Laura antes de fechar.
> Os números de referência são de **novembro/2026 (grão mês)** e servem para conferir o modelo, não são metas.

---

## 1. Princípios de cálculo (valem para tudo)

1. **A unidade é usuário, nunca evento.** A tabela só tem `users` (usuários distintos por linha) e `sessions` (fora do escopo). Não existe contagem de eventos. "Visualizaram academia" = pessoas que viram pelo menos uma academia no período.
2. **Toda métrica é `SUM(users)` filtrado por `event_order`**, na granularidade ativa (dia, semana ou mês).
3. **Nunca somar `users` entre granularidades.** Em novembro, a soma dos dias deu +9% e a soma das semanas +21% sobre a linha de mês nas views.
4. **Toda taxa é quociente de duas somas de `users` na mesma granularidade.** Usar `DIVIDE`.
5. **Taxa em p.p. é diferença de taxas; contagem varia em %.** Variação de taxa = (taxa atual − taxa do período de comparação) × 100, em **p.p.**. Variação de volume = atual ÷ comparação − 1, em **%**.
6. **Campos crus, sem alias.** Colunas calculadas só as duas definidas no Silver (`event_end_date`, `journey_negocio`).
7. **Limitação conhecida:** a linha de uma etapa pode contar o mesmo usuário em mais de uma unidade ou canal quando o período é longo. Somar linhas pode superestimar um pouco os distintos reais. Isso **não foi medido** (precisa do GA4 bruto). Registrar, não corrigir.

---

## 2. Mapa de etapas

| `event_order` | `event_name` | Nome no mockup | Aparece na v1? |
|---|---|---|---|
| 1 | `01_view_item` | Visualizaram academia (topo) | Sim |
| 2 | `02_add_to_cart` | Adicionou ao carrinho | Sim |
| 3 | `03_begin_checkout` | Início do checkout | Sim |
| 4 | `04_add_person_info_1` | — | **Não** (fica na tabela; não é exibida) |
| 5 | `05_document_validation` | CPF validado | Sim |
| 6 | `06_add_person_info_2` | Dados pessoais = **Leads** | Sim |
| 7 | `07_add_payment_info` | Dados de pagamento | Sim |
| 8 | `08_purchase` | Compra | Sim |
| 9 | `09_purchase_confirmed` | — | Não na v1 (ver decisão 2) |

Etapa do mockup que **não existe** na tabela: `select_item`. Não entra.

**Leads = etapa 06**, porque o mockup mostra "Dados pessoais" logo depois de "CPF validado" e o rodapé define leads como o momento em que se captam os dados.

---

## 3. Medidas base (esboço DAX)

### 3.1 Data de corte
O dia mais recente sai ~3% incompleto em todas as etapas (a etapa 09 demora mais) e fecha em 24 a 48 horas. Além disso, a linha de semana e a de mês do período em andamento **já existem** na tabela, mas estão parciais.

```
Data Corte =
CALCULATE(MAX(fato_funil[event_date]), fato_funil[granularity] = "day", ALL(fato_funil)) - 1
```
- Só entram períodos **cujo fim (`event_end_date`) seja ≤ Data Corte**.
- O último dia disponível (D-1) aparece como **provisório**, quando o usuário o selecionar.
- Isso se apoia em **uma observação** (dias 13, 14 e 15/12). Tratar como regra provisória e revisar.

### 3.2 Usuários base (já respeita granularidade, período e corte)
```
Usuarios Base =
VAR g   = [Grao Ativo]                       -- lógica no Silver, seção 3.1
VAR ini = MIN(dim_Calendario[Data])
VAR fim = MIN(MAX(dim_Calendario[Data]), [Data Corte])
RETURN
CALCULATE(
    SUM(fato_funil[users]),
    fato_funil[granularity] = g,
    fato_funil[event_date] >= ini,
    fato_funil[event_end_date] <= fim
)
```
`[Grao Ativo]` e a regra de períodos inteiros dentro do filtro estão no Silver (granularidade automática: meses inteiros → linhas de mês; semanas segunda-a-domingo inteiras → linhas de semana; o resto → linhas de dia).

### 3.3 Usuários por etapa
```
U01 = CALCULATE([Usuarios Base], fato_funil[event_order] = 1)
U02 = CALCULATE([Usuarios Base], fato_funil[event_order] = 2)
U03 = CALCULATE([Usuarios Base], fato_funil[event_order] = 3)
U05 = CALCULATE([Usuarios Base], fato_funil[event_order] = 5)
U06 = CALCULATE([Usuarios Base], fato_funil[event_order] = 6)
U07 = CALCULATE([Usuarios Base], fato_funil[event_order] = 7)
U08 = CALCULATE([Usuarios Base], fato_funil[event_order] = 8)
```
Versões "com CPF validado" para os blocos de jornada (filtro `validate = true`):
```
U05v = CALCULATE([U05], fato_funil[validate] = "true")
U06v = CALCULATE([U06], fato_funil[validate] = "true")
U07v = CALCULATE([U07], fato_funil[validate] = "true")
U08v = CALCULATE([U08], fato_funil[validate] = "true")
```
(O valor de `validate` vem como texto `true`/`false` na tabela; o dev confirma o tipo real ao importar.)

### 3.4 Comparação (YoY e MoM)
- **YoY:** deslocar a janela em **−364 dias** (grão dia e semana) ou **−12 meses** (grão mês).
- **MoM:** `EDATE(..., -1)`.
- O período de comparação também respeita a granularidade ativa e o corte.
- Sem dados antes de 2025-01-01, então períodos de 2025 não têm YoY.
```
Desloca Janela AA (data) = IF([Grao Ativo] = "month", EDATE(data, -12), data - 364)
```

### 3.5 Avisos de filtro (n/d)
```
Tem Filtro Local     = ISFILTERED(fato_funil[location_acronym]) || ISFILTERED(fato_funil[location_state])
                       || ISFILTERED(fato_funil[location_city]) || ISFILTERED(fato_funil[location_tier])
                       || ISFILTERED(fato_funil[location_maturity]) || ISFILTERED(fato_funil[location_property])
Tem Filtro Jornada   = ISFILTERED(fato_funil[journey_negocio]) || ISFILTERED(fato_funil[pendencies]) || ISFILTERED(fato_funil[validate])
```
- Etapa 05 com `Tem Filtro Local` = **BLANK, exibido "n/d"** (não tem unidade).
- Etapas 01 a 03 com `Tem Filtro Jornada` = **n/d** (jornada só é confiável da 05 em diante).

---

## 4. Elementos da dashboard

### 4.1 KPIs do topo (5 cards)

Todos mostram YoY e MoM. Contagens variam em %, taxas em p.p.

| Card | O que é | Métrica | Observações |
|---|---|---|---|
| **Visualizaram academia** | Pessoas que viram pelo menos uma academia | `U01` | Com filtro de local, só conta as views com unidade (~30%). |
| **Compras online** | Pessoas que compraram no site | `U08` | **Não filtra `validate`.** É pessoa, não venda: quem compra duas vezes no dia conta uma. |
| **Conversão geral** | Dos que viram, quantos compraram | `DIVIDE(U08, U01)` | Não é coorte. Com filtro de local o denominador cai e a taxa sobe (dez/2026: 4,53% com unidade contra 1,32% geral). Mostrar aviso. |
| **CPF validado match TRUE** | Das validações de CPF, quantas deram match | `DIVIDE(U05v, U05)` | Etapa 05 não tem `validate` vazio. Com filtro de local: n/d. |
| **Compras novos × recompra** | Divisão das compras por jornada | `U08` por `journey_negocio` | Mostrar "Não identificado" (~2,5% das compras) ao lado, sem esconder. |

`journey_negocio`: `site` → Nova compra; `rebuy` e `fast-rebuy` → Recompra; vazio → Não identificado.

### 4.2 Funil geral (parte comum)

Etapas exibidas: **01 → 02 → 03 → 05**, depois ramifica em Nova compra e Recompra.

| Linha | Usuários | Conversão (etapa ÷ anterior) | Abandono |
|---|---|---|---|
| Visualizaram academia | `U01` | base | — |
| Carrinho | `U02` | `U02 ÷ U01` | 1 − conversão |
| Checkout | `U03` | `U03 ÷ U02` | 1 − conversão |
| CPF validado | `U05` | `U05 ÷ U03` | 1 − conversão |

- Barras da parte comum: proporcionais a `U01`.
- A etapa 04 **não é exibida**, então a anomalia "04 maior que 03" (todos os dias, em todos os canais) não aparece na tela. Fica registrada no Bronze.
- Conversão que sai de um "n/d": usar a última etapa disponível e rotular (proposta no Silver, seção de filtros).
- Volume aparece ao passar o mouse (tooltip), conforme o mockup.

### 4.3 Blocos de jornada: Nova compra e Recompra

Cada bloco filtra `journey_negocio` e **`validate = true`** (a base são os CPFs validados).

**Cabeçalho**
- **"X% dos CPFs validados":** `DIVIDE(U05v da jornada, U05v das duas jornadas)`. Também define a largura das barras do bloco.
- **Conversão da jornada:** `DIVIDE(U08v, U05v)`.
- **Seta em p.p.:** conversão da jornada atual − conversão da jornada no período de comparação (YoY ou MoM, conforme o seletor). **[DECISÃO ABERTA]** o print do mockup não mostra qual comparação alimenta essa seta.

**Linhas da tabela**

| Linha | Usuários | Conversão | Abandono |
|---|---|---|---|
| CPF validado | `U05v` | base | — |
| Dados pessoais | `U06v` | `U06v ÷ U05v` | 1 − conversão |
| Dados de pagamento | `U07v` | `U07v ÷ U06v` | 1 − conversão |
| Compra | `U08v` | `U08v ÷ U07v` | 1 − conversão |

**Leads captados em Dados pessoais** = `U06v` da jornada.

**Barra Digital / Física / Consolidada**
- **Digital** = `DIVIDE(U08v, U06v)` (compra ÷ leads). No mockup, 2.413 ÷ 4.888 = 49,4%.
- **Física** e **Consolidada** exigem o cruzamento por CPF com `cm2_purchases`. **Fora da v1** (decisão do head de dados em 16/12). Ocultar os dois, com a nota "compra física: v1.1". Não mostrar zero nem estimativa.

**Recompra: detalhe dos bloqueados**
- O (+) em "CPF validado" abre o detalhe: `U05v` com `pendencies = 'block'` e `pendencies = 'free'`.
- Os bloqueados ficam na base de CPF validado, mas **não avançam**: em novembro, 20.426 usuários bloqueados chegaram à etapa 05, nenhum à 06, 41 à 07 e 32 à 08. A regra do mockup (bloqueado para no CPF) está confirmada nos dados.

**Valores de referência (novembro/2026, grão mês, `validate = true`)**

| Jornada | 05 CPF validado | 06 Dados pessoais | 07 Pagamento | 08 Compra | Conversão da jornada |
|---|---|---|---|---|---|
| Nova compra (`site`) | 57.973 | 55.995 | 27.302 | 26.849 | ≈ 46,3% |
| Recompra (`rebuy`, livres + bloqueados) | 80.889 | 46.032 | 26.022 | 25.779 | ≈ 31,9% |
| Participação nos CPFs validados | Nova 41,8% · Recompra 58,2% | | | | |

A maior perda real é entre Dados pessoais e Pagamento na Nova compra (48,8% de conversão), e não entre CPF e Dados pessoais como no mockup fictício. Isso é característica dos dados, não erro.

**Compras dos blocos × "Compras online".** A soma de `U08v` das duas jornadas é **menor** que `U08`, porque `U08` inclui as compras sem jornada (~2,5%) e as com `validate = false` (poucas). A diferença é esperada. Mostrar a nota no rodapé.

### 4.4 Recompra bloqueada × livre

| Elemento | Métrica |
|---|---|
| Pizza | `U05v` com `journey_negocio = Recompra`, dividido em `pendencies = 'block'` e `'free'`; mostra o % de cada |
| Evolução | Mesma divisão ao longo do tempo, com **"Visualizar por"** (dia, semana, mês) |

Com filtro de local, a etapa 05 vira n/d e o elemento não é exibido (ou mostra aviso).

### 4.5 Evolução das taxas de conversão (5 gráficos de tendência)

- **Único lugar, junto com a evolução de bloqueados × livres, onde o "Visualizar por" vale.** Controle único e sincronizado.
- Cada gráfico mostra **duas linhas**: período selecionado e o mesmo período do ano anterior (−364 dias em dia e semana; −12 meses em mês).
- Eixo x: `event_date` das linhas do grão escolhido, só períodos até a data de corte.
- Semana parcial na borda do período: **[PROPOSTA]** usar a semana inteira que cruza o período, marcada com asterisco (*).
- Esboço do ano anterior:
```
Taxa AA =
VAR d   = MAX(fato_funil[event_date])
VAR dAA = IF([Grao Visualizar] = "month", EDATE(d, -12), d - 364)
RETURN CALCULATE([Taxa], ALL(fato_funil[event_date]), fato_funil[event_date] = dAA)
```

**[DECISÃO ABERTA] Os 5 gráficos.** Minha proposta, deduzida das colunas das tabelas e dos blocos de jornada (a confirmar contra o mockup):

| # | Taxa | Conta |
|---|---|---|
| 1 | Visualização → Leads | `U06 ÷ U01` |
| 2 | Leads → Compras | `U08 ÷ U06` |
| 3 | Visualização → Compras (conversão geral) | `U08 ÷ U01` |
| 4 | Conversão da jornada Nova compra | `U08v ÷ U05v`, `journey_negocio = Nova compra` |
| 5 | Conversão da jornada Recompra | `U08v ÷ U05v`, `journey_negocio = Recompra` |

### 4.6 Desempenho por maturidade e por unidade

Mesmas colunas nas duas tabelas. A de maturidade é expansível (maturidade → unidades). A de unidade tem alternância **Ano anterior / Mês anterior**.

| Coluna | Métrica |
|---|---|
| Visualizações | `U01` (só views com unidade) |
| Leads | `U06` |
| Compras | `U08` |
| Vis → Leads | `U06 ÷ U01` |
| Leads → Compras | `U08 ÷ U06` |
| Vis → Compras | `U08 ÷ U01` |
| Participação | **[DECISÃO ABERTA]** sugestão: compras do grupo ÷ compras totais |
| YoY / MoM | **[DECISÃO ABERTA]** variação % das compras ou p.p. das taxas |

Regras:
- **Chave da unidade = `location_acronym` (sigla).** `SBRSCISJS01` tem dois nomes na tabela; exibir sigla e nome, e nunca usar o nome como chave. ~1.100 unidades: tabela rolável com busca.
- **Linha "Sem unidade":** obrigatória. Concentra ~71% das views (e 100% das etapas 04 e 05). Sem ela, o total da tabela não fecha com o KPI.
- **As taxas que partem de Visualizações não são comparáveis** com as gerais (denominador só com ~30% das views). **Leads → Compras é a taxa comparável.** **[DECISÃO ABERTA]** manter Vis→Leads e Vis→Compras com nota "não comparável" ou ocultá-las.
- **Maturidade tem 6 valores** (Madura, Pré-Madura, Maturing, Ramp up, Cancelada, Pré-vendas), contra 3 no mockup. **[PROPOSTA]** mostrar todos como estão; opcionalmente excluir Cancelada e Pré-vendas. Tier `-` aparece como "Sem tier".
- Maturidade e tier vêm **da linha**, ou seja, valem no período daquela linha. Uma unidade pode mudar de grupo entre o período atual e o comparado (14 unidades mudaram de maturidade só em novembro).
- Etapas sem unidade (01 parcial, 04, 05) nunca entram em soma por unidade como se tivessem dono.

---

## 5. Matriz de filtros × elementos

| Filtro | KPIs | Funil geral | Blocos de jornada | Bloqueados × livres | Tendência | Tabelas |
|---|---|---|---|---|---|---|
| Período | Sim | Sim | Sim | Sim | Define a janela | Sim |
| Estado, Cidade, Unidade, Tier, Maturidade, Propriedade | Parcial: `U01` só com unidade; `U05v/U05` = n/d | Etapa 05 = n/d; etapa 01 só com unidade | Base (05) n/d; sem a base não há conversão da jornada | n/d | Taxas com 05 = n/d; as outras seguem | Aplica |
| Jornada | Só nos cards que dependem de 05+ | Etapas 01 a 03 = n/d | Aplica | Aplica (recompra) | Gráficos 4 e 5 | Aplica a partir da etapa 05 |
| Validate, Pendencies | Etapa 05 em diante | Etapa 05 em diante | Aplica | Aplica | Aplica | Etapa 05 em diante |
| País | Fixo Brasil | | | | | |

**Alternativa com filtro de local** para a conversão da jornada: `U08 ÷ U06` (compra ÷ leads), que mantém unidade. Rotular como "compra ÷ leads" para não confundir com compra ÷ CPF validado. Detalhe do tratamento no Silver principal.

**Aviso fixo na página** quando houver filtro de local: "etapas 04 e 05 sem unidade; topo = só views com unidade; taxas não comparáveis com a visão sem filtro".

---

## 6. Rodapé e textos explicativos (como no mockup)

- "Conversão = usuários da etapa ÷ etapa anterior; abandono = 1 − conversão (o volume aparece ao passar o mouse)."
- "Barras: no percurso comum, proporcionais às visualizações; nas jornadas, ao total de CPFs validados."
- "Leads = usuários na etapa Dados pessoais (`06_add_person_info_2`)."
- "Totais calculados por: mês / semana / dia" e "cobertura do período" (texto de cobertura definido no Silver, seção 3.1).
- "Dados até DD/MM (D-1 provisório)."
- Compra física: nota "disponível na v1.1".

---

## 7. Conferência: valores esperados no modelo (novembro/2026, grão mês, sem filtros)

| Etapa | Usuários |
|---|---|
| 01 | 3.057.194 |
| 02 | 504.836 |
| 03 | 234.310 |
| 04 | 246.050 |
| 05 | 156.310 |
| 06 | 102.265 |
| 07 | 54.773 |
| 08 | 54.060 |
| 09 | 51.714 |

Composição da etapa 05: site 75.420 + recompra 80.889 + fast-rebuy 1. Composição da etapa 08: site 26.940 + recompra 25.781 + sem jornada 1.339.

Se a medida `U08` do mês 2026-11-01 não der 54.060, ou a `U01` não der 3.057.194, o modelo está errado (granularidade, filtro de `granularity` ou duplicação), e o dev para e investiga antes de seguir.

---

## 8. Alertas de qualidade para registrar na dash ou na documentação

1. **Última data é provisória** (~3% abaixo no D-1).
2. **Semana e mês em andamento existem como linhas parciais** e não podem entrar.
3. **`cm3` captura menos que as vendas reais:** 97,5% das vendas web em 16 a 30/11 e 93,0% em 01 a 15/12 (comparação com `cm2_purchases`, `web` assumido como site). A queda não foi explicada. Não apresentar "Compras online" como número oficial de vendas; é "compras rastreadas no funil".
4. **12/12/2026 é um dia atípico** (250 mil views, 3.416 compras) e não foi investigado. Não tratar como erro.
5. **`fast-rebuy`** não apareceu na janela de 30 dias; mantido no mapeamento de Recompra por segurança.
6. **~73% das linhas têm `users = 0`**; a view já remove com `users > 0`.

---

## 9. Decisões abertas (consolidado)

1. **Os 5 gráficos de tendência** (seção 4.5).
2. **"Compras online" = etapa 08 ou 09?** Recomendação: **08** (fecha com o critério de aceite; a 09 demora mais a fechar).
3. **Seta em p.p. dos blocos de jornada:** YoY, MoM ou conforme o seletor.
4. **Participação** e **YoY/MoM** nas tabelas (seção 4.6).
5. **Colunas Vis→Leads e Vis→Compras nas tabelas por unidade:** manter com nota ou ocultar.
6. **Maturidade:** 6 valores como estão, ou excluir Cancelada e Pré-vendas.
7. **Semana parcial:** semana inteira que cruza o período, com asterisco.
8. **Corte de data da view no grão dia:** 2025-07-01 ou 2025-01-01, e confirmar a definição real da view criada.
9. **Aprovação** de quem valida o mockup para os cortes da v1 e para a limitação dos filtros de local.

---

## 10. Fora do escopo da v1 (não construir)

- **Compra física, Consolidada e Digital × Física** (cruzamento por CPF com `cm2_purchases`). Decisão do head de dados em 16/12.
- País (MX, CO), plano, dispositivo, navegador, promoção (não existem na tabela).
- `select_item` (não existe na tabela).
- Sessões e canal (`macro_growth`, `canal_agrupado`).
- Combinação de meses, semanas e dias no mesmo período (v1.1).
- Atribuição de unidade às etapas 01, 04 e 05 (depende da engenharia da `cm3`).
