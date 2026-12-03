# Food & Grocery Spending Dashboard

An interactive analysis of 894 recorded orders and exceptions across Swiggy, Zomato, Zepto, and Blinkit. Open `index.html` in a browser to explore the dashboard. The page runs without a build step or backend.

## What the data showed

- **Swiggy accounted for 75% of recorded restaurant-order spending in the shared comparison window.** From 1 January to 15 November 2026, recorded totals for delivered orders were ₹75,655 across 164 Swiggy orders and ₹25,216.69 across 55 Zomato orders. Median order totals were ₹407 and ₹328.26, respectively. These figures reflect the mix of purchases in one person's history.
- **Recorded grocery delivery times had similar medians and uneven coverage.** Blinkit had a median of 11.5 minutes across 88 of 91 delivered records with a recorded time from December 2023 to December 2026. Zepto had a median of 12 minutes across all 25 delivered records from June 2023 to November 2026. The samples cover different periods and describe one person's orders.

## Methodology

Order histories establish the order date, status, and recorded total. Where a receipt is available, its line items separate merchandise, discounts, and fees. A documented refund is linked to the original order. The Overview counts delivered orders in spending totals and subtracts verified refunds from those orders in the net view. The separate refund breakdown also includes verified cancellation refunds and can group by order month or refund completion month.

**Worked example · Blinkit order `BK-0033`**

| Step | Recorded amounts and treatment |
| --- | --- |
| Reconcile the receipt | On 22 June 2026, a ₹1,400 item discount reduced the ₹2,999 list price to ₹1,599. Adding ₹12 handling and ₹0 delivery gives the ₹1,611 billed total. |
| Match the refund | The completed return on 29 June refunded ₹1,599 for the item and ₹12 for handling, for a total credit of ₹1,611. |
| Count it in the dashboard | The order contributes **one delivered order**, **₹1,611 gross spend**, and **₹0 net spend** to June. The refund breakdown shows **₹1,611** for June under either date grouping because both events occurred in June. |

## Explore the dashboard

- Start in **Overview** to compare monthly spending, refunds, and data coverage.
- Use the platform tabs to explore basket sizes, fees, discounts, delivery times, and individual orders.
- Check the coverage notes before comparing metrics. Receipt and delivery-time coverage varies by platform. The overview tracks delivered orders, cancellations, and documented refunds separately.

The data reflects one person's purchase history and the records available on each platform. Order references use aliases. Dates, times, restaurant branches, products, and amounts are retained. Receipt summaries draw on the available item and charge data.
