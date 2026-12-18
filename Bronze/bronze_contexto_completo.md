BRONZE — Contexto completo: Dashboard de Funil de Aquisição (Power BI, v1)

Camada bronze = registro bruto e completo do que foi levantado, decidido e verificado até 16/12/2026. A versão destilada (métricas, regras, escopo, aceite) está em ../Silver/silver_conhecimento_negocio.md. As regras de trabalho do dev estão em ../AGENTS.md.

Legenda de status usada nos três arquivos:

[CONFIRMADO] decidido pela Laura ou verificado em dado real.
[PROPOSTA] sugerido, ainda sem confirmação explícita da Laura.
[PENDENTE] em aberto, precisa de decisão ou de verificação.
1. Quem e o quê
Responsável: Laura, Senior BI Analyst, Growth Analytics, Smart Fit Brasil. Aprova métricas e escopo. Idioma de trabalho: português.
Objetivo: lançar a v1 do dashboard Power BI "Funil de Aquisição" (escopo global, hoje só Brasil e site), igual ao mockup, no prazo de 3 dias (a partir de 16/12/2026).
Princípio: não gastar tempo com o que não afeta o lançamento da v1. O que o mockup tem e a tabela não sustenta fica fora da v1 e vai para o backlog.
Mockup de referência: HTML smartfit-funil-aquisicao-v1.html (dados fictícios, 22 unidades BR/MX/CO, dados diários ago–nov/2026 e mesmo período de 2025). O arquivo está em Bronze/smartfit-funil-aquisicao-v1.html (liberado para uso pela Laura em 17/12/2026; antes não acompanhava o pacote). A descrição da seção 4 deste arquivo e as seções 3 e 4 do Silver são a referência de layout e de regra. Se faltar detalhe visual (cores, posição, tipo exato de gráfico), o dev deve perguntar à Laura, não supor. Todos os números do mockup eram fictícios.
2. Fonte de dados
2.1 Tabela de origem (BigQuery) [CONFIRMADO]

smart-mkt-prj.google_analytics_datalake.cm3_ga4_events_funnel

103.170.699 linhas, 19,4 GB, particionada por dia em event_date, clusterizada por hostname e location_acronym.
Formato longo: uma linha por combinação de data × granularidade × unidade × parâmetros do cliente × evento.
Schema:
Campo	Tipo	Observação
event_date	DATE	início do período: dia = o dia; semana = segunda-feira; mês = dia 1
granularity	STRING	valores em minúsculas: day, week, month
hostname	STRING	hoje só www.smartfit.com.br
location_acronym	STRING	sigla da unidade (longa, ex.: SBRRJCMAD02); NULL em parte das linhas (ver 3.3)
location_name, location_city, location_state	STRING	nome, cidade, estado da unidade
location_tier	STRING	T1..T21 e - (sem tier)
location_maturity	STRING	ver 3.5
location_property	STRING	Própria / Franquia
customer	STRING	new/return/NULL (redundante com journey; não usar)
journey	STRING	site, rebuy, fast-rebuy, NULL
banned	BOOL	não usado pelo mockup
pendencies	STRING	free, block, NULL
validate	STRING/BOOL	true, false, NULL (match de CPF)
macro_growth, canal_agrupado	STRING	canal; fora da v1
sessions	INT	fora da v1 (o mockup não usa sessões)
users	INT	usuários únicos (métrica usada)
event_name	STRING	nome do evento
event_order	INT	1 a 9

Eventos (9): 01_view_item, 02_add_to_cart, 03_begin_checkout, 04_add_person_info_1, 05_document_validation, 06_add_person_info_2, 07_add_payment_info, 08_purchase, 09_purchase_confirmed. A tabela é densa: toda combinação tem os 9 eventos, muitos com zero.

2.2 View para o Power BI [CONFIRMADO que foi criada pela Laura; definição exata a conferir]

smart-mkt-prj.database_mkt.cm3_ga4_events_funnel_pbi (mesmo dataset da view do Dashboard Global).

Definição proposta e aprovada para criação (a Laura a criou; confirmar no BigQuery se o corte de data é o mesmo):

sql
CREATE OR REPLACE VIEW `smart-mkt-prj.database_mkt.cm3_ga4_events_funnel_pbi` AS
SELECT
  event_date, granularity, hostname,
  location_acronym, location_name, location_city, location_state,
  location_tier, location_maturity, location_property,
  journey, validate, pendencies, event_order,
  SUM(users) AS users
FROM `smart-mkt-prj.google_analytics_datalake.cm3_ga4_events_funnel`
WHERE (granularity <> 'day' OR event_date >= '2025-07-01')
  AND users > 0
