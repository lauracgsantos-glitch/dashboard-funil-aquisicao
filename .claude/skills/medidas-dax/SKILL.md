---
name: medidas-dax
description: Padrões de medidas DAX do Funil de Aquisição v1 (usuários únicos com granularidade automática, etapas do funil, regras de n/d por filtro, conversão/abandono, conversão por jornada, YoY/MoM, rótulos de contexto e validação contra os números do Silver). Use ao criar, alterar ou revisar qualquer medida na tabela _Medidas.
---

# Medidas DAX — Funil de Aquisição v1

Base: Silver 3.1–3.4 e 6; calendário na skill `tabela-calendario`; disponibilidade por etapa na skill `bus-matrix`.

## Regras fixas

1. `users` = usuários únicos → **nunca somar entre granularidades**. Toda medida filtra **uma** `granularity`.
2. Calendário e etapa são desconectados: datas e etapa entram via filtro na medida.
3. Etapas 01–03 ignoram jornada/validate/pendencies; com filtro de jornada ativo → n/d.
4. Etapa 05 não tem unidade; com filtro de unidade ativo → n/d.
5. Funil por jornada: `validate = "true"` da etapa 05 em diante. KPIs de total (reconciliação) **sem** filtro de validate.
6. Pastas: `KPIs`, `Funil`, `Taxas`, `Comparações`, `Rótulos`, `Validação`.
7. Valide cada medida nova (seção 8) antes de seguir.

## 1. Núcleo

```dax
Granularidade Calculo = -- definição completa na skill tabela-calendario

Usuarios =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
VAR _gran = [Granularidade Calculo]
RETURN
    CALCULATE (
        SUM ( fato_funil[users] ),
        fato_funil[granularity] = _gran,          -- sobrescreve o "Visualizar por"
        fato_funil[event_date] >= _ini,
        fato_funil[event_end_date] <= _fim
    )
```

## 2. Comparações (mesma granularidade do período selecionado)

```dax
Usuarios AA =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
VAR _gran = [Granularidade Calculo]
VAR _iniC = IF ( _gran = "month", EDATE ( _ini, -12 ), _ini - 364 )
VAR _fimC = IF ( _gran = "month", EOMONTH ( _fim, -12 ), _fim - 364 )
RETURN
    CALCULATE (
        SUM ( fato_funil[users] ),
        fato_funil[granularity] = _gran,
        fato_funil[event_date] >= _iniC,
        fato_funil[event_end_date] <= _fimC
    )

Usuarios MA =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
VAR _gran = [Granularidade Calculo]
VAR _iniC = EDATE ( _ini, -1 )
VAR _fimC = IF ( _gran = "month", EOMONTH ( _fim, -1 ), EDATE ( _fim, -1 ) )
RETURN
    CALCULATE (
        SUM ( fato_funil[users] ),
        fato_funil[granularity] = _gran,
        fato_funil[event_date] >= _iniC,
        fato_funil[event_end_date] <= _fimC
    )
```

Variação: `Var % = DIVIDE ( [Atual] - [Anterior], [Anterior] )`. Para taxas, mostrar diferença em p.p. (`[Taxa] - [Taxa AA]`) se o mockup fizer assim; confira no HTML.

Se a quantidade de medidas × comparações ficar grande, um **grupo de cálculo** "Comparação" (Atual / AA / MA) é uma alternativa; proponha à Laura antes.

## 3. Flags de filtro (Silver 3.4)

```dax
Filtro Unidade Ativo =
    ISFILTERED ( fato_funil[location_acronym] ) || ISFILTERED ( fato_funil[location_name] )
        || ISFILTERED ( fato_funil[location_city] ) || ISFILTERED ( fato_funil[location_state] )
        || ISFILTERED ( fato_funil[location_tier] ) || ISFILTERED ( fato_funil[location_maturity] )
        || ISFILTERED ( fato_funil[location_property] )
        -- inclua tier_negocio se a coluna for criada

Filtro Jornada Ativo =
    ISFILTERED ( fato_funil[journey] ) || ISFILTERED ( fato_funil[journey_negocio] )
        || ISFILTERED ( fato_funil[validate] ) || ISFILTERED ( fato_funil[pendencies] )
```

## 4. Etapas

Padrão (01–03, ignoram jornada):

```dax
Usr 01 View Item =
IF (
    [Filtro Jornada Ativo],
    BLANK (),
    CALCULATE (
        [Usuarios],
        fato_funil[event_order] = 1,
        REMOVEFILTERS ( fato_funil[journey], fato_funil[journey_negocio],
                        fato_funil[validate], fato_funil[pendencies] )
    )
)
-- idem Usr 02 Add To Cart (2) e Usr 03 Begin Checkout (3)
```

Etapa 05 (sem unidade):

```dax
Usr 05 Document Validation =            -- total, reconciliação = 156.310
IF ( [Filtro Unidade Ativo], BLANK (), CALCULATE ( [Usuarios], fato_funil[event_order] = 5 ) )

Usr 05 Validado =                       -- validados da etapa 05 (base dos blocos de jornada)
IF ( [Filtro Unidade Ativo], BLANK (),
     CALCULATE ( [Usuarios], fato_funil[event_order] = 5, fato_funil[validate] = "true" ) )

CPF Validado =                          -- KPI "CPF validado match TRUE" (taxa; variação em p.p.)
DIVIDE ( [Usr 05 Validado], [Usr 05 Document Validation] )
```

Etapas 06–08: `Usr 0X` (total) = `CALCULATE ( [Usuarios], fato_funil[event_order] = X )` e `Usr 0X Validado` = idem + `fato_funil[validate] = "true"`.

KPIs:

