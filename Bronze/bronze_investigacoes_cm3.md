# BRONZE — Investigações de qualidade da `cm3_ga4_events_funnel` (18/12/2026)

> Complementa `bronze_contexto_completo.md` e `bronze_data_profiling_cm3.md`. Registro bruto; **não é especificação**.
> O que está aqui é **observado** (números) separado do que é **hipótese** (marcado como tal).
> Custo cobrado das consultas desta investigação: ≈ 165 MB (< US$ 0,01).

## 1. Eventos contra vendas reais (`cm2_purchases`)

### 1.1 Como foi medido
- Fonte das vendas: `smart-mkt-prj.database_mkt.cm2_purchases`, filtro `location_country = 'Brasil'`, por `created_at`, contando `purchase_id` distintos por `kind` e `purchase_type`.
- Valores encontrados — `kind`: `counter`, `kiosk`, `smart_app`, `smart_cs`, `web`. `purchase_type`: `sale`, `pre_sale`, `not_confirmed`, `sales_cancelled`.
- Comparação: `08_purchase` da `cm3` (soma de usuários do dia) com vendas `web` `sale` + `pre_sale`. **Assume-se que `kind = 'web'` corresponde ao site `www.smartfit.com.br`; isso não foi verificado.**
- A `cm3` conta **usuários**; a `cm2_purchases` conta **compras**. Um usuário com duas compras no dia faz a razão cair.

### 1.2 Resultado por período
| Período | Compras `cm3` (08) | Vendas web (`sale` + `pre_sale`) | `cm3` ÷ vendas |
|---|---|---|---|
| 16 a 30/11/2026 | 31.300 | 32.110 | 97,5% |
| 01 a 15/12/2026 | 23.494 | 25.263 | 93,0% |

### 1.3 Resultado por dia
| Dia | `cm3` 08 | web `sale` | web `pre_sale` | `sale` + `pre_sale` | Razão |
|---|---|---|---|---|---|
| 16/11 | 2.033 | 1.813 | 182 | 1.995 | 1,019 |
| 17/11 | 1.998 | 1.961 | 169 | 2.130 | 0,938 |
| 18/11 | 1.148 | 936 | 216 | 1.152 | 0,997 |
| 19/11 | 979 | 827 | 155 | 982 | 0,997 |
| 20/11 | 823 | 766 | 72 | 838 | 0,982 |
| 21/11 | 766 | 705 | 67 | 772 | 0,992 |
| 22/11 | 913 | 863 | 68 | 931 | 0,981 |
| 23/11 | 4.502 | 4.408 | 195 | 4.603 | 0,978 |
| 24/11 | 2.472 | 2.355 | 196 | 2.551 | 0,969 |
| 25/11 | 2.038 | 1.776 | 267 | 2.043 | 0,998 |
| 26/11 | 1.450 | 1.270 | 232 | 1.502 | 0,965 |
| 27/11 | 2.528 | 2.236 | 320 | 2.556 | 0,989 |
| 28/11 | 1.385 | 1.193 | 231 | 1.424 | 0,973 |
| 29/11 | 1.962 | 1.810 | 200 | 2.010 | 0,976 |
| 30/11 | 6.303 | 6.203 | 418 | 6.621 | 0,952 |
| 01/12 | 2.061 | 1.879 | 330 | 2.209 | 0,933 |
| 02/12 | 1.418 | 1.246 | 298 | 1.544 | 0,918 |
| 03/12 | 1.106 | 938 | 246 | 1.184 | 0,934 |
| 04/12 | 1.100 | 941 | 241 | 1.182 | 0,931 |
| 05/12 | 820 | 712 | 153 | 865 | 0,948 |
| 06/12 | 855 | 778 | 109 | 887 | 0,964 |
| 07/12 | 2.190 | 2.037 | 371 | 2.408 | 0,909 |
| 08/12 | 1.881 | 1.771 | 279 | 2.050 | 0,918 |
| 09/12 | 2.544 | 2.441 | 303 | 2.744 | 0,927 |
| 10/12 | 1.253 | 1.144 | 281 | 1.425 | 0,879 |
| 11/12 | 999 | 914 | 179 | 1.093 | 0,914 |
| 12/12 | 3.416 | 3.307 | 230 | 3.537 | 0,966 |
| 13/12 | 1.004 | 927 | 114 | 1.041 | 0,964 |
| 14/12 | 1.567 | 1.495 | 235 | 1.730 | 0,906 |
| 15/12 | 1.280 | 1.138 | 226 | 1.364 | 0,938 |