GROUP BY ALL
Campos crus, sem alias (único alias: SUM(users) AS users). Pedido explícito da Laura.
Tira sessions, customer, banned, macro_growth, canal_agrupado. Mantém hostname, sem filtrar por ele.
Corte de dia em 2025-07-01 foi escolha do assistente, não regra de negócio. Efeito: períodos de dias avulsos antes de jul/2026 ficam sem comparação com o ano anterior (semana e mês existem desde 2025-01). Alternativa recomendada: trazer desde 2025-01-01 (estimativa, não medida: ~5 M de linhas a mais). [PENDENTE] confirmar qual corte está na view real.
Custo: cada leitura da view escaneia ~12,1 GB (~US$ 0,08).
2.3 Disponibilidade temporal (conferido em nov/2026) [CONFIRMADO]
day: 2025-01-01 até 2026-12-15 na tabela de origem (a view pode cortar o início).
week: segundas-feiras de 2024-12-30 até 2026-12-14.
month: dia 1, até 2026-12-01.
3. Fatos verificados em dado real (mês 2026-11-01, granularidade month)
3.1 Usuários únicos por etapa (soma de todas as linhas do mês)
Etapa	Usuários
01_view_item	3.057.194
02_add_to_cart	504.836
03_begin_checkout	234.310
04_add_person_info_1	246.050
05_document_validation	156.310
06_add_person_info_2	102.265
07_add_payment_info	54.773
08_purchase	54.060
09_purchase_confirmed	51.714
04 > 03 (não é estritamente sequencial). 06 é monótona depois de 05.
3.2 Usuários únicos NÃO se somam entre granularidades

Soma de novembro por granularidade difere: visualizações mês 3.057.194 · soma dos dias 3.331.788 (+9%) · soma das semanas 3.710.835 (+21%); compras mês 54.060 · dias 55.733 (+3%) · semanas 60.994 (+13%). Consequência: nunca somar linhas de granularidades diferentes, e usar a granularidade que melhor cobre o período (ver Silver, seção "granularidade automática").

3.3 Atribuição de unidade (location_acronym NULL)

Mês 2026-11-01:

Etapas 04 e 05: 100% das linhas sem unidade (246.050 e 156.310).
Etapa 01 (views): 69% sem unidade (2.102.099 sem vs. 955.095 com).
Etapas 02, 03, 06, 07, 08, 09: ~100% com unidade (ex.: carrinho 504.304 com vs. 532 sem; compra 54.052 vs. 8).
Não há linhas de total/rollup: as linhas sem unidade são parte do total, não duplicam.
Reconfirmado em 17/12/2026 (grão day, 01 a 15/12/2026, soma dos dias, não é distinto no período): location_state é NULL exatamente quando location_acronym é NULL (mesmos números em todas as etapas). Sem unidade/estado: etapa 01 = 1.266.446 de 1.785.050 (71%); etapa 04 = 102.611 de 102.611 (100%); etapa 05 = 65.567 de 65.567 (100%); etapa 02 = 231 de 244.595; etapa 07 = 28 de 23.589; etapa 08 = 2 de 23.494; etapas 03, 06 e 09 ≈ 0. A causa (por que esses eventos chegam sem unidade) é hipótese: o evento ocorre antes da escolha da unidade ou sem esse parâmetro; confirmar com a engenharia que mantém a cm3. Não é erro do Power BI e não deve ser "corrigido" no modelo.
Efeito no funil (dez/2026, soma dos dias): conversão geral compra ÷ view = 1,32% com todas as views (23.494 ÷ 1.785.050) e 4,53% só com views com unidade (23.492 ÷ 518.604). Carrinho ÷ view = 13,7% (todas) vs. 47% (só com unidade): a população com unidade é outra, mais próxima da compra; taxas com filtro de unidade não são comparáveis com as sem filtro.
Consequência: filtro de unidade/estado/cidade/tier/maturidade/propriedade zera as etapas 04 e 05 (aparecem como "n/d") e reduz o topo (view) a ~31%.
Conversão geral (compra ÷ view): com todas as views 1,77%; só views com unidade (compra 54.052 ÷ 955.095) 5,66%.
3.4 Funil por jornada (teste de aceitação executado, nov/2026) [CONFIRMADO]

Usuários, etapas 05–08:

Jornada · validate · pendencies	05	06	07	08
site · true · free (nova compra, CPF ok)	57.973	55.995	27.302	26.849
site · false · (null/block/free somados)	17.447	213	89	86
site · null	0	21	5	5
rebuy · true · free	60.463	46.032	25.981	25.747
rebuy · true · block	20.426	0	41	32
rebuy · false/null (resíduo)	0	3	2	2
fast-rebuy · true · free	1	1	0	0
journey NULL	0	0	1.353	1.339

