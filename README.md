# Supply Chain Dashboard · Liquid Analysis

Live: https://djf144.github.io/supply-chain-dashboard/

A portfolio demo that connects demand planning and purchasing for a maker of liquid analysis instruments (pH, conductivity, oxygen, turbidity and chlorine sensors, transmitters, analyzers and consumables). All products, suppliers and figures are fictional. It is not affiliated with any manufacturer.

The app has two sections. Switch between them with the buttons at the top right.

## Demand planning

Overview, Forecast, Accuracy, Exceptions, Inventory and Demand Review. This part covers:

- three forecast models: moving average + seasonality, Holt-Winters and seasonal naive
- MAPE, WMAPE, bias and forecast value added
- ABC/XYZ segmentation
- safety stock and reorder points
- a consensus planning view
- Excel import on the Data page

## Procurement

A **My commodities** filter at the top lets a buyer show only their own commodity groups. Every procurement page follows it, and the browser remembers the choice.

- **Overview:** spend, supplier on-time delivery, quality (PPM), purchase price variance, open POs, and today's actions.
- **Material Needs:** which parts need to be ordered, how many and by when. Part requirements come from the consensus demand plan multiplied by the bill of materials, with safety stock, order-by date and status (Covered, Plan, Order now, Late). If you change the consensus on Demand Review, the needs update. The dashboard shows where to act; purchase orders are created in SAP.
- **Open POs:** late, unconfirmed and due-soon orders. Shows how many days the stock on hand still covers, and the next step for expediting.
- **Suppliers:** top supplier scorecard with on-time delivery, PPM, actual lead time, PPV, sole-source flag, score and A/B/C rating, plus supplier detail and recent receipts.

- **Strategy:** Kraljic matrix. Commodity groups are placed by spend (profit impact) and a supply risk score built from supplier count, sole source, lead time, delivery and quality performance, import and technical complexity, with a suggested strategy for each. Supply risk is rated 1–5 on eight criteria (supplier alternatives, switching cost, lead time, delivery, quality, country and tariff risk, complexity, financial health). The dashboard suggests each rating from data or an estimate; buyers can enter their own rating, saved in the browser, and reset one item or all. Switch between commodity groups and suppliers and adjust weights and thresholds with sliders.
- **Settings:** targets for on-time delivery and quality (PPM), plus how each number is calculated.

Built by David Fulton.