### 1.4 Atribuição de GA nas vendas (coluna `ga_event_name` preenchida)
- `web`: 97% a 99% das vendas têm atribuição do GA (ex.: 15/12, `sale`: 1.123 de 1.138).
- `smart_app`: em torno de 92%.
- `smart_cs`: 85% a 90%, com dias fora do padrão (24/11: 191 de 374; 25/11: 0 de 305; 26/11: 122 de 197).
- `kiosk` e `counter`: **0%** em todos os dias.
- Faixa diária de `sale` no período (mínimo a máximo): kiosk 355 a 5.640; web 705 a 6.203; smart_app 179 a 920; smart_cs 88 a 686; counter 20 a 407.

### 1.5 Leitura
- **Observado:** a razão caiu de ~97,5% (16 a 30/11) para ~93,0% (1 a 15/12); a queda é gradual, com dezembro quase todo abaixo de 0,95.
- **Observado:** o GA aparece atribuído em ~98% das vendas web, então a falta de rastreamento no GA **não** explica por si só a diferença.
- **Hipóteses (não testadas):** (a) alinhamento de data (`event_date` do GA contra `created_at` da venda, especialmente perto da meia-noite); (b) usuários com mais de uma compra no dia em dezembro; (c) filtro ou regra na montagem da `cm3` que não conhecemos; (d) diferença de definição de "compra" entre as duas tabelas.
- **Implicação para as vendas físicas:** como `kiosk` e `counter` não têm atribuição do GA, qualquer cruzamento com o funil digital depende de chave de pessoa (CPF), não de IDs do GA.

## 2. Revisão dos dados depois de gravados (time travel)

Comparação da versão atual da `cm3` (grão `day`, 08 a 15/12) com a de 24 e de 72 horas atrás.

### 2.1 Último dia carregado há 72 horas (14/12), valor naquela época contra hoje
| Etapa | 72 h atrás | Hoje | Diferença |
|---|---|---|---|
| 01 | 104.945 | 108.387 | +3,3% |
| 02 | 14.715 | 15.170 | +3,1% |
| 03 | 6.001 | 6.226 | +3,7% |
| 04 | 6.110 | 6.316 | +3,4% |
| 05 | 3.888 | 4.021 | +3,4% |
| 06 | 2.676 | 2.760 | +3,1% |
| 07 | 1.524 | 1.568 | +2,9% |
| 08 | 1.523 | 1.567 | +2,9% |
| 09 | 1.451 | 1.506 | +3,8% |

### 2.2 Demais comparações
- 72 h atrás, o dia 15/12 **ainda não existia** na tabela.
- 24 h atrás, o dia 15/12 só diferia na etapa 09: 1.221 contra 1.229 hoje (+0,7%). As outras etapas eram iguais.
- 13/12: só a etapa 09 mudou entre 72 h atrás e hoje: 965 contra 969 (+0,4%). Todas as outras etapas e todos os dias de 08 a 12/12 estavam iguais.
- 14/12, 24 h atrás: já igual ao valor de hoje.

### 2.3 Leitura
- **Observado:** o dia mais recente (D-1) sai ~3% incompleto em todas as etapas; em cerca de 24 a 48 horas fica igual ao valor final; a etapa 09 (compra confirmada) é a que mais demora a fechar.
- **Limite da evidência:** é uma observação do último dia carregado e de dois dias seguintes, não uma série histórica. Tratar como indicativo.
- **Possível consequência (a decidir fora deste arquivo):** o dia mais recente pode aparecer no dashboard como provisório.

