# Supply Chain Dashboard

Starts with the **Purchasing** module (a Demand Planning module will follow): a buyer's dashboard for a liquid analysis instrument plant, built as a portfolio project for a Senior Buyer role (use case: Endress+Hauser Anaheim).

**Live app:** https://djf144.github.io/supply-chain-dashboard/

## Pages

| Page | What it shows | Where the data would come from |
| --- | --- | --- |
| Supplier Scorecard | On-time delivery, quality (PPM), lead time, spend, PPV and an A/B/C rating per supplier | SAP purchase orders (ME21N/ME2L), goods receipts (MIGO), quality rejections |
| Open POs & Expediting | Overdue and due-soon orders, missing order confirmations, next action | SAP open PO reports (ME2L/ME2M), confirmations from Jaggaer |
| Quote Comparison (TCO) | Four quotes compared on total cost of ownership incl. tariffs, freight and tooling, with adjustable scoring weights | RFQ results from Jaggaer |
| Kanban Review | Bin status, coverage in days, late replenishments and recommended number of bins | SAP Kanban control cycles (PK13N) |

## Key formulas

- **On-time delivery** = lines received on or before the promised date / all lines received
- **PPM** = rejected parts / parts received x 1,000,000
- **PPV** = (actual price - standard price) x quantity
- **TCO (year one)** = unit price x volume + tariff + freight + tooling
- **Recommended Kanban bins** = daily usage x lead time x 1.2 / bin size, rounded up, + 1

## Notes

Single-file web app (HTML, CSS, JavaScript, Chart.js). All suppliers, parts, prices and orders are fictional sample data. Independent project by David Fulton, built with Claude. Not affiliated with or endorsed by Endress+Hauser.
