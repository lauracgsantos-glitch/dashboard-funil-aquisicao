# BRONZE — Data profiling da `cm3_ga4_events_funnel` (18/12/2026)

> Complementa `bronze_contexto_completo.md`. Registro bruto do que foi medido; **não é especificação** (a especificação está no Silver).
> Tabela: `smart-mkt-prj.google_analytics_datalake.cm3_ga4_events_funnel`.
> Consultas: `profiling_cm3_queries.sql` (A a G), rodadas em 18/12/2026, custo cobrado total ≈ 8,23 GB (≈ US$ 0,05).
> Janela das consultas C, D, E e F: **grão `day`, 16/11 a 15/12/2026**. Nessas consultas os valores são **soma dos dias** (um usuário conta uma vez por dia e por linha), logo **não são usuários distintos do período**. Servem para perfil, não para total oficial.

## 1. Cobertura e atualização (consulta A)

| Granularidade | Data mínima | Data máxima | Datas distintas | Linhas | Unidades (siglas) |
|---|---|---|---|---|---|
| `day` | 2025-01-01 | 2026-12-17 | 716 | 70.479.963 | 1.174 |
| `week` | 2024-12-30 | 2026-12-14 | 103 | 23.588.181 | 1.174 |
| `month` | 2025-01-01 | 2026-12-01 | 24 | 9.344.367 | 1.174 |

- O dia mais recente é **D-1** (17/12 quando a consulta rodou, em 18/12).
- A **semana de 14/12 e o mês de 01/12 já existem**, mas o último dia disponível é 17/12: esses dois períodos só podem estar **parciais** (não é possível conter dias que ainda não existem). Isso foi deduzido das datas; os valores dessas duas linhas não foram abertos.
- 1.174 siglas distintas na tabela toda (em nov/2026 havia ~1.124 ativas).

## 2. Buracos de data (consulta B)
- Nenhum dia sem linhas entre 2025-01-01 e 2026-12-15 (0 linhas de resultado). Semanas (103 segundas-feiras seguidas) e meses (24 consecutivos) também sem falhas, conferido pelas contagens da consulta A.

## 3. Nulos por coluna e por etapa (consulta C)
Usuários (soma de dias, 30 dias) sem valor em cada coluna.

| Etapa | Usuários | Sem unidade / estado / cidade / tier / maturidade / propriedade | Sem `journey` | Sem `validate` | Sem `pendencies` e sem `customer` |
|---|---|---|---|---|---|
| 01 view_item | 3.439.793 | 2.415.787 (70,2%) | 3.270.539 (95,1%) | 3.270.539 (95,1%) | 3.273.509 (95,2%) |
| 02 add_to_cart | 535.290 | 501 (0,1%) | 384.695 (71,9%) | 384.695 (71,9%) | 387.198 (72,3%) |
| 03 begin_checkout | 233.655 | 3 | 81.402 (34,8%) | 84.396 (36,1%) | 86.768 (37,1%) |
| 04 add_person_info_1 | 245.086 | **245.086 (100%)** | 0 | 82.218 (33,5%) | 84.711 (34,6%) |
| 05 document_validation | 157.956 | **157.956 (100%)** | 0 | 0 | 2.341 (1,5%) |
| 06 add_person_info_2 | 106.555 | 0 | 4 | 32 | 191 (0,2%) |
| 07 add_payment_info | 55.308 | 385 (0,7%) | 1.089 (2,0%) | 1.092 | 1.155 (2,1%) |
| 08 purchase | 54.794 | 7 | 1.075 (2,0%) | 1.078 | 1.139 (2,1%) |
| 09 purchase_confirmed | 52.581 | 0 | 1.043 (2,0%) | 1.045 | 1.103 (2,1%) |

Observações:
- Os seis campos de unidade (`location_acronym`, `_state`, `_city`, `_tier`, `_maturity`, `_property`) ficam em branco **sempre juntos**: os números são idênticos nas seis colunas em todas as etapas.
- `customer` e `pendencies` têm o mesmo número de nulos em todas as etapas.
- `macro_growth` e `canal_agrupado` **nunca** vêm em branco (0 em todas as etapas).
- `journey` está preenchida cedo para só parte dos usuários: 5% das views, 28% dos carrinhos, 65% dos checkouts; a partir da etapa 04, praticamente sempre.

## 4. Domínios e peso dos valores (consulta D)
Soma de usuários e de linhas, 16/11 a 15/12 (grão dia).

