---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-08-26
status: built            # draft | built | audited
built_with: "Claude Code, from this file"
---

# <Capability> — model specification

## Purpose
This model determines the most profitable mix of crops to plant. Its objective is to answer this question according to some restraints. Most profitable means having the highest profit after subtracting labor, fertlizer, and fixed costs from the revenue. Beds must be whole numbers.

## Inputs — the named contract
| Name | Value | Unit | Source |
|---|---|---|---|
| `TOM_REVENUE` | 8800 | USD per bed | Case scenario, crop table |
| `TOM_HRS`   | 90/SEASON  | hours per week per bed | Case scenario, crop table |
| `TOM_BEDCAP` | 20 | beds | Case scenario, crop table |
| `TOM_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `TOM_DIMRETURNS` | 0.1 | USD per bed | Case scenario, crop table |

| `CAR_REVENUE` | 2094 | USD per bed | Case scenario, crop table |
| `CAR_HRS`   | 30/SEASON  | hours per week per bed | Case scenario, crop table |
| `CAR_BEDCAP` | 20 | beds | Case scenario, crop table |
| `CAR_FERTILIZER`   | 440  | USD per bed | Case scenario, crop table |
| `CAR_DIMRETURNS` | 0.025 | USD per bed | Case scenario, crop table |

| `MES_REVENUE` | 2700 | USD per bed | Case scenario, crop table |
| `MES_HRS`   | 45/SEASON  | hours per week per bed | Case scenario, crop table |
| `MES_BEDCAP` | 30 | beds | Case scenario, crop table |
| `MES_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `MES_DIMRETURNS` | 0.0125| USD per bed | Case scenario, crop table |

| BEDCAP | 64 | beds | Case scenario, farm table |
| SEASON   | 36  | weeks | Case scenario, farm table |
| FIXED_COSTS | 20000 | USD | Case scenario, farm table |
| MY_FIELD_HRS   | 720 | hours | Case scenario, farm table |
| MY_RATE | 50000/MY_FIELD_HRS*2 | USD per hour | Case scenario, farm table |
| WORKER_FIELD_HRS   | 1440 | hours per worker | Case scenario, farm table |
| WORKER_RATE | 25000/WORKER_FIELD_HRS | USD per hour | Case scenario, farm table |
| WORKER_MAX | 4 | maximum number of workers | Case scenario, farm table |

Every input gets a name, a value, a unit, and a source. You choose the names.
The requirement is that they exist and are used consistently below.

## Structure
Each sheet or region, and what it is for.

Sheet: inputs - lists the inputs above
Sheet: cost structure - describes the cost and potential revenue for each crop at different amounts
Sheet: marginal-cost schedules - describes how profit rises or falls as the number of beds of each crop rises
Sheet: optimization - where Solver sits, and where the model finds its solution
Sheet: checks - checks the solution. Does it make sense? Does it fit within bed and labor constraints?

## Calculation logic
In named-range notation, never cell addresses:

  q = number of beds of one crop. q >= 0, whole numbers only
  TOM_LABOR_HRS(q) = q x TOM_HRS x SEASONS x (1 + TOM_DIMRETURNS)^q
  CAR_LABOR_HRS(q) = q x CAR_HRS x SEASONS x (1 + CAR_DIMRETURNS)^q
  MES_LABOR_HRS(q) = q x MES_HRS x SEASONS x (1 + MES_DIMRETURNS)^q
  TOTAL_LABOR_HRS = TOM_LABOR_HRS(q) + CAR_LABOR_HRS(q) + MES_LABOR_HRS(q)
  If TOTAL_LABOR_HRS <= 720, then TOTAL_LABOR_COST = TOTAL_LABOR_HRS * MY_RATE
  If TOTAL_LABOR_HRS > 720, then
    WORKER_HRS = TOTAL_LABOR_HRS - 720
    TOTAL_LABOR_COST = 720 * MY_RATE + WORKER_HRS * WORKER_RATE

  TOM_FERT_TOTAL(q) = q x TOM_FERTILIZER x (1 + TOM_DIMRETURNS)^q
  CAR_FERT_TOTAL(q) = q x CAR_FERTILIZER x (1 + CAR_DIMRETURNS)^q
  MES_FERT_TOTALS(q) = q x MES_FERTILIZER x (1 + MES_DIMRETURNS)^q 
  TOTAL_FERT = TOM_FERT_TOTAL(q) + CAR_FERT_TOTAL(q) + MES_FERT_TOTALS(q)

  TOM_REVENUE_TOTAL(q) = q x TOM_REVENUE
  CAR_REVENUE_TOTAL(q) = q x CAR_REVENUE
  MES_REVENUE_TOTAL(q) = q x MES_REVENUE
  SEASON_REVENUE = TOM_REVENUE_TOTAL(q) + CAR_REVENUE_TOTAL(q) + MES_REVENUE_TOTAL(q)

  PROFIT = SEASON_REVENUE - TOTAL_LABOR_COST - TOTAL_FERT - FIXED_COSTS

"Column D times column E" is not a specification — it describes a spreadsheet
that does not exist yet.

## Conventions
The rules that are not visible in the formulas: costing order, allocation basis,
rounding, what happens at the boundaries. State all of them. A convention you
leave out is a convention the builder invents.

Use MY_FIELD_HOURS before WORKER_FIELD_HRS

The P&L allocates labor at the blended rat: total labor hours divided by total hours

Marginal cost is not guaranteed to rise monotonically here.

## Validation rules
The conditions the finished artifact must satisfy — check figures as acceptance
criteria, hand calculations, and structural rules ("every calculated cell
contains a formula", "no error cells").

## Outputs
Each result the model reports, by name.


## Audit findings
Added AFTER the build. For each check: what you checked, what you found, what
you did about it.