Totais conferem: etapa 05 = 156.310 (site 75.420 + rebuy 80.889 + fast-rebuy 1); compras = 54.060 (site 26.940 + rebuy 25.781 + sem jornada 1.339).

Em cada jornada nenhuma etapa passa da anterior (exceto 32 compras de bloqueados, <0,1%, tratar como ruído).
pendencies = block só existe em recompra e para de fluir após a etapa 05: bate com a regra do mockup (bloqueado conta em document_validation e aparece como abandono na etapa seguinte).
Conversão por jornada (compra ÷ validação de documento): nova compra ≈ 46% (26.849 ÷ 57.973, só validate=true); recompra ≈ 32% (25.779 ÷ 80.889, livres + bloqueados).
1.339 compras (2,5%) não têm jornada identificada (journey NULL).
17.447 usuários de site com validate=false na etapa 05 e só 86 compram: o mockup define validação como "CPF com match = TRUE", portanto filtrar validate = true da etapa 05 em diante.
3.5 Atributos de unidade (nov/2026)
~1.124 unidades, 27 estados; sem nome/cidade/estado nulos.
Tier: T1..T21 e - (40 unidades → rotular "Sem tier").
Maturidade (6 valores, o mockup tem 3): Madura 676, Pré-Madura 219, Maturing 123, Ramp up 44, Cancelada 31, Pré-vendas 31.
Propriedade: Própria 820 / Franquia 304.
Atributos variam no tempo: 14 unidades mudaram de maturidade e 2 de tier dentro de novembro. Na v1 usar o atributo como vem em cada linha.
Siglas reais são longas (ex.: SBRRJCMAD02); o mockup usa siglas curtas fictícias.
4. Mockup — o que ele tem

Filtros: Período, País, Estado, Cidade, Unidade, Tier, Plano, Dispositivo, Navegador, Maturidade, Promoção, Jornada.

KPIs (com comparação YoY e MoM): Visualizaram academia · Compras online · Conversão geral · CPF validado (match TRUE) · Compras novos × recompra.

Funil: view_gym → select_item → add_to_cart → begin_checkout → document_validation, depois bifurca em Nova compra e Recompra (CPF validado → Dados pessoais → Dados de pagamento → Compra), com barras de leads digital × física × consolidada.

Recompra: pizza CPF validado bloqueado × livre + evolução (diária/semanal/mensal).

Evolução das taxas de conversão: 5 gráficos, período selecionado × mesmo período do ano anterior (deslocamento de 364 dias), com semanas parciais nas bordas marcadas com asterisco (*).

Desempenho por maturidade (expansível): Visualizações, Leads, Compras, taxas Vis→Leads, Leads→Compras, Vis→Compras, participação, YoY, MoM.

Desempenho por unidade: sigla, nome, alternância de comparação (Ano anterior / Mês anterior).

Definições do mockup (negócio):

