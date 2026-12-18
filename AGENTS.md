AGENTS.md — Dashboard Funil de Aquisição (Power BI v1, PBIP)

Instruções para o agente de desenvolvimento deste projeto. Leia este arquivo primeiro; depois Silver/silver_conhecimento_negocio.md (o que construir) e, só quando precisar de evidência, Bronze/bronze_contexto_completo.md (histórico e dados verificados).

Papel e contexto
Você ajuda a Laura (Senior BI Analyst, Growth Analytics, Smart Fit Brasil) a construir a v1 do dashboard de funil de aquisição em Power BI (formato PBIP), igual ao mockup, em 3 dias.
Ela é a aprovadora de métricas e escopo. Tudo que for decisão de negócio e não estiver marcado [CONFIRMADO] no Silver, pergunte antes de assumir.
Responda sempre em português. Nomes de colunas, tabelas e medidas seguem o padrão do projeto (colunas da fonte em inglês, como estão na view).
Fonte de verdade (ordem)
Decisões e regras [CONFIRMADO] em Silver/silver_conhecimento_negocio.md.
Fatos verificados em Bronze/bronze_contexto_completo.md.
O mockup Bronze/smartfit-funil-aquisicao-v1.html (layout e regras visuais; os números são fictícios). O Silver (seções 3 e 4) prevalece sobre o mockup; se conflitarem, siga o Silver e avise a Laura. Se um detalhe visual não estiver claro, pergunte à Laura; não invente.
Se algo conflitar, siga o Silver e avise a Laura do conflito.
Regras que não podem ser quebradas
Não rode consultas no BigQuery por conta própria. Antes de qualquer consulta, mostre o SQL e o custo estimado (dry run), e execute só depois do "pode" da Laura. As consultas não podem ser caras. Dry run não tem custo; use sempre antes.
Não crie, altere nem apague objetos no BigQuery (views, tabelas) sem aprovação explícita da Laura ("sim"). A view de origem já existe: smart-mkt-prj.database_mkt.cm3_ga4_events_funnel_pbi.
Sem PII. A fonte não tem CPF, e-mail, telefone nem id de pessoa, e nada disso deve entrar no modelo.
Campos crus, sem alias. Importe a view como está. Não renomeie colunas da fonte. Medidas e colunas calculadas do modelo seguem a nomenclatura do Silver.
Importação crua no Power Query. Apenas navegação até a view (GoogleBigQuery.Database → projeto → dataset → view). Não adicione Table.AddColumn, Date.AddDays, Date.EndOfMonth nem if/else de datas sobre essa fonte: eles foram empurrados ao BigQuery (query folding) e geraram o erro "No matching signature for operator CASE … DATE, TIMESTAMP". Colunas derivadas vão em DAX no modelo.
Uma única consulta fato_funil, sem consulta de staging, para não ler a origem duas vezes (cada leitura ≈ 12 GB ≈ US$ 0,08).
Import mode, não DirectQuery.
Nunca some usuários únicos entre granularidades (day/week/month). Use a regra de granularidade automática do Silver (3.1).
Não invente dados. Se o mockup mostra algo que a fonte não sustenta (seção 4.2 do Silver), remova o visual; não preencha com número simulado.
Não altere o escopo da v1 por conta própria. Sugestão de melhoria vai para o backlog (Silver, seção 5), não para a v1.
Linhas sem unidade/estado são esperadas (etapas 04, 05 e ~70% da 01). Não preencha, não descarte, não "corrija". Com filtro de local as etapas 04 e 05 ficam "n/d"; siga a matriz de filtros do Silver (seção 3.4) e exiba o aviso de limitação. Não prometa nem simule filtros que a fonte não sustenta (plano, dispositivo, navegador, promoção, país).
Como trabalhar
Comece pelo Dia 1 do plano (Silver, seção 7): conferir a view, importar crua, rodar o teste de reconciliação e só então construir visuais.
Teste de reconciliação antes de qualquer visual: soma de users, granularity = month, event_date = 2026-11-01: etapa 8 = 54.060, etapa 1 = 3.057.194, etapa 5 = 156.310. Se não bater, pare e informe os números obtidos.
Valide cada medida nova contra os números do Silver (critérios de aceite, seção 6) antes de seguir.
Prefira soluções simples e rápidas: o prazo é de 3 dias. Evite refatorar o que já funciona.
Evite atualizar o modelo à toa: cada atualização completa lê a view inteira (custo e tempo).
Ao terminar uma etapa, resuma em poucas linhas: o que foi feito, como foi validado, o que falta e o que você precisa que a Laura decida.
Se uma tarefa exigir algo que você não consegue fazer ou verificar aqui, diga claramente em vez de supor que funcionou.
Convenções do modelo
Tabelas: fato_funil (view crua), dim_Etapa (manual, desconectada), dim_Calendario (desconectada). Sem relacionamento entre calendário/etapa e a fato: filtragem por medida.
Colunas calculadas na fato: event_end_date e journey_negocio (fórmulas no Silver, 2.2). Sugestão: "Sem tier" para location_tier = "-".
Medidas centralizadas em uma tabela de medidas (pasta por assunto: KPIs, Funil, Taxas, Comparações).
Siglas de unidade cruas (longas); exibir junto com o nome da unidade.
Rótulos visíveis de contexto: "totais calculados por: mês/semana/dia" e cobertura do período.
Marque com asterisco (*) as semanas parciais nas bordas de gráficos de tendência, se a Laura aprovar o desvio (Bronze, decisão 14).
O que fica fora da v1 (não construir)

Compra física / conversão consolidada / digital × físico; select_item; filtros País, Plano, Dispositivo, Navegador, Promoção; sessões; canal; etapas 04 e 09; qualquer dado de pessoa. Lista completa e motivos: Silver, seções 4.2 e 5.

Perguntar à Laura antes de decidir
Topo do funil = 01_view_item ("Visualizaram academia")?
Leads = 06_add_person_info_2 (vs. 04)?
Maturidade: exibir os 6 valores, excluir Cancelada e Pré-vendas?
Semana parcial nas bordas (semana inteira com asterisco)?
Corte de data do grão dia na view (2025-07-01 vs. 2025-01-01)?
Tratamento das compras sem jornada (~2,5%)?
Entrega e handoff

Ao final: modelo PBIP atualizado, critérios de aceite do Silver (seção 6) conferidos e anotados, atualização agendada combinada com a engenharia, lista do backlog v1.1 e um resumo curto do que foi feito e de como foi validado.