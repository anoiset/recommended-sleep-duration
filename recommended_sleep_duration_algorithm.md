# Recommended Sleep Duration Algorithm Spec

## Overview

This algorithm computes a **recommended sleep duration** for tonight,
given a user's personal sleep history and baseline. It runs once per day,
after the nightly sleep record is logged.

**Key outputs:**

- **Total Sleep Duration (TSD):** A single recommended sleep duration value
- **REM Sleep:** An optimal range (20-25% of recommended sleep)
- **Deep Sleep:** An optimal range (15-20% of recommended sleep)

---

## Prerequisites

This algorithm depends on the **Sleep Baseline Algorithm** already being
in place. The following values must be available before running:

| Value     | Description                                                                                  |
| --------- | -------------------------------------------------------------------------------------------- |
| `B`       | Latest EWMA baseline for TSD (Total Sleep Duration), in hours                                |
| `N`       | Total nights collected so far                                                                |
| `S[1..7]` | Raw sleep durations for the last 7 nights (S[1] = last night, S[7] = 7 nights ago), in hours |

> Do NOT run this algorithm before Day 7. No recommendation should be
> surfaced until the baseline is established.

---

## Constants

Define these once. They can be made configurable per user later.

```
FLOOR        = 7.0      # Minimum healthy sleep (hours). Adjust for age if needed.
GAMMA        = 0.5      # Baseline correction strength. Range: [0.0, 1.0].
                        #   0.0 = no correction (pure personal baseline)
                        #   0.5 = soft nudge toward FLOOR  ← recommended
                        #   1.0 = hard floor (always recommend at least FLOOR)
LAMBDA       = 0.3      # Exponential decay rate for debt weighting.
                        # Higher = more weight on recent nights.
BETA         = 1.0      # Debt scaling factor. Start at 1.0.
RECOVERY_RATE = 0.20    # Fraction of debt to recover per night. Range: [0.15, 0.30].
MAX_RECOVERY = 1.5      # Max extra sleep recommended in a single night (hours).
ABSOLUTE_MIN = 7.0      # Hard lower bound on recommendation (hours).
ABSOLUTE_MAX = 9     # Hard upper bound on recommendation (hours).

# REM Sleep
REM_PCT_LOW  = 0.20     # 20% of recommended TSD — lower bound of optimal range
REM_PCT_HIGH = 0.25     # 25% of recommended TSD — upper bound of optimal range

# Deep Sleep
DEEP_PCT_LOW  = 0.15    # 15% of recommended TSD — lower bound of optimal range
DEEP_PCT_HIGH = 0.20    # 20% of recommended TSD — upper bound of optimal range
```

---

## Step 1 — Compute the Reference Baseline

The personal baseline `B` is _descriptive_ (what the user actually sleeps).
The reference baseline `B_ref` is _prescriptive_ — it corrects for users
who are chronically sleep-deprived and have a low baseline.

```
B_ref = B + GAMMA * max(0, FLOOR - B)
```

**Examples with GAMMA = 0.5:**

| Personal baseline B | B_ref |
| ------------------- | ----- |
| 5.5h (chronic dep.) | 6.25h |
| 6.0h                | 6.5h  |
| 7.0h                | 7.0h  |
| 8.0h                | 8.0h  |

> Once B >= FLOOR, B_ref == B. The correction only activates for low sleepers.

---

## Step 2 — Compute Weighted Sleep Debt

Sum the nightly deficits over the last 7 nights, with exponential decay
so that recent nights carry more weight.

```
D = BETA * sum(
      max(0, B_ref - S[i]) * exp(-LAMBDA * i)
      for i in 1..7
    )
```

Where:

- `i = 1` is last night (highest weight)
- `i = 7` is 7 nights ago (lowest weight)
- `max(0, ...)` means only deficit nights contribute (surpluses are ignored)

**Worked example** with `B_ref = 7.0h`, `LAMBDA = 0.3`, `BETA = 1.0`:

