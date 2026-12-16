# Budget 2027 · Gooxxy

Site interativo do orçamento 2027: compra x desconto, faturamento x desconto, margem comercial, desafios por indústria e premissas.

## Arquivos

- `index.html`: o site (gráficos, filtros e tabelas)
- `core.json`: números consolidados por mês e por indústria
- `itens.json`: abertura por SKU

Fonte dos dados: planilha Custo_Faturamento_Budget_2027_vOps (realizado jan–set/2026 e orçamento jan–dez/2027).

## Como abrir

O site lê os arquivos `.json`, então precisa ser aberto por um servidor, e não com duplo clique no `index.html`. Opções:

- GitHub Pages, Vercel ou Netlify: publique a pasta inteira.
- No computador: na pasta do site, rode `python -m http.server` e abra http://localhost:8000.