- **hostname:** só `www.smartfit.com.br` (3.143.133 linhas, todas).
- **journey:** vazio 3.739.847 · `site` 612.448 · `rebuy` 528.723. **`fast-rebuy` não apareceu** nessa janela.
- **validate:** vazio 3.825.095 · `true` 1.028.126 · `false` 27.797.
- **pendencies:** vazio 3.838.115 · `free` 944.894 · `block` 98.009.
- **customer:** vazio 3.838.115 · `return` 624.558 · `new` 418.345.
- **banned:** vazio 3.838.115 · `false` 1.041.522 · `true` 1.381 (4.320 linhas).
- **location_property:** vazio 2.819.725 · Própria 1.582.647 · Franquia 478.646.
- **location_maturity:** vazio 2.819.725 · Madura 1.017.236 · Ramp up 369.351 · Pré-Madura 338.849 · Maturing 234.572 · Pré-vendas 101.220 · Cancelada 65 (549 linhas).
- **location_tier:** vazio 2.819.725; presentes T1, T2, T3, T4, T5, T6, T7, T11, T12, T13, T14, T15, T16, T17, T18, T20, T21 e `-` (81 usuários em 702 linhas). **T8, T9, T10 e T19 não aparecem** nesta janela. Maiores: T4 (432.729), T3 (378.661), T5 (231.057), T14 (225.107).
- **macro_growth (8 valores):** MIDIA PAGA 3.291.913 · ORGANIC MEDIA 443.147 · DIRECT 385.602 · OUTROS CANAIS 260.431 · SALES OPS 217.376 · SOCIAL MEDIA 191.501 · REFERRAL MEDIA 90.643 · CRM 405.
- **canal_agrupado:** mais de 45 valores com cauda longa (GOOGLE ADS 1.434.849, META ADS 1.380.197, TIKTOK ADS 464.389, DIRECT 385.602, ORGANIC 355.460, OUTROS 223.264, SALES OPS 213.056, SOCIAL MEDIA 191.501 …). Fora da v1.
- **event_name:** 9 nomes, cada um com exatamente 349.237 linhas (tabela densa).

## 5. Consistência (consulta E)
- 3.143.133 linhas e 3.143.133 chaves distintas (`event_date, granularity, hostname, location_acronym, customer, journey, banned, pendencies, validate, macro_growth, canal_agrupado, event_name`): **sem duplicidade**.
- `users` e `sessions`: 0 nulos, 0 negativos; `users > sessions`: 0.
- `users = 0`: **2.296.977 linhas (73,1%)**.
- 9 nomes de evento para 9 ordens.

## 6. Série diária do funil (consulta F)
Usuários por etapa e por dia (soma das linhas do dia).

