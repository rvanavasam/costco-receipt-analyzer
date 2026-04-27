# costco-receipt-analyzer
# Costco Receipt Dashboard

A single-file, browser-based dashboard for analyzing your Costco purchase history. No server, no install, no data leaves your machine.

![Dashboard preview](preview.png)

## Features

- **Summary stats** — total units bought, unique items, receipt count, total spent, total saved, average item price, average per trip
- **Most Total Spent** — top items by cumulative dollars spent
- **Biggest Price Increases** — items whose price rose the most over time, with rate per month
- **Most Expensive Items** — top items by average price (min 3 purchases)
- **Most Purchased** — top items by units bought, with price range and % increase
- **Monthly Spending Trend** — bar chart of spend per month, with a Year-over-Year line chart toggle
- **Search & filter** — filter all tables by item name or number, date range, and top-N count
- **Expandable rows** — click any item row to see its full date-stamped price history
- **CSV export** — download all processed item data as a spreadsheet

## Usage

1. Download `Costco Receipts Analyzer.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Click **Choose File** and select your Costco receipts JSON

That's it — all processing happens locally in your browser.

## Input format

The dashboard expects a JSON file that is an **array of receipt objects**. Each receipt should have:

```json
[
  {
    "transactionDate": "2024-03-15",
    "transactionDateTime": "2024-03-15T14:32:00",
    "total": 187.43,
    "instantSavings": 12.50,
    "itemArray": [
      {
        "itemNumber": "1234567",
        "itemDescription01": "KIRKLAND OLIVE OIL",
        "unit": 2,
        "amount": 39.98
      }
    ]
  }
]
```

| Field | Description |
|---|---|
| `transactionDate` | Date of purchase (`YYYY-MM-DD`) |
| `transactionDateTime` | Optional full timestamp |
| `total` | Receipt total including tax |
| `instantSavings` | Optional — coupon/instant savings amount |
| `itemArray` | Line items on the receipt |
| `itemNumber` | Costco SKU / item code |
| `itemDescription01` | Item name |
| `unit` | Quantity purchased |
| `amount` | Total line amount (unit × price) |

Negative-amount lines (coupons, adjustments) are automatically detected and counted toward savings. Non-product lines (tax, membership fees, etc.) are filtered out automatically.

## How to get your receipts JSON

Costco's website and the Costco app do not export receipts directly in this format. Some options:

- Use a browser extension or script that scrapes your order history from [costco.com](https://www.costco.com) and outputs JSON in the format above
- Manually construct the JSON from your digital receipts

## Tech stack

- Vanilla HTML/CSS/JavaScript — zero build step, zero dependencies beyond Chart.js
- [Chart.js](https://www.chartjs.org/) (loaded from CDN) for the spending trend chart

## Privacy

All data is processed entirely in your browser. Nothing is uploaded or sent anywhere.

## License

MIT
