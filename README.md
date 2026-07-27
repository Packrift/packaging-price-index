# Packrift Packaging Price Index

Quarterly index of what standard US shipping supplies actually cost: street prices,
Google Shopping market benchmarks, and real parcel carrier freight rates.

**Live index and full methodology:** https://packrift.com/pages/packaging-price-index

## Q3 2026 highlights

| Stat | Value |
|---|---|
| Median price, standard 12x12x12 box (bundle pricing) | $1.62 / box |
| Small box (<0.5 ft3) median | $0.93 / box ($4.21 per ft3) |
| Oversize box (3+ ft3) median | $5.56 / box ($1.12 per ft3) |
| Best-carrier ground rate, bundle shipment, nearby zones | $8.31 median |
| Best-carrier ground rate, cross-country | $11.03 median |
| Freight added on top of product price (matched bundles) | 48% median |
| Catalog offers priced below Google Shopping market benchmark | 79% of 1,000 |

Data: [`data/q3-2026.csv`](data/q3-2026.csv)

## Methodology (summary)

- **Street prices:** live retail prices on packrift.com, July 2026, restricted to 32 ECT
  kraft corrugated boxes with parseable dimensions and bundle counts (n = 1,196).
  Per-box price = bundle price / bundle count. Medians and interquartile ranges only.
- **Market benchmark:** Google Merchant Center price-competitiveness report, US, top
  1,000 benchmarked packaging offers. No individual competitor's price is used or shown.
- **Freight:** 690 best-of-carrier parcel ground quotes (UPS, FedEx, USPS), May 2026,
  69 representative SKUs, 5 origin warehouses (IL, PA, TX, GA, CA), 10 destination zones.

Full methodology on the live page. Updated quarterly; next edition October 2026.

## License and citation

Data is licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Cite as: "Packrift Packaging Price Index, Q3 2026" with a link to
https://packrift.com/pages/packaging-price-index
