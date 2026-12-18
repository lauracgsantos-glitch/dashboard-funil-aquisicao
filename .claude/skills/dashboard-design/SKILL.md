---
name: dashboard-design-smartfit
description: Padrões de design do dashboard Smart Fit no Power BI (tema, página one-page, tamanho, fundo, espaçamento, rolagem e visuais). Use ao criar, alterar ou revisar o layout do dashboard do Funil de Aquisição.
---

# Design do dashboard Smart Fit

Use esta skill ao criar ou revisar o layout do dashboard Power BI do Funil de Aquisição.

## Fonte de verdade

1. `AGENTS.md` — regras do projeto e escopo da v1.
2. `Silver/silver_conhecimento_negocio.md` — métricas, filtros e visuais.
3. `Bronze/smartfit-funil-aquisicao-v1.html` — referência visual; números são fictícios.
4. `tema_smartfit/SmartFit_theme.json` — tema oficial.

Se o tema e o mockup conflitarem, siga o tema Smart Fit e informe a divergência.

## Configuração da página

Use uma única página.

- Página inicial: `1920 x 1080`.
- Altura inicial: `1080`.
- Se o conteúdo exigir rolagem vertical, aumente a altura da página para `1440` ou mais, mantendo a largura em `1920`.
- Use `Page view: Actual size` para permitir rolagem.
- Não use `Fit to page` quando a rolagem vertical for necessária.
- Use fundo da página `#F9F9F7`.
- Não deixe o fundo cinza do Power BI aparecer como parte do dashboard.
- Se o Power BI Desktop estiver exibindo cinza fora do canvas, ajuste a largura da página para o viewport alvo ou use `Fit to page`; não tente resolver isso com o tema.

O tema não altera a área cinza externa do aplicativo Power BI. Essa área é controlada pelo tamanho do canvas e pelo modo de visualização.

## Tema Smart Fit

Arquivo oficial:

```text
tema_smartfit/SmartFit_theme.json
```

Valores principais:

| Uso | Cor |
|---|---|
| Fundo do canvas | `#F9F9F7` |
| Fundo dos visuais | `#FFFFFF` |
| Texto principal | `#000000` |
| Texto secundário | `#52514E` |
| Texto terciário | `#898781` |
| Destaque/amarelo | `#FFC409` |
| Azul | `#2A78D6` |
| Laranja | `#FF5400` |
| Variação positiva (verde) | `#81B463` |
| Variação estável / sem comparação (cinza) | `#494949` |
| Variação negativa (vermelho) | `#BF3F00` |
| Neutro | `#FAB219` |

Tipografia (Segoe UI nos visuais; DM Sans só em título/subtítulo da página e filtros):

| Elemento | Fonte | Tamanho |
|---|---|---|
| Título de gráficos e cards | Segoe UI Semibold | 14 |
| Valor principal do card (callout) | Segoe UI Bold | 28–32 |
| Rótulo do card (nome do KPI) | Segoe UI | 11, `#52514E` |
| Cabeçalhos de tabela/matriz | Segoe UI, sem negrito, `#494949`, centralizado | 12 |
| Valores e total de tabela/matriz | Segoe UI, `#494949` | 10 |
| Rótulos de dados, eixos, legendas | Segoe UI | 10 |
| Segmentadores (cabeçalho, itens, datas) | DM Sans | 12 / 11 |
| Título e subtítulo da página | DM Sans | definido na caixa de texto do cabeçalho (o tema não alcança caixa de texto) |

- DM Sans não é fonte padrão do Power BI: só aparece onde estiver instalada; no Service cai para fonte substituta.

## Estrutura da página

Organize o conteúdo em uma única página, nesta ordem:

1. Cabeçalho Smart Fit.
2. Barra de filtros.
3. Cinco cards principais.
4. Funil de conversão.
5. Tendência histórica.
6. Desempenho por maturidade.
7. Desempenho por unidade.

Use uma grade consistente:

- Margem externa: 20 px.
- Espaçamento entre grupos: 18 px.
- Espaçamento entre cards: 12 px.
- Espaçamento interno dos cards: 16 px.
- Raio de borda: 10 px.

## Cabeçalho

- Fundo escuro.
- Texto branco.
- Destaque amarelo `#FFC409`.
- Título principal em serif ou fonte de destaque, mantendo legibilidade.
- Evite textos longos no cabeçalho.

