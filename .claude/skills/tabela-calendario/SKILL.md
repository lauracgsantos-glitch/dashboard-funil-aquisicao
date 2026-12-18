---
name: tabela-calendario
description: Como construir e usar a dim_Calendario desconectada do Funil de Aquisição v1 (seletor de período, semanas segunda a domingo, regra de granularidade mês/semana/dia, comparações YoY −364 dias / −12 meses, "Visualizar por" na tendência). Use ao criar ou alterar a tabela calendário, o segmentador de período ou qualquer lógica de datas.
---

# Tabela calendário — Funil de Aquisição v1

Base: Silver 2.1, 3.1 e 3.2; Bronze 2.2 e 2.3. A calendário é **desconectada** da `fato_funil`: ela só alimenta o seletor de período, e as medidas aplicam as datas (ver skill `medidas-dax`).

## 1. Fatos da fonte que a calendário precisa respeitar

- `event_date` = **início** do período: dia = o dia; semana = **segunda-feira**; mês = **dia 1**.
- `event_end_date` (coluna calculada) = fim do período.
- Disponibilidade: `month` até 2026-12-01; `week` de 2024-12-30 a 2026-12-14; `day` até 2026-12-15 (início do grão dia depende do corte da view: 2025-07-01 ou 2025-01-01, **[PENDENTE]**).

## 2. Definição (tabela calculada DAX — sem consulta ao BigQuery)

```dax
dim_Calendario =
VAR _inicio = DATE ( 2025, 1, 1 )
VAR _fim = MAX ( fato_funil[event_date] )      -- último dia carregado (grão dia)
RETURN
    ADDCOLUMNS (
        CALENDAR ( _inicio, _fim ),
        "Ano", YEAR ( [Date] ),
        "Mes Num", MONTH ( [Date] ),
        "Mes", FORMAT ( [Date], "mmm/yy" ),
        "Ano Mes", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
        "Inicio Mes", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 ),
        "Fim Mes", EOMONTH ( [Date], 0 ),
        "Dia Semana Num", WEEKDAY ( [Date], 2 ),                  -- 1 = segunda … 7 = domingo
        "Dia Semana", FORMAT ( [Date], "ddd" ),
        "Inicio Semana", [Date] - WEEKDAY ( [Date], 2 ) + 1,      -- segunda
        "Fim Semana", [Date] - WEEKDAY ( [Date], 2 ) + 7,         -- domingo
        "Semana ISO", WEEKNUM ( [Date], 21 ),
        "Semana", "Sem " & FORMAT ( [Date] - WEEKDAY ( [Date], 2 ) + 1, "dd/MM" )
    )
```

- Renomeie a coluna `[Date]` para `Data` no TMDL (ou use `SELECTCOLUMNS`).
- Ordenação: `Mes` por `Ano Mes`; `Dia Semana` por `Dia Semana Num`; `Semana` por `Inicio Semana`.
- Marcar como tabela de datas (coluna `Data`). Formato de datas `dd/MM/yyyy`; nomes de mês/dia saem em pt-BR pela cultura do modelo (`cultures/pt-BR.tmdl`).
- `_fim` dinâmico evita o usuário selecionar dias sem dado. Se `MAX(event_date)` causar dependência circular em algum ajuste futuro, troque por data fixa e avise a Laura.
- **Não** crie relacionamento com `fato_funil`.

## 3. Segmentador de período

- Segmentador de **intervalo (Entre)** em `dim_Calendario[Data]` (ou hierarquia Ano › Mês), seleção **contígua**.
- As medidas leem `MIN(dim_Calendario[Data])` e `MAX(dim_Calendario[Data])`. Seleções não contíguas (ex.: jan + mar) não são suportadas na v1: a medida trataria como intervalo jan–mar.

## 4. Regra de granularidade (Silver 3.1)

```dax
Granularidade Calculo =
VAR _ini = MIN ( dim_Calendario[Data] )
VAR _fim = MAX ( dim_Calendario[Data] )
VAR _mesesInteiros =
    _ini = DATE ( YEAR ( _ini ), MONTH ( _ini ), 1 ) && _fim = EOMONTH ( _fim, 0 )
VAR _semanasInteiras =
    WEEKDAY ( _ini, 2 ) = 1 && WEEKDAY ( _fim, 2 ) = 7
RETURN
    SWITCH ( TRUE (), _mesesInteiros, "month", _semanasInteiras, "week", "day" )
```

- Só contam períodos **totalmente contidos**: `event_date >= _ini` e `event_end_date <= _fim`.
- O mês corrente (incompleto) nunca vira `month`, porque `_fim` (último dia carregado) não é fim de mês. Correto.
- Combinação gulosa mês + semana + dia = **v1.1**, não implementar.

## 5. Comparações (Silver 3.2)

| Comparação | `day` / `week` | `month` |
|---|---|---|
| YoY | início e fim − **364 dias** (mesmo dia da semana) | `EDATE(_ini, -12)` e `EOMONTH(_fim, -12)` |
| MoM | `EDATE(_ini, -1)` e `EDATE(_fim, -1)` | `EDATE(_ini, -1)` e `EOMONTH(_fim, -1)` |

- O período comparado usa **a mesma granularidade** do selecionado (passe `_gran` explicitamente; não recalcule sobre o intervalo deslocado).
- Atenção MoM semanal: `EDATE` não preserva segunda/domingo, então só as semanas inteiras dentro do intervalo deslocado entram. **Avise a Laura** se isso aparecer nos números.
- YoY no grão dia só existe se a view tiver o dia do ano anterior (corte de data [PENDENTE]).

## 6. "Visualizar por" (só tendência histórica)

- Parâmetro = tabela desconectada `dim_Visualizacao` (`Visualizar por` = Diária/Semanal/Mensal; `granularity` = day/week/month, oculta). Aprovado pela Laura em 18/12/2026 (rótulos iguais ao mockup).
- Medida `Grao Visualizar` lê a seleção; sem seleção = `week` (padrão do mockup). Um único segmentador na página (dois segmentadores no mesmo campo se anulariam); vale para a tendência e para a evolução block × free.
- Eixo X dos gráficos de tendência: `dim_Calendario[Data]`; as medidas `Tend U0x` buscam a linha da fato com `event_date` = data do eixo e `granularity` = grão escolhido (só períodos inteiros até o fim do filtro). Linha do ano anterior: `Tend U0x AA` (−364 dias; −12 meses no mensal).
- Os KPIs e o funil não leem `dim_Visualizacao`, então o parâmetro não os afeta.
- Semanas parciais nas bordas (semana inteira com asterisco) = [PROPOSTA] Bronze, decisão 14. Até a aprovação, mostrar só semanas inteiras.

## 7. Validação

1. Selecionar 01/11/2026–30/11/2026 → `Granularidade Calculo` = `month`.
2. Selecionar 02/11/2026–29/11/2026 (seg–dom) → `week`; cobertura "02/11 a 29/11".
3. Selecionar 03/11/2026–20/11/2026 → `day`.
4. Conferir `Inicio Semana` de 2026-11-01 (domingo) = 2026-10-26.
