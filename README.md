# Sales Dashboard with Claude — Focinho Pet Shop

![Claude](https://img.shields.io/badge/Claude-dashboards-D97757)
![Google Sheets](https://img.shields.io/badge/source-Google_Sheets-34A853)
![D3.js](https://img.shields.io/badge/charts-D3.js-F9A03C)

A live sales dashboard for **Focinho**, a fictitious online pet supplies store: it reads one row per order from Google Sheets and compares 2026 with the same period of 2025. It was built by describing the business questions to Claude in natural language, without a BI tool. The dashboard interface is in Portuguese. The store and its figures are fictitious.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img alt="Data flow: orders in Google Sheets are read live through the Sheets connector, typed by a JavaScript loader, turned into business metrics and drawn with D3." src="docs/diagrams/architecture.png" width="100%">
</picture>

## 🎯 Business problem

The store records every order in a spreadsheet, which does not quickly answer what management asks:

- How much did we sell and how much profit was left, compared with last year?
- Which channels and categories drive the result?
- Where is money being lost: cancellations, returns, discounts and marketplace commission?

## ✅ Results

Year to date up to 20 Oct 2026, against the same dates of 2025:

- **Revenue R$ 149.7k (+32.2%)** and **profit R$ 54.9k (+26.4%)**: profit grows more slowly than revenue, so margin is falling (36.7%, −1.6 p.p.)
- **R$ 18.1k lost (+71.8%)** to cancellations, returns and discounts; discounts and cancellations grew the most
- **The website is the most profitable channel.** The marketplace sells the most, but its 15% commission takes about a third of its profit: margin of 27% against 42–44% in the other channels
- **Marketplace and app grow the fastest** in profit (+49% and +44%); WhatsApp has the highest cancellation rate (7.0%)

<img alt="Dashboard header with revenue, profit, margin, delivered orders, average ticket and a month by month chart of 2026 against 2025" src="images/01.png" width="100%">

<img alt="Losses by cancellations, returns, discounts and marketplace commission, followed by the profitability table by sales channel" src="images/02.png" width="100%">

## 🧰 What's inside

| Component | How | Where to look |
| --- | --- | --- |
| **Live query** | Google Sheets connector, `get_values` over `Pedidos!A1:O` | [`dashboard/dataset_pedidos.json`](dashboard/dataset_pedidos.json) |
| **Loader** | Maps column names, parses Brazilian currency and dates | [`dashboard/index.html`](dashboard/index.html) |
| **Business metrics** | `dash.calc` blocks for the period, KPIs, monthly series, channels and categories | [`dashboard/index.html`](dashboard/index.html) |
| **Visuals** | D3.js line and bar charts, tables, channel filter, dark glass-style layout | [`dashboard/index.html`](dashboard/index.html) |
| **Prompts** | The requests made to Claude, in order, and what each one changed (in Portuguese) | [`docs/PROMPTS.md`](docs/PROMPTS.md) |

## 📐 Metric definitions

- **Period:** 1 January to the date of the latest 2026 order, compared with the same dates of 2025
- **Revenue:** total value, after discount, of orders with status *delivered*
- **Profit:** revenue minus product cost and minus the 15% commission on delivered marketplace orders. Shipping, taxes and fixed expenses are not included
- **Cancellations and returns:** value of those orders, kept out of revenue; the rate is over the value of all orders in the period
- **Discounts:** discount given on delivered orders; the rate is over the full price

## 💻 Run it yourself

`dashboard/index.html` runs inside a Claude dashboard, which provides `dash` (data, filters, calculations) and `d3`; it does not open on its own in a browser.

1. Create a Google Sheet with a `Pedidos` tab and these headers: `Pedido`, `Data`, `Canal`, `Categoria`, `Produto`, `Quantidade`, `Preço Unitário (R$)`, `Desconto (R$)`, `Valor Total (R$)`, `Custo (R$)`, `Cupom`, `Pagamento`, `Região`, `Cliente`, `Status`
2. Connect Google Sheets to Claude and ask for a dashboard over that sheet, using the files in `dashboard/` as reference
3. Point `spreadsheetId` in `dataset_pedidos.json` to your sheet

## ⚠️ Known limitations

- The compared years (2026 and 2025) and the 15% commission are fixed in the code
- The order data is not included in the repository
- There are no automated tests

## 📁 Project layout

```text
.
├── dashboard/        # page, live query definition and settings
├── docs/             # prompts and architecture diagrams
└── images/           # dashboard screenshots
```