## 3. Etapa 04 contra etapa 03, por canal (`macro_growth`, 01 a 15/12, soma dos dias)

| Canal | 01 | 02 | 03 | 04 | 05 | 06 | 08 | 04 ÷ 03 |
|---|---|---|---|---|---|---|---|---|
| MIDIA PAGA | 1.395.930 | 134.926 | 54.340 | 55.635 | 36.267 | 25.204 | 12.645 | 1,024 |
| ORGANIC MEDIA | 132.522 | 25.001 | 11.859 | 12.295 | 8.636 | 5.187 | 3.228 | 1,037 |
| DIRECT | 105.461 | 38.130 | 10.781 | 10.988 | 5.196 | 3.654 | 2.477 | 1,019 |
| OUTROS CANAIS | 51.148 | 19.278 | 9.628 | 10.020 | 6.673 | 4.659 | 2.041 | 1,041 |
| SOCIAL MEDIA | 45.005 | 15.672 | 6.492 | 6.493 | 3.810 | 2.708 | 1.115 | 1,000 |
| SALES OPS | 18.810 | 7.016 | 4.669 | 5.022 | 3.657 | 2.923 | 1.500 | 1,076 |
| REFERRAL MEDIA | 36.005 | 4.549 | 2.166 | 2.157 | 1.328 | 945 | 488 | 0,996 |
| CRM | 169 | 23 | 1 | 1 | 0 | 0 | 0 | 1,000 |

- **Observado:** a etapa 04 é maior ou igual à 03 em quase todos os canais, com excesso de 0% a 8%. Não há um canal que explique sozinho.
- O maior excesso está em SALES OPS (7,6%). Mídia paga representa ~78% das views (1.395.930 de 1.785.050).
- **Hipótese (não testada):** parte dos usuários chega à etapa de dados pessoais sem disparar `begin_checkout`, por fluxo alternativo ou por falha de evento.

## 4. Lista do que ainda não foi investigado
1. Composição por canal do pico de **12/12/2026** (campanha ou tráfego anômalo).
2. Vendas web por dia contra usuários distintos (`ga_user_pseudo_id`) e `created_at` contra `ga_event_date`, para separar efeito de compras múltiplas e de data da queda da razão do item 1.
3. **Soma das linhas contra usuários distintos reais** no GA4 bruto (usuário em duas unidades, dois canais ou mudando de `free` para `block` no mesmo dia); a tabela do GA4 bruto não foi identificada.
4. **Atribuição de unidade** às etapas 01, 04 e 05: se o mesmo usuário tem unidade em outro evento da sessão (amostra de um dia no GA4 bruto).
5. **Código que monta a `cm3`** (definição de `users`, fuso horário, origem de `journey`, `validate` e `pendencies`, regra de unidade): o repositório não foi identificado.
6. **Número de linhas da view** `cm3_ga4_events_funnel_pbi` e corte de data real (leitura de ~12 GB, ~US$ 0,08).
7. Cruzamento por CPF com `cm2_purchases` para compra física que começou no digital (**adiado por decisão do head de dados**; a `cm3` não tem chave de pessoa).
8. Tempo entre visualizar e comprar, sazonalidade por dia da semana, e a cauda de `canal_agrupado`.

## 5. Registro das consultas desta investigação
| Consulta | Bytes cobrados |
|---|---|
| Vendas por dia, `kind` e `purchase_type` (`cm2_purchases`, 16/11 a 15/12) | 14.680.064 |
| Etapas 01 a 08 por `macro_growth` (`cm3`, 01 a 15/12) | 73.400.320 |
| Série atual 08 a 15/12 (`cm3`) | 24.117.248 |
| Mesma série, versão de 24 h atrás | 28.311.552 |
| Mesma série, versão de 72 h atrás | 24.117.248 |
| **Total** | **≈ 164,6 MB** |

Observação técnica: o BigQuery exige o **mesmo carimbo de tempo** para todas as referências à mesma tabela na mesma consulta; por isso a comparação de versões precisou de uma consulta por horário.
