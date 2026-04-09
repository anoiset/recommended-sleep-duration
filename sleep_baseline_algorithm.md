# Sleep Baseline Algorithm Spec

## Metrics

We will be using this algorithm to specifying the baseline of the total sleep duration (TSD).

---

## Phases

### Days 1–6: Silent Collection

- Collect and store raw nightly values
- Do NOT compute or display a baseline
- No outlier detection needed

### Day 7+: EWMA Baseline

```
α = 2 / min(N + 1, 29)   # N = total nights collected so far, capped at 29 (day 28)
B_n = α_eff × X_n + (1 − α_eff) × B_(n−1)
```

For `B_(n-1)` on Day 7 (first EWMA night), seed with simple mean of nights 1–6.

**Note:** Alpha decay is capped at day 28 to prevent the baseline from becoming too rigid over time.

---

## Outlier Detection & Adjustment (Day 7+)

### Step 1 — Detection via IQR

```
Use last min(N, 28) nights to compute IQR:
  IQR = Q3 − Q1

Fence multiplier:
  Days 7–13:  k = 2.0
  Days 14+:   k = 1.5

Lower fence = Q1 − k × IQR
Upper fence = Q3 + k × IQR

Flag as outlier if X_n < lower fence OR X_n > upper fence
```

### Step 2 — Inverse-Proportional Weighting

```
If outlier flagged:
  deviation = |X_n − B_(n−1)|
  w = IQR / deviation
  α_eff = w × α

Else:
  α_eff = α
```

Then apply:

```
B_n = α_eff × X_n + (1 − α_eff) × B_(n−1)
```

---

## State to Persist Per User Per Metric

- `B` — latest baseline value
- `N` — total nights collected
- Raw nightly values (retain last 28 for IQR computation)

---

## Notes

- Never surface a baseline before Day 7
- Outlier nights are never discarded — only down-weighted
