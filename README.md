# Amazon Sales Analytics Dashboard

An interactive, animated data analysis dashboard for visualizing Amazon sales data. Built with Plotly.js and vanilla JavaScript — no server required.

![Dashboard Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue)

## Features

- **10 Interactive Charts** — Revenue trends, category breakdown, regional analysis, top products, payment methods, order status, heatmap, city ranking, quantity distribution, and price-vs-quantity scatter plot
- **6 Animated KPI Cards** — Total revenue, orders, avg order value, units sold, completion rate, and category count with smooth counter animations
- **Smart Filters** — Filter by category, region, order status, payment method, and date range — all charts update in real-time
- **CSV & JSON Support** — Upload your own data files or load the included 200-row sample dataset
- **Sortable Data Table** — Paginated, searchable table with sort-by-column and status badges
- **Dark Glass-Morphism UI** — Modern design with animated gradient background orbs, glassmorphism cards, and smooth transitions
- **Fully Responsive** — Works on desktop, tablet, and mobile

## Quick Start

1. **Open the dashboard** — Simply open `index.html` in any modern browser, or serve it locally:
   ```bash
   # Python
   python -m http.server 8000

   # Node.js
   npx serve .
   ```

2. **Load data** — Click "Load Sample Dataset" to explore immediately, or upload your own CSV.

3. **Explore** — Use the filter bar to slice data by category, region, status, or date range.

## CSV Format

The dashboard auto-detects column names. Recommended columns:

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier |
| `Date` | Order date (YYYY-MM-DD) |
| `Product` | Product name |
| `Category` | Product category |
| `Unit Price` | Price per unit |
| `Quantity` | Number of units |
| `Total Revenue` | Order total |
| `Region` | Geographic region |
| `City` | City name |
| `Customer Name` | Customer identifier |
| `Payment Method` | Payment type |
| `Order Status` | Completed / Cancelled / Pending |

## Project Structure

```
├── index.html                        # Main dashboard (single-page app)
├── data/
│   └── amazon_sales_data.csv         # Sample dataset (200 records)
└── README.md
```

## Technologies

- [Plotly.js](https://plotly.com/javascript/) — Interactive charts with animations
- [PapaParse](https://www.papaparse.com/) — CSV parsing
- [Font Awesome](https://fontawesome.com/) — Icons
- [Inter Font](https://rsms.me/inter/) — Typography

## License

MIT — Built by **Graced Analysis Solution**