Conversão entre etapas = usuários da etapa ÷ usuários da etapa anterior. Abandono = etapa anterior − etapa atual (volume) e 1 − conversão (%).
Conversão por jornada = purchase ÷ document_validation da jornada.
Conversão geral = purchase (nova + recompra) ÷ view_gym.
Leads = add_personal_info ("é o momento em que captamos a informação do cliente").
Filtros que mudam o início do funil: plano só existe a partir de add_to_cart; jornada só a partir de document_validation; etapas anteriores aparecem "n/d" e as taxas partem da primeira etapa disponível.
Maturidade: classes Ramp-up, Em maturação, Madura são provisórias no mockup.
5. Rastreabilidade: mockup × tabela
Elemento do mockup	Origem na view	Situação
Período, YoY, MoM	event_date + granularity	Ok
Estado, Cidade, Unidade, Tier, Maturidade	location_*	Ok (maturidade tem 6 valores)
Jornada	journey	Ok (mapear no Power BI)
País	—	Fora da v1 (fixo Brasil)
Plano, Dispositivo, Navegador, Promoção	—	Fora da v1
Visualizaram academia	01_view_item	Parcial (31% das views têm unidade)
select_item	—	Fora da v1
Carrinho, checkout, pagamento, compra	etapas 02, 03, 07, 08	Ok
CPF validado	etapa 05 + validate	Ok (etapa 05 não tem unidade)
Dados pessoais / Leads	06_add_person_info_2	Ok (proposta, ver 7)
Nova compra × Recompra	journey a partir da etapa 05	Ok
Bloqueados × livres	pendencies na etapa 05	Ok
Desempenho por maturidade / unidade	location_* + etapas 01, 06, 08	Ok
Compra física, conversão consolidada, digital × físico	—	Fora da v1 (decisão com o head de dados, 16/12)
Taxas e evolução (dia/semana/mês)	granularity	Ok, com desvio de semanas parciais
6. Decisões tomadas (log)
[CONFIRMADO] Tabela de origem: cm3_ga4_events_funnel. Só BR e site por ora.
[CONFIRMADO] Import mode no Power BI (não DirectQuery), para controlar custo do BigQuery.
[CONFIRMADO] Uma view no database_mkt (sem tabela de dimensão separada), campos crus, sem alias, tratamentos no Power BI.
[CONFIRMADO] Importação crua no Power Query (só navegação até a view). Colunas derivadas vão para o modelo (DAX), ver item 9.
[CONFIRMADO] Uma única consulta (fato_funil), sem consulta intermediária de staging.
[CONFIRMADO] "Visualizar por" (dia/semana/mês) vale só para os gráficos de tendência histórica: Evolução das taxas de conversão e Evolução bloqueados × livres. Um controle único e sincronizado.
[CONFIRMADO] Filtro de período vale para a página inteira. KPIs, funil e tabelas de unidade usam granularidade automática (Silver, seção 2).
[CONFIRMADO] Compra física que começou no digital (cruzamento por CPF com cm2_purchases) não entra agora: sai da v1 junto com conversão consolidada e digital × físico. Decisão com o head de dados em 16/12/2026.
[CONFIRMADO] Mapeamento de jornada no Power BI: site → "Nova compra"; rebuy e fast-rebuy → "Recompra"; NULL → "Não identificado".
[CONFIRMADO] Da etapa 05 em diante, filtrar validate = true; etapas anteriores ignoram os filtros de jornada, validate e pendencies.
[PROPOSTA] Topo do funil = 01_view_item (rótulo "Visualizaram academia"). Falta confirmar (impacta a conversão geral: 5,66% com unidade vs. 1,77% sem).
[PROPOSTA] Leads = 06_add_person_info_2 (tem unidade). 04_add_person_info_1 não tem unidade e é maior que o checkout.
[PROPOSTA] Maturidade: exibir os 6 valores como estão, opcionalmente excluindo Cancelada e Pré-vendas.
[PROPOSTA] Semanas parciais do mockup: usar a semana inteira que cruza o período, marcada com asterisco, avisando que inclui dias fora do período. É um desvio do mockup e precisa de aval de quem o aprova.
[CONFIRMADO como limitação, 17/12/2026] Filtros de local só funcionam parcialmente: as etapas 04 e 05 e ~70% das views (etapa 01) não têm unidade/estado (ver 3.3). Com filtro de local o funil tem "n/d" no meio. Plano, dispositivo, navegador, promoção e país não existem. A matriz completa está no Silver, seção 3.4. O assistente havia dito antes que o mockup era reproduzível; a correção correta é: layout e regras sim; filtros de local parcialmente; plano/dispositivo/navegador/promoção não.
[PENDENTE] Aval de quem aprova o mockup para a v1 com essas limitações, e da Laura para a alternativa de conversão por jornada com filtro de local (compra ÷ leads). Pergunta à engenharia da cm3: é viável atribuir unidade às etapas 01, 04 e 05 (v1.1)?
7. Pendências em aberto
Confirmar definição real da view no BigQuery (corte de data e hostname).
Corte de data do grão dia (2025-07-01 vs. 2025-01-01).
Topo do funil, Leads (04 vs. 06), agrupamento de maturidade, desvio das semanas parciais, tratamento das compras sem jornada (2,5%).
Aval de quem aprova o mockup para os cortes da v1 (lista no Silver).
Teste do cartão no Power BI: etapa 8 em nov/2026 = 54.060; etapa 1 = 3.057.194. Resultado ainda não informado.
8. Histórico técnico relevante
Cruzar com cm2_purchases (compra física): a cm3 não tem chave de pessoa (sem CPF, e-mail, telefone, person_id); o cruzamento exigiria dado por usuário. Adiado.
Erro de importação (16/12/2026): passos Table.AddColumn com Date.AddDays/Date.EndOfMonth e if/else foram "empurrados" ao BigQuery (query folding) e geraram CASE com tipos mistos (DATE vs TIMESTAMP): "No matching signature for operator CASE". Solução adotada: importar cru e criar essas colunas no modelo. Não reintroduzir Date.AddDays com if/else no Power Query sobre essa fonte sem quebrar o folding.
Lição de custo: cada atualização completa lê ~12 GB; evitar atualizar à toa durante o desenvolvimento.
Existe, de uma fase anterior, um mockup antigo (baseado nas tabelas cm2_ga4_events_*, quebra por hostname) e um artefato de dados reais; ambos estão superados por este escopo e não devem ser usados.