## Filtros

- Use barra horizontal no topo.
- Deixe o filtro de período visível.
- Use `dim_Calendario[Data]` no segmentador de período.
- Não use `fato_funil[event_date]` no segmentador.
- Não crie relacionamento entre `dim_Calendario` e `fato_funil`.
- Remova filtros que a fonte não sustenta: País, Plano, Dispositivo, Navegador, Promoção.
- Preserve Estado, Cidade, Unidade, Tier, Maturidade, Propriedade e Jornada quando existirem na v1.

## Cards

- Fundo branco.
- Borda superior ou detalhe amarelo.
- Valor principal em destaque.
- Rótulo em caixa alta ou texto curto.
- YoY e MoM abaixo do valor.
- Título do card em Segoe UI Semibold; valor em Segoe UI Bold; rótulo em Segoe UI.
- Evite ícones decorativos sem função.

Cards da v1:

1. Visualizaram academia.
2. Compras online.
3. Conversão geral.
4. CPF validado (`validate = "true"`).
5. Compras novos × recompra.

## Funil

- Categoria: `dim_Etapa[Etapa]`.
- Valor: `_Medidas[Usuarios Etapa]`.
- Ordenação: `Etapa` por `Ordem Exibicao`.
- Mostre conversão e abandono em dicas de ferramentas ou em matriz auxiliar.
- Use a medida `Conversao Etapa` para conversão.
- Use `Abandono` e `Abandono %` para perda.
- Não misture granularidades.
- Use o rótulo `Rotulo Granularidade`.

## Formatação de visuais

- Fundo branco.
- Sem borda externa quando o tema já fornece o contêiner.
- Texto principal preto.
- Texto secundário `#52514E`.
- Destaque amarelo para seleção e contexto.
- Azul para séries principais.
- Laranja para alertas ou segunda série.
- Verde apenas para resultado positivo.
- Vermelho apenas para perda ou resultado negativo.
- Regra das variações (paleta do GRW, aprovada pela Laura em 18/12/2026), aplicada pelas medidas `Cor …`:
  - Variação %: ≥ +2% verde; de 0% a +2% cinza; qualquer queda vermelho; sem comparação cinza.
  - Variação absoluta (tabela de unidades): mesma regra sobre a variação relativa.
  - Variação em p.p.: > +0,05 verde; < −0,05 vermelho; entre os dois cinza.
  - Participações (shares): sempre cinza.
- Tabelas e matrizes seguem "Desempenho por Canal Web" do GRW: grade só horizontal (`#E6E6E6`, 2 px), espaçamento 4, fundo branco, título Segoe UI Bold 14, sem fundo/borda/sombra no contêiner e barra de dados amarela (`#FFC409`) no volume principal.
- Não usar cores de forma decorativa.

## Rolagem e visualização

- Para uma página longa: `Page view = Actual size`.
- Permitir rolagem vertical.
- Evitar reduzir toda a página para caber na tela.
- Não usar `Fit to page` quando o usuário precisa ler detalhes ou rolar.
- O usuário deve conseguir abrir o Power BI em tela cheia sem o dashboard ficar reduzido demais.

## Aplicação do tema no PBIP

O tema deve estar em:

```text
dashboard funil de aquisição v1.Report/StaticResources/RegisteredResources/SmartFit_theme.json
```

O `report.json` deve referenciar:

```json
"customTheme": {
  "name": "SmartFit_theme",
  "type": "RegisteredResources"
}
```

O JSON do tema deve ser UTF-8 sem BOM.

## Checklist antes de concluir

1. Existe apenas uma página.
2. Página usa `1920 x 1080` ou altura maior para rolagem.
3. O fundo da página é `#F9F9F7`.
4. O tema Smart Fit está aplicado.
5. Visuais em Segoe UI (Semibold/Bold conforme a tabela); DM Sans só no título/subtítulo da página e nos filtros.
6. Os cards têm fundo branco e destaque amarelo.
7. O segmentador usa `dim_Calendario[Data]`.
8. O funil usa `dim_Etapa[Etapa]` e `Usuarios Etapa`.
9. Não há filtros ou visuais fora do escopo da v1.
10. A página permite rolagem sem reduzir o conteúdo até ficar ilegível.