```dax
Leads = [Usr 06 Add Person Info 2]           -- [PROPOSTA] 06 vs 04
Compras Online = [Usr 08 Purchase]           -- 54.060 em nov/2026
Compras Novos = CALCULATE ( [Usr 08 Purchase], fato_funil[journey_negocio] = "Nova compra" )
Compras Recompra = CALCULATE ( [Usr 08 Purchase], fato_funil[journey_negocio] = "Recompra" )
Compras Sem Jornada = CALCULATE ( [Usr 08 Purchase], fato_funil[journey_negocio] = "Não identificado" )  -- 1.339 nov/2026

Conversao Geral =   -- sem as compras sem jornada (nota ao lado com [Compras Sem Jornada])
DIVIDE ( [Compras Novos] + [Compras Recompra], [Usr 01 View Item] )

Conversao Jornada = -- 08 ÷ 05, validate = true, no contexto de jornada
DIVIDE ( [Usr 08 Validado], [Usr 05 Validado] )
```

Recompra bloqueado × livre: `CALCULATE ( [Usr 05 Validado], fato_funil[journey_negocio] = "Recompra", fato_funil[pendencies] = "block" )` (e `"free"`).

## 5. Funil genérico sobre `dim_Etapa`

```dax
Usuarios Etapa =
SWITCH (
    SELECTEDVALUE ( dim_Etapa[event_order] ),
    1, [Usr 01 View Item],
    2, [Usr 02 Add To Cart],
    3, [Usr 03 Begin Checkout],
    5, [Usr 05 Validado],
    6, [Usr 06 Validado],
    7, [Usr 07 Validado],
    8, [Usr 08 Validado]
)

Usuarios Etapa Anterior =               -- anterior = última etapa DISPONÍVEL (não vazia)
VAR _o = SELECTEDVALUE ( dim_Etapa[event_order] )
VAR _ant =
    MAXX (
        FILTER ( ALL ( dim_Etapa ), dim_Etapa[event_order] < _o && NOT ISBLANK ( [Usuarios Etapa] ) ),
        dim_Etapa[event_order]
    )
RETURN
    IF ( NOT ISBLANK ( _ant ),
         CALCULATE ( [Usuarios Etapa], REMOVEFILTERS ( dim_Etapa ), dim_Etapa[event_order] = _ant ) )

Conversao Etapa = DIVIDE ( [Usuarios Etapa], [Usuarios Etapa Anterior] )
Abandono = [Usuarios Etapa Anterior] - [Usuarios Etapa]
Abandono % = 1 - [Conversao Etapa]
```

## 6. Exibição de n/d

Cartões/tabelas usam medida de texto: `IF ( ISBLANK ( [X] ), "n/d", FORMAT ( [X], "#,0" ) )` (ou `"0,0%"` para taxas). Mantenha a medida numérica para gráficos.

## 7. Rótulos de contexto

```dax
Rotulo Granularidade =
"totais calculados por: " & SWITCH ( [Granularidade Calculo], "month", "mês", "week", "semana", "dia" )

Rotulo Cobertura =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
VAR _gran = [Granularidade Calculo]
VAR _f = FILTER ( ALL ( fato_funil[granularity], fato_funil[event_date], fato_funil[event_end_date] ),
                  fato_funil[granularity] = _gran && fato_funil[event_date] >= _ini && fato_funil[event_end_date] <= _fim )
VAR _de = MINX ( _f, fato_funil[event_date] )
VAR _ate = MAXX ( _f, fato_funil[event_end_date] )
RETURN IF ( NOT ISBLANK ( _de ), "cobertura: " & FORMAT ( _de, "dd/MM" ) & " a " & FORMAT ( _ate, "dd/MM" ), "sem período completo no filtro" )
```

## 8. Tendência histórica ("Visualizar por")

Eixo = `fato_funil[event_date]`; granularidade vem do segmentador em `fato_funil[granularity]` (seleção única).

```dax
Taxa Tendencia Vis Compra =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
RETURN
    IF ( HASONEVALUE ( fato_funil[granularity] ),
        CALCULATE (
            DIVIDE (
                CALCULATE ( SUM ( fato_funil[users] ), fato_funil[event_order] = 8 ),
                CALCULATE ( SUM ( fato_funil[users] ), fato_funil[event_order] = 1 )
            ),
            KEEPFILTERS ( fato_funil[event_date] >= _ini ),
            KEEPFILTERS ( fato_funil[event_end_date] <= _fim )   -- só períodos inteiros até a decisão 14
        )
    )
```

Linha do ano anterior: para cada ponto, `_d = MAX ( fato_funil[event_date] )`, `_dAA = IF ( granularity = "month", EDATE ( _d, -12 ), _d - 364 )`, e `CALCULATE ( …, REMOVEFILTERS ( fato_funil[event_date] ), fato_funil[event_date] = _dAA )`.

## 9. Validação obrigatória (Silver 6)

Página/visual técnico (pasta `Validação`) com filtro 01/11/2026–30/11/2026:

| Medida | Esperado |
|---|---|
| `Rotulo Granularidade` | "totais calculados por: mês" |
| `Usr 01 View Item` | 3.057.194 |
| `Usr 05 Document Validation` | 156.310 |
| `Compras Online` | 54.060 |
| Nova compra 05→08 (validado) | 57.973 → 55.995 → 27.302 → 26.849 |
| Recompra livre 05→08 | 60.463 → 46.032 → 25.981 → 25.747 |
| Recompra bloqueada na 05 | 20.426 |
| `Compras Sem Jornada` | 1.339 |

Se não bater: **pare e informe a Laura** com os números obtidos. Não ajuste a medida para "forçar" o número. Lembre que você não consegue ver o resultado no Power BI daqui: peça à Laura o print ou os valores.
