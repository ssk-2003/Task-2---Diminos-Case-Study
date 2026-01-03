# Diminos Store - Delivery Time

This project analyzes delivery times for Kanav’s Diminos franchise and checks performance against the SLA/metric.

## Problem

- Diminos promises delivery within **31 minutes**.
- Store performance metric: **95th percentile** of delivery time should be **< 31 minutes**.

## Dataset

- `diminos_data.csv`
- Columns:
  - `order_id`
  - `order_placed_at`
  - `order_delivered_at`

## Notebook

- `Diminos_Delivery_Analysis_v1.ipynb`

### How to run

1. Open the notebook.
2. Run **Run All**.

## Key results (from this dataset)

- **Total orders:** 15,000
- **95th percentile delivery time:** ~**27.26 min** → **Metric met** ✅
- **Late orders (>31 min):** **557 / 15000 (~3.7%)**
- **Hourly late-rate peaks:** around **11 AM** and **4–5 PM** (≈5%+)
- **Day-of-week:** slightly higher late rates on **Tuesday** and **Monday**
- **Extreme outliers (>120 min):** ~**69** orders (likely exceptions or timestamp/system issues)

## Recommendations

- Increase rider/kitchen capacity around peak late hours (11 AM, 4–5 PM).
- Review staffing and workload planning on Monday/Tuesday.
- Investigate extreme outliers (>120 min) and fix root causes.
- Monitor weekly 95th percentile to keep it comfortably below 31 minutes.
