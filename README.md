# Hashtag Eletro: dashboard de vendas e devoluções (Power BI)

Dashboard em Power BI de uma rede fictícia de lojas de eletrônicos, com vendas, faturamento, lucro e devoluções por produto, loja e país.

> Os dados são **fictícios** e vêm do material de estudo do curso de Power BI da Hashtag Treinamentos. O relatório foi montado por mim durante o curso, como estudo.

![Página Geral](imagens/02-geral.png)

## Telas

| Capa | Análises |
|---|---|
| ![Capa](imagens/01-capa.png) | ![Análises](imagens/03-analises.png) |

**Devoluções**

![Devoluções](imagens/04-devolucoes.png)

## Arquivo

- `Hashtag Eletro.pbix`: abra no [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (gratuito). Os dados já estão dentro do arquivo.

## Páginas

| Página | O que mostra |
|---|---|
| **Capa** | Entrada do relatório, com navegação para as outras páginas. |
| **Geral** | Total de vendas, faturamento, lucro e margem; crescimento ano a ano (vendas, faturamento e lucro); faturamento mês a mês contra o ano anterior; vendas por tipo de produto e por tipo de loja; matriz por continente e país. |
| **Devoluções** | Total e % de devoluções, faturamento perdido; vendas x devoluções ao longo do tempo; devoluções por marca, tipo e produto; mapa por continente. |
| **Análises** | Árvore de decomposição do faturamento (tipo → marca → produto); loja e produto campeões em texto dinâmico; letreiro com o crescimento mês a mês por tipo de produto; filtros de data, continente, país e parâmetro de campo. |
| **Tooltip Vendas / Tooltip Devoluções** | Páginas de dica de ferramenta: ao passar o mouse, mostram o detalhe por produto (com imagem) ou o % de devoluções do mês. |

## Recursos usados

- **Modelo estrela:** tabelas fato ligadas às dimensões `dCalendario`, `dProdutos` e `dLojas`.
- **DAX:** medidas numa tabela própria (`Medidas`), como faturamento e lucro totais, margem, crescimento YoY e MoM, faturamento do ano anterior, % de devoluções, faturamento perdido e top 1 loja/produto.
- **Parâmetro de campo** para trocar a métrica analisada.
- **Indicadores (bookmarks)** para abrir e fechar o painel de filtros e um painel explicativo.
- **Tooltips personalizados** em página.
- **Visuais:** árvore de decomposição, Azure Maps, cartões de várias linhas e os visuais personalizados Play Axis, Scroller, Enlighten Data Story e Simple Image.
