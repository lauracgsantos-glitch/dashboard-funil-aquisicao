---
name: bus-matrix
description: Matriz de barramento (bus matrix, Kimball) do Funil de Aquisição v1. Use ao decidir quais dimensões/filtros valem para cada etapa do funil, ao avaliar se um visual ou filtro do mockup é sustentado pela fonte, ao planejar novos processos de negócio (compra física, sessões, canal) ou ao revisar se um pedido está dentro do escopo da v1.
---

# Bus matrix — Funil de Aquisição v1

Objetivo: ter em um só lugar **qual dimensão vale para qual processo/etapa**, para não criar visual, filtro ou medida que a fonte não sustenta (AGENTS.md, regra 9).

Fontes: `Silver/silver_conhecimento_negocio.md` (2, 3.4, 4, 5) e `Bronze/bronze_contexto_completo.md` (2, 3.3, 3.4). Se esta matriz conflitar com o Silver, **siga o Silver e avise a Laura**.

## 1. Processos de negócio

| Processo | Fato / grão | Status |
|---|---|---|
| Funil digital de aquisição (etapas GA4) | `fato_funil`: data × granularidade × unidade × jornada/validate/pendencies × etapa; métrica `users` (únicos, **não aditivos entre granularidades**) | **v1** |
| Compra física que começou no digital / conversão consolidada | `cm2_purchases` + chave de pessoa (CPF) | backlog (decisão do head de dados) |
| Sessões e canal | `sessions`, `macro_growth`, `canal_agrupado` | v2 |

## 2. Matriz etapa × dimensão (v1)

Legenda: ✅ disponível · ⚠️ parcial · ❌ não existe / não aplicar · 🚫 fora da v1

| Etapa (`event_order`) | Calendário (data + granularidade) | Unidade (`location_*`) | Jornada (`journey`) | Validação (`validate`) | Pendências (`pendencies`) | Hostname |
|---|---|---|---|---|---|---|
| 01 `view_item` — Visualizaram academia [PROPOSTA] | ✅ | ⚠️ só ~31% das views têm unidade | ❌ ignorar (n/d se filtro ativo) | ❌ ignorar | ❌ ignorar | ✅ |
| 02 `add_to_cart` | ✅ | ✅ (~100%) | ❌ ignorar | ❌ ignorar | ❌ ignorar | ✅ |
| 03 `begin_checkout` | ✅ | ✅ (~100%) | ❌ ignorar | ❌ ignorar | ❌ ignorar | ✅ |
| 04 `add_person_info_1` | 🚫 fora da v1 | — | — | — | — | — |
| 05 `document_validation` | ✅ | ❌ 100% sem unidade → **n/d** com filtro de unidade | ✅ | ✅ (`true` = CPF com match) | ✅ `block`/`free` só em recompra | ✅ |
| 06 `add_person_info_2` — Leads [PROPOSTA] | ✅ | ✅ | ✅ | ✅ | ✅ (block para de fluir) | ✅ |
| 07 `add_payment_info` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 08 `purchase` | ✅ | ✅ | ✅ (~2,5% sem jornada) | ✅ | ✅ | ✅ |
| 09 `purchase_confirmed` | 🚫 fora da v1 | — | — | — | — | — |

Atributos de unidade = `location_acronym`, `location_name`, `location_city`, `location_state`, `location_tier` (`-` → "Sem tier"), `location_maturity` (6 valores), `location_property` (Própria/Franquia). Variam no tempo: usar o valor da própria linha.

## 3. Dimensões conformadas

| Dimensão | Implementação v1 | Observação |
|---|---|---|
| Calendário | `dim_Calendario` **desconectada** (ver skill `tabela-calendario`) | filtragem por medida, regra de granularidade 3.1 |
| Etapa | `dim_Etapa` manual **desconectada** (1, 2, 3, 5, 6, 7, 8) | medidas via `SWITCH` |
| Unidade | atributos `location_*` da própria fato | dimensão de unidade com atributos atuais = v1.1 |
| Jornada | `journey` + coluna calculada `journey_negocio` | Nova compra / Recompra / Não identificado |
| País | fixo Brasil (não é coluna) | MX/CO = backlog |

## 4. Itens do mockup sem suporte na fonte (não construir)

Plano, Dispositivo, Navegador, Promoção, `select_item`, País MX/CO, compra física, conversão consolidada, digital × físico, sessões, canal, `customer`, `banned`, qualquer dado de pessoa. **Remova o visual**; no máximo um aviso discreto "em breve". Registre no backlog (Silver, seção 5).

## 5. Como usar esta skill

1. Antes de criar um visual/filtro, localize a etapa e a dimensão na matriz.
2. ⚠️ ou ❌ → aplique a regra de "n/d" / `REMOVEFILTERS` do Silver 3.4 (padrões na skill `medidas-dax`).
3. 🚫 ou item da seção 4 → não construa; anote no backlog e avise a Laura.
4. Novo processo ou nova dimensão → **não entra na v1** sem decisão da Laura; adicione uma linha aqui marcada [PROPOSTA].
5. Itens [PROPOSTA] (topo = 01, Leads = 06, maturidade) dependem de confirmação da Laura.