| Dia | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 |
|---|---|---|---|---|---|---|---|---|---|
| 2026-11-16 | 108.372 | 18.032 | 8.049 | 8.399 | 5.547 | 3.494 | 2.046 | 2.033 | 1.843 |
| 2026-11-17 | 130.563 | 16.729 | 7.706 | 8.122 | 5.415 | 3.456 | 2.025 | 1.998 | 1.916 |
| 2026-11-18 | 95.690 | 15.534 | 6.421 | 6.664 | 3.963 | 2.388 | 1.170 | 1.148 | 1.053 |
| 2026-11-19 | 89.819 | 12.259 | 4.989 | 5.157 | 3.064 | 1.983 | 1.001 | 979 | 911 |
| 2026-11-20 | 103.991 | 10.970 | 4.378 | 4.598 | 2.679 | 1.657 | 836 | 823 | 784 |
| 2026-11-21 | 76.944 | 10.799 | 4.046 | 4.282 | 2.497 | 1.567 | 778 | 766 | 724 |
| 2026-11-22 | 76.379 | 11.864 | 4.711 | 4.968 | 2.916 | 1.895 | 929 | 913 | 873 |
| 2026-11-23 | 136.428 | 36.398 | 18.581 | 21.207 | 14.070 | 8.983 | 4.522 | 4.502 | 4.351 |
| 2026-11-24 | 159.151 | 22.868 | 10.130 | 11.013 | 7.278 | 4.563 | 2.493 | 2.472 | 2.364 |
| 2026-11-25 | 154.944 | 25.405 | 11.586 | 12.703 | 7.731 | 4.615 | 2.080 | 2.038 | 1.914 |
| 2026-11-26 | 92.807 | 17.822 | 7.446 | 7.812 | 4.777 | 3.156 | 1.473 | 1.450 | 1.395 |
| 2026-11-27 | 103.210 | 24.815 | 11.829 | 12.327 | 8.203 | 5.969 | 2.578 | 2.528 | 2.428 |
| 2026-11-28 | 88.306 | 14.439 | 6.179 | 6.423 | 4.075 | 2.886 | 1.402 | 1.385 | 1.327 |
| 2026-11-29 | 91.017 | 16.573 | 8.165 | 8.512 | 5.554 | 4.055 | 1.992 | 1.962 | 1.894 |
| 2026-11-30 | 147.122 | 36.188 | 19.503 | 20.288 | 14.620 | 10.608 | 6.394 | 6.303 | 6.138 |
| 2026-12-01 | 114.622 | 21.743 | 9.024 | 9.233 | 6.071 | 4.190 | 2.089 | 2.061 | 1.991 |
| 2026-12-02 | 103.857 | 16.495 | 6.614 | 6.729 | 4.208 | 2.840 | 1.427 | 1.418 | 1.353 |
| 2026-12-03 | 118.092 | 14.763 | 5.700 | 5.833 | 3.434 | 2.286 | 1.110 | 1.106 | 1.060 |
| 2026-12-04 | 99.412 | 12.699 | 4.676 | 4.776 | 2.920 | 2.051 | 1.102 | 1.100 | 1.059 |
| 2026-12-05 | 111.487 | 10.816 | 3.996 | 4.082 | 2.395 | 1.644 | 823 | 820 | 793 |
| 2026-12-06 | 106.382 | 11.727 | 4.287 | 4.402 | 2.546 | 1.741 | 858 | 855 | 829 |
| 2026-12-07 | 122.100 | 17.986 | 7.928 | 8.234 | 5.386 | 3.843 | 2.195 | 2.190 | 2.095 |
| 2026-12-08 | 147.299 | 17.441 | 7.076 | 7.236 | 4.734 | 3.255 | 1.890 | 1.881 | 1.828 |
| 2026-12-09 | 106.566 | 18.467 | 7.923 | 8.209 | 5.669 | 4.169 | 2.551 | 2.544 | 2.473 |
| 2026-12-10 | 89.939 | 13.818 | 5.312 | 5.447 | 3.466 | 2.362 | 1.261 | 1.253 | 1.219 |
| 2026-12-11 | 80.572 | 10.549 | 4.066 | 4.147 | 2.591 | 1.768 | 1.006 | 999 | 952 |
| 2026-12-12 | **250.457** | 34.625 | 16.436 | 16.992 | 11.410 | 7.994 | 3.424 | 3.416 | 3.310 |
| 2026-12-13 | 107.734 | 11.356 | 4.451 | 4.571 | 2.778 | 1.918 | 1.004 | 1.004 | 969 |
| 2026-12-14 | 108.387 | 15.170 | 6.226 | 6.316 | 4.021 | 2.760 | 1.568 | 1.567 | 1.506 |
| 2026-12-15 | 118.144 | 16.940 | 6.221 | 6.404 | 3.938 | 2.459 | 1.281 | 1.280 | 1.229 |

Observações:
- Nenhum dia zerado ou ausente. A etapa 04 é maior que a 03 **todos os dias**; 06 ≤ 05 ≤ 04, e 09 ≤ 08 ≤ 07 em todos os dias.
- **12/12/2026 (sábado)** é atípico: 250.457 views (típico 80 mil a 120 mil), 3.416 compras (típico de fim de semana 800 a 1.000). Todas as etapas sobem juntas. **Causa não investigada** (campanha? tráfego anômalo?).
- Semana da Black Friday (23 a 30/11) elevada; 30/11 (segunda) teve 6.303 compras.

## 7. Atributos de unidade (consulta G)
- Entre as siglas, em 2026 (grão mês), **só `SBRSCISJS01` tem mais de um valor de nome** (2 nomes; mesma cidade, estado e propriedade). Nenhuma sigla tem mais de uma cidade, estado ou propriedade.
- Tier e maturidade variam no tempo por natureza e não foram testados (14 unidades mudaram de maturidade e 2 de tier só em novembro, medido antes).

## 8. Funil de 01 a 15/12/2026 com e sem estado (consulta feita antes, mesmo grão dia)
Soma dos dias (não é distinto no período).

| Etapa | Total | Com estado | Sem estado | % sem estado |
|---|---|---|---|---|
| 01 | 1.785.050 | 518.604 | 1.266.446 | 71% |
| 02 | 244.595 | 244.364 | 231 | 0,1% |
| 03 | 99.936 | 99.935 | 1 | ~0% |
| 04 | 102.611 | 0 | 102.611 | 100% |
| 05 | 65.567 | 0 | 65.567 | 100% |
| 06 | 45.280 | 45.280 | 0 | 0% |
| 07 | 23.589 | 23.561 | 28 | 0,1% |
| 08 | 23.494 | 23.492 | 2 | ~0% |
| 09 | 22.658 | 22.658 | 0 | 0% |

Em todas as etapas, "sem estado" = "sem sigla" (mesmos números).
Conversão geral compra ÷ view: 1,32% com todas as views; 4,53% só com as views com unidade. Carrinho ÷ view: 13,7% (todas) contra 47% (só com unidade).