| i   | S[i] | deficit | weight e^(-0.3i) | contribution |
| --- | ---- | ------- | ---------------- | ------------ |
| 1   | 5.5h | 1.5h    | 0.741            | 1.111        |
| 2   | 6.0h | 1.0h    | 0.549            | 0.549        |
| 3   | 7.5h | 0.0h    | 0.407            | 0.000        |
| 4   | 6.5h | 0.5h    | 0.301            | 0.151        |
| 5   | 7.0h | 0.0h    | 0.223            | 0.000        |
| 6   | 6.0h | 1.0h    | 0.165            | 0.165        |
| 7   | 7.0h | 0.0h    | 0.122            | 0.000        |
|     |      |         | **D =**          | **1.976h**   |

---

## Step 3 — Compute Recovery Allocation

Convert the debt into a single-night recovery recommendation.
Clamp it to avoid unrealistic outputs.

```
R = RECOVERY_RATE * D
R = clamp(R, 0.0, MAX_RECOVERY)
```

> With D = 1.976h and RECOVERY_RATE = 0.20:
> R = 0.395h ≈ 24 min of extra sleep recommended.

---

## Step 4 — Compute the Recommended Sleep Duration

```
C = B_ref + R
C = clamp(C, ABSOLUTE_MIN, ABSOLUTE_MAX)
```

This is the final recommended sleep duration displayed to the user.

---

## Step 5 — RemSleepRange(C)

REM targets are derived from **`C`** — the recommended sleep
duration computed in Step 4. This provides a forward-looking target:
"for the recommended sleep duration, how much REM should you aim for?"

```
function RemSleepRange(C):

    rem_low  = REM_PCT_LOW  * C     # 20% of recommended sleep
    rem_high = REM_PCT_HIGH * C     # 25% of recommended sleep

    # Handle degenerate case (shouldn't happen with percentages)
    if rem_low > rem_high:
        rem_low = rem_high

    return { rem_low, rem_high }
```

**Examples:**

| C (recommended) | rem_low (20%) | rem_high (25%) |
| --------------- | ------------- | -------------- |
| 7.0h            | 1.40h         | 1.75h          |
| 7.2h            | 1.44h         | 1.80h          |
| 7.5h            | 1.50h         | 1.88h          |
| 8.0h            | 1.60h         | 2.00h          |
| 8.5h            | 1.70h         | 2.13h          |

---

## Step 6 — DeepSleepRange(C)

Same logic as RemSleepRange. Deep sleep target is 15-20% of recommended sleep.

```
function DeepSleepRange(C):

    deep_low  = DEEP_PCT_LOW  * C    # 15% of recommended sleep
    deep_high = DEEP_PCT_HIGH * C    # 20% of recommended sleep

    # Handle degenerate case
    if deep_low > deep_high:
        deep_low = deep_high

    return { deep_low, deep_high }
```

**Examples:**

| C (recommended) | deep_low (15%) | deep_high (20%) |
| --------------- | -------------- | --------------- |
| 7.0h            | 1.05h          | 1.40h           |
| 7.2h            | 1.08h          | 1.44h           |
| 7.5h            | 1.13h          | 1.50h           |
| 8.0h            | 1.20h          | 1.60h           |
| 8.5h            | 1.28h          | 1.70h           |

---

## Full Algorithm (Pseudocode)

