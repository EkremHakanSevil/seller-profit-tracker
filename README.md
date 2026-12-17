<p align="center"><img src="screenshots/logo.png" width="120" alt="LaneLedger Co. logo"></p>

# Seller Profit Tracker

A 6-tab Excel / Google Sheets workbook that shows small online sellers their **real profit** after platform fees, costs and expenses.

**[Download the free demo](demo/Seller_Profit_Calculator_FREE_DEMO.xlsx?raw=1)** · Part of [LaneLedger Co.](https://github.com/EkremHakanSevil/laneledger-spreadsheet-tools)

![Seller Profit Tracker](screenshots/01_hero.jpg)

🎬 **[Watch the 10-second video](video/product_video.mp4)**

## Features

- **Sales Log** – enter price, quantity and costs; gross sale, platform fees, net profit and margin are calculated per order (500 rows)
- **Settings** – editable fee rates: listing fee, transaction fee, payment processing (% + fixed), currency conversion; expense categories and sales channels
- **Profit Calculator** – profit, break-even price and the price needed for a target margin
- **Expenses** – business costs by category with dropdowns
- **Dashboard** – pick a year to see monthly orders, sales, fees, costs, expenses, net profit and margin, with a chart and expenses by category

| Dashboard | Profit calculator | Sales log |
|---|---|---|
| ![](screenshots/02_dashboard.jpg) | ![](screenshots/03_calculator.jpg) | ![](screenshots/04_sales_log.jpg) |

| What's included |
|---|
| ![](screenshots/05_whats_included.jpg) |

## 🎁 Free demo

[`Seller_Profit_Calculator_FREE_DEMO.xlsx`](demo/Seller_Profit_Calculator_FREE_DEMO.xlsx?raw=1) includes the Profit Calculator and fee settings. Open it in Excel or import it into Google Sheets (File → Import → Upload).

The full workbook adds the Sales Log, Expenses and the yearly Dashboard.

## How it was built

| Area | Details |
|---|---|
| Generation | Python + `openpyxl`: workbook generated from code with styling, data validation, conditional formatting, a chart and ~2,100 formulas |
| Formulas | `SUMIFS`, `COUNTIFS`, `IFERROR` and closed-form break-even / target-margin pricing that accounts for percentage and fixed fees |
| Testing | Headless LibreOffice recalculation (zero formula errors) plus hand-checked fee, profit and pricing cases |
| Images | HTML/CSS templates rendered to 2000×1500 images with Playwright |

**AI-assisted:** Built in collaboration with Anthropic's Claude. I made the product and business decisions, and reviewed and tested the workbook; Claude helped with code generation, design and copywriting.

---
*This repository contains documentation, screenshots and a working demo. The full workbook is not included.*
