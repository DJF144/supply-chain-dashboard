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

- **Overview:** spend, supplier on-time delivery, quality (PPM), purchase price variance, open POs, and today's actions.
- **MRP:** purchase proposals. Part requirements come from the consensus demand plan multiplied by the bill of materials. Each proposal shows the safety stock, the order-by date and a Create PO button. If you change the consensus on Demand Review, the proposals update.
- **Open POs:** late, unconfirmed and due-soon orders. Shows how many days the stock on hand still covers, and the next step for expediting.
- **Suppliers:** scorecard with on-time delivery, PPM, actual lead time, PPV, sole-source flag, score and A/B/C rating, plus supplier detail and recent receipts.

- **Settings:** targets for on-time delivery and quality (PPM), plus how each number is calculated.

Built by David Fulton.