```
function compute_recommended_duration(B, N, S[1..7]):

    # Step 1: Reference baseline
    B_ref = B + GAMMA * max(0, FLOOR - B)

    # Step 2: Weighted sleep debt
    D = 0
    for i = 1 to 7:
        deficit = max(0, B_ref - S[i])
        D = D + deficit * exp(-LAMBDA * i)
    D = BETA * D

    # Step 3: Recovery allocation
    R = RECOVERY_RATE * D
    R = clamp(R, 0.0, MAX_RECOVERY)

    # Step 4: TSD recommended duration
    C = B_ref + R
    C = clamp(C, ABSOLUTE_MIN, ABSOLUTE_MAX)

    # Step 5: REM recommendation (derived from recommended sleep duration)
    rem_low  = REM_PCT_LOW  * C
    rem_high = REM_PCT_HIGH * C
    if rem_low > rem_high:
        rem_low = rem_high

    # Step 6: Deep Sleep recommendation (derived from recommended sleep duration)
    deep_low  = DEEP_PCT_LOW  * C
    deep_high = DEEP_PCT_HIGH * C
    if deep_low > deep_high:
        deep_low = deep_high

    return {
        center: C,          # Display this as TSD recommendation
        rem_low, rem_high,  # Display as REM range
        deep_low, deep_high,# Display as Deep range
        debt: D,            # Internal - shown in debug info
        B_ref: B_ref        # Internal - shown in debug info
    }
```

---

## State Requirements

No additional state is needed beyond what the baseline algorithm already
persists. This algorithm is stateless — it reads from existing state and
outputs a fresh recommendation each day.

| Input     | Source                                                              |
| --------- | ------------------------------------------------------------------- |
| `B`       | Baseline algorithm state                                            |
| `N`       | Baseline algorithm state                                            |
| `S[1..7]` | Last 14 raw nights (already stored for IQR) — use the most recent 7 |

---

> **Display note:**
>
> - **Total Sleep Duration:** Show `center` as the recommended value
> - **REM Sleep:** Show `[rem_low, rem_high]` as the optimal range with status indicator
> - **Deep Sleep:** Show `[deep_low, deep_high]` as the optimal range with status indicator
> - Hour values are displayed in hours and minutes format (e.g., "7h 30m"), with minutes rounded to the nearest minute

---

## Edge Cases

| Scenario                               | Behaviour                                                         |
| -------------------------------------- | ----------------------------------------------------------------- |
| N < 7                                  | Do not run. No recommendation surfaced.                           |
| All 7 nights had surplus sleep         | D = 0, R = 0, recommendation = B_ref                              |
| B >= FLOOR                             | B_ref = B, correction is inactive                                 |
| C hits ABSOLUTE_MAX                    | TSD capped at 9h; REM/Deep derived from recommended TSD (C = 9h)  |
| S[i] missing for a night               | Skip that night's term in the debt sum (do not count as deficit)  |
| rem_low > rem_high after calculation   | Set rem_low = rem_high (shouldn't happen with pure percentages)   |
| deep_low > deep_high after calculation | Set deep_low = deep_high (shouldn't happen with pure percentages) |

---

## Parameters Summary

| Parameter       | Value | Notes                                            |
| --------------- | ----- | ------------------------------------------------ |
| `FLOOR`         | 7.0h  | Physiological floor for adults                   |
| `GAMMA`         | 0.5   | Soft correction; tune between 0.3–0.7            |
| `LAMBDA`        | 0.3   | ~50% weight on last 3 nights                     |
| `BETA`          | 1.0   | Tune up if recommendations feel too conservative |
| `RECOVERY_RATE` | 0.20  | 20% debt recovery per night                      |
| `MAX_RECOVERY`  | 1.5h  | Single-night recovery ceiling                    |
| `ABSOLUTE_MIN`  | 7.0h  | Hard lower bound on TSD                          |
| `ABSOLUTE_MAX`  | 9.0h  | Hard upper bound on TSD                          |
| `REM_PCT_LOW`   | 0.20  | REM optimal lower bound (% of recommended TSD)   |
| `REM_PCT_HIGH`  | 0.25  | REM optimal upper bound (% of recommended TSD)   |
| `DEEP_PCT_LOW`  | 0.15  | Deep optimal lower bound (% of recommended TSD)  |
| `DEEP_PCT_HIGH` | 0.20  | Deep optimal upper bound (% of recommended TSD)  |
