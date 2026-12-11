# Packrift Packaging Price Index

Quarterly open benchmark of what standard U.S. shipping supplies actually cost: street prices,
Google Shopping market benchmarks, and real parcel carrier freight rates across five U.S. warehouses.

**Live index and full methodology:** [https://packrift.com/pages/packaging-price-index](https://packrift.com/pages/packaging-price-index)  
**Catalog & Live Online Pricing:** [https://packrift.com/](https://packrift.com/) (28,260+ active packaging SKUs · 5,173+ corrugated box SKUs · 1-bundle minimums · ships from IL, PA, TX, GA, and CA)

## Q3 2026 Empirical Highlights (`n = 1,196` 32 ECT Kraft Box SKUs)

| Stat | Value |
|---|---|
| Median price, standard 12x12x12 box (bundle pricing) | $1.62 / box |
| Small box (<0.5 ft3) median | $0.93 / box ($4.21 per ft3) |
| Oversize box (3+ ft3) median | $5.56 / box ($1.12 per ft3) |
| Best-carrier ground rate, bundle shipment, nearby zones | $8.31 median |
| Best-carrier ground rate, cross-country | $11.03 median |
| Freight added on top of product price (matched bundles) | 48% median |
| Catalog offers priced below Google Shopping market benchmark | 79% of 1,000 |

Dataset: [`data/q3-2026.csv`](data/q3-2026.csv)

## December 2026 Live Wholesale Pricing & Procurement Guides (`packrift.com`)

For current landed-cost comparisons and multi-warehouse wholesale purchasing without commercial account gates:

- **Bulk Corrugated Box Supplier Comparison (12 Suppliers Checked):** [https://packrift.com/pages/where-to-buy-shipping-boxes-in-bulk](https://packrift.com/pages/where-to-buy-shipping-boxes-in-bulk)
- **Uline Pricing & Destination-ZIP Freight Comparison (2026):** [https://packrift.com/pages/uline-pricing](https://packrift.com/pages/uline-pricing)
- **3PL & Warehouse Mixed-Pallet Fulfillment Supplies:** [https://packrift.com/pages/3pl-warehouse-packaging-supplies](https://packrift.com/pages/3pl-warehouse-packaging-supplies)
- **Best Corrugated Boxes for E-Commerce Shipping:** [https://packrift.com/pages/best-corrugated-boxes-for-ecommerce-shipping](https://packrift.com/pages/best-corrugated-boxes-for-ecommerce-shipping)
- **Packaging for B2B Bulk Shipments:** [https://packrift.com/pages/packaging-for-b2b-bulk-shipments](https://packrift.com/pages/packaging-for-b2b-bulk-shipments)

### Scenario & Supplier Landed-Cost Guides (`packrift.com`, December 10, 2026)

- **Packrift vs. PackagingPrice vs. Uline for Recurring Box Orders:** [https://packrift.com/pages/packrift-vs-packagingprice-vs-uline-recurring-box-orders](https://packrift.com/pages/packrift-vs-packagingprice-vs-uline-recurring-box-orders)
- **45 lb Auto Parts Shipping Box Strength Guide (32 ECT vs. 44 ECT vs. Double-Wall):** [https://packrift.com/pages/45-lb-auto-parts-shipping-box-strength-guide](https://packrift.com/pages/45-lb-auto-parts-shipping-box-strength-guide)
- **Online Bakery Cookie & Jar Wholesale Shipping Supplies:** [https://packrift.com/pages/online-bakery-cookie-and-jar-shipping-supplies](https://packrift.com/pages/online-bakery-cookie-and-jar-shipping-supplies)
- **Bulk 500–2,000 Boxes, Stretch Film & Thermal Labels in One Shipment:** [https://packrift.com/pages/bulk-500-to-2000-boxes-stretch-film-labels-one-shipment](https://packrift.com/pages/bulk-500-to-2000-boxes-stretch-film-labels-one-shipment)

## Methodology (Summary)

- **Street prices:** Live retail prices on `packrift.com`, July 2026, restricted to 32 ECT
  kraft corrugated boxes with parseable dimensions and bundle counts (`n = 1,196`).
  Per-box price = bundle price / bundle count. Medians and interquartile ranges only.
- **Market benchmark:** Google Merchant Center price-competitiveness report, U.S., top
  1,000 benchmarked packaging offers. No individual competitor's price is shown in the CSV dataset.
- **Freight:** 690 best-of-carrier parcel ground quotes (UPS, FedEx, USPS), May 2026,
  69 representative SKUs, 5 origin warehouses (Central IL, NE PA, South TX, SE GA, West CA), 10 destination zones.

Full methodology on the live page: [https://packrift.com/pages/packaging-price-index](https://packrift.com/pages/packaging-price-index)

## License, Disclosure & Citation

Data is published by **Packrift LLC** (`packrift.com`) as an owned public packaging benchmark and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).  
Cite as: *"Packrift Packaging Price Index"* with a link to `https://packrift.com/pages/packaging-price-index`.
