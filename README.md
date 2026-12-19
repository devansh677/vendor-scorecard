# Vendor Scorecard — returns-to-quality workflow

A small operations system that turns order and return data into an explainable vendor-quality scorecard and drill-down dashboard.

## The problem

Returns often sit in separate spreadsheets, while procurement teams need clear answers:

- Which vendor is linked to the return?
- Which returns are quality issues versus logistics or customer-choice issues?
- Is a vendor healthy, drifting, or ready for human review?
- Can someone trace a score back to the original order and SKU?

## How it works

~~~text
orders + SKU master + vendors + return tickets
                    ↓
          n8n enrichment and scoring
                    ↓
      scorecard + returns_enriched outputs
                    ↓
        Google Sheets / published CSV
                    ↓
          Cloudflare Pages dashboard
~~~

Vendor attribution is attached to the order when it is created. A return ticket only needs an order_id, which keeps the join auditable.

## Scoring model

Only defective, quality, damage and size returns count against a vendor.

~~~text
defect_rate_pct = countable_returns / total_orders × 100
~~~

| Rate | Status |
|---|---|
| < 6% | healthy |
| 6%–< 8% | watch |
| 8%–< 10% | warning |
| ≥ 10% | flagged_for_review |

Delivery and other non-quality reasons remain visible but are excluded from vendor quality scoring. The system flags vendors for human review; it never automatically delists anyone.

## Data contract

- orders: order → SKU → vendor
- sku_master: product and category reference
- vendors: vendor identity and onboarding details
- return_tickets: customer-selected return reason
- scorecard: aggregated vendor metrics
- returns_enriched: row-level drill-down with vendor and product context

See docs/00-SHARED-CONTRACT.md for the exact schema and locked decisions.

## Why this project matters

It demonstrates a practical operations pattern: make data lineage explicit, separate operational causes from quality causes, and give decision-makers an explainable queue instead of a black-box score.
