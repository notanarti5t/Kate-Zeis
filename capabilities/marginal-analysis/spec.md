---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-12-06
status: built            # draft | built | audited
built_with: "Claude Code, from this file, then spec was updated manually"
---

# <Farm Case Study> — model specification

## Purpose
This model determines the most profitable mix of crops to plant. Its objective is to answer this question according to some restraints. Most profitable means having the highest profit after subtracting labor, fertlizer, and fixed costs from the revenue. Beds must be whole numbers.

## Inputs — the named contract
| Name | Value | Unit | Source |
|---|---|---|---|
| `TOM_REVENUE` | 8800 | USD per bed | Case scenario, crop table |
| `TOM_HRS`   | 90/SEASON  | hours per week per bed | Case scenario, crop table |
| `TOM_BEDCAP` | 20 | beds | Case scenario, crop table |
| `TOM_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `TOM_DIMRETURNS` | 0.1 | rate | Case scenario, crop table |

| Name | Value | Unit | Source |
|---|---|---|---|
| `CAR_REVENUE` | 2094 | USD per bed | Case scenario, crop table |
| `CAR_HRS`   | 30/SEASON  | hours per week per bed | Case scenario, crop table |
| `CAR_BEDCAP` | 20 | beds | Case scenario, crop table |
| `CAR_FERTILIZER`   | 440  | USD per bed | Case scenario, crop table |
| `CAR_DIMRETURNS` | 0.025 | rate | Case scenario, crop table |

| Name | Value | Unit | Source |
|---|---|---|---|
| `MES_REVENUE` | 2700 | USD per bed | Case scenario, crop table |
| `MES_HRS`   | 45/SEASON  | hours per week per bed | Case scenario, crop table |
| `MES_BEDCAP` | 30 | beds | Case scenario, crop table |
| `MES_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `MES_DIMRETURNS` | 0.0125| rate | Case scenario, crop table |

| Name | Value | Unit | Source |
|---|---|---|---|
| BEDCAP | 64 | beds | Case scenario, farm table |
| SEASON   | 36  | weeks | Case scenario, farm table |
| FIXED_COSTS | 20000 | USD | Case scenario, farm table |
| MY_FIELD_HRS   | 720 | hours | Case scenario, farm table |
| MY_RATE | 50000/(MY_FIELD_HRS*2) | USD per hour | Case scenario, farm table |
| WORKER_FIELD_HRS   | 1440 | hours per worker | Case scenario, farm table |
| WORKER_RATE | 25000/WORKER_FIELD_HRS | USD per hour | Case scenario, farm table |
| WORKER_MAX | 4 | maximum number of workers | Case scenario, farm table |



## Structure


Sheet: inputs - lists the inputs above
Sheet: cost structure - describes the cost and potential revenue for each crop at different amounts
Sheet: marginal-cost schedules - describes how costs rise or fall as the number of beds of each crop rises
Sheet: optimization - where Solver sits, and where the model finds its solution
  Objective. Maximize PROFIT
  Changing cells. Adjust t, a, and m
  Constraints.
    Beds and workers are whole numbers
    WORKER_MAX <= 4
    t <= TOM_BEDCAP
    a <= CAR_BEDCAP
    m <= MES_BEDCAP
    t + a + m <= 64
    TOTAL_BEDS > 0
  Method: GRG Nonlinear
  Starting points (t = 1, a = 1, m = 1 and t = 20, a = 0, m = 0)
  Sheet: checks - checks the solution. Does it fit within bed and labor constraints?

## Calculation logic


  t = number of beds of tomatoes. t >= 0, integers only
  a = number of beds of carrots. a >= 0, integers only
  m = number of beds of mesclun. m>= 0, integers only
  TOTAL_BEDS = t + a + m
  TOM_LABOR_HRS(t) = t x TOM_HRS x SEASON x (1 + TOM_DIMRETURNS)^t
  CAR_LABOR_HRS(a) = a x CAR_HRS x SEASON x (1 + CAR_DIMRETURNS)^a
  MES_LABOR_HRS(m) = m x MES_HRS x SEASON x (1 + MES_DIMRETURNS)^m
  TOTAL_LABOR_HRS = TOM_LABOR_HRS(t) + CAR_LABOR_HRS(a) + MES_LABOR_HRS(m)
  If TOTAL_LABOR_HRS <= 720, then TOTAL_LABOR_COST = TOTAL_LABOR_HRS * MY_RATE
  If TOTAL_LABOR_HRS > 720, then
    WORKER_HRS = TOTAL_LABOR_HRS - 720
    TOTAL_LABOR_COST = MY_FIELD_HRS * MY_RATE + WORKER_HRS * WORKER_RATE  
  WORKER_CAPACITY = MY_FIELD_HRS + WORKER_MAX X WORKER_FIELD_HRS
  TOTAL_LABOR_HRS <= WORKER_CAPACITY

  TOM_LABOR_COST(t) = (TOTAL_LABOR_COST/TOTAL_BEDS) X t
  CAR_LABOR_COST(a) = (TOTAL_LABOR_COST/TOTAL_BEDS) X a
  MES_LABOR_COST(m) = (TOTAL_LABOR_COST/TOTAL_BEDS) X m

  TOM_TOTAL_COST(t) = TOM_LABOR_COST + TOM_FERT_TOTAL(t)
  CAR_TOTAL_COST(a) = CAR_LABOR_COST +  CAR_FERT_TOTAL(a)
  MES_TOTAL_COST(m) = MES_LABOR_COST +  MES_FERT_TOTAL(m)

  TOM_MC(t) = TOM_TOTAL_COST(t) - TOM_TOTAL_COST(t-1)
  CAR_MC(a) =  CAR_TOTAL_COST(a) -  CAR_TOTAL_COST(a-1)
  MES_MC(m) = MES_TOTAL_COST(m) - MES_TOTAL_COST(m-1)
  
  TOM_FERT_TOTAL(t) = t x TOM_FERTILIZER
  CAR_FERT_TOTAL(a) = a x CAR_FERTILIZER
  MES_FERT_TOTAL(m) = m x MES_FERTILIZER
  TOTAL_FERT = TOM_FERT_TOTAL(t) + CAR_FERT_TOTAL(a) + MES_FERT_TOTALS(m)

  TOM_REVENUE_TOTAL(t) = t x TOM_REVENUE
  CAR_REVENUE_TOTAL(a) = a x CAR_REVENUE
  MES_REVENUE_TOTAL(m) = m x MES_REVENUE
  SEASON_REVENUE = TOM_REVENUE_TOTAL(t) + CAR_REVENUE_TOTAL(a) + MES_REVENUE_TOTAL(m)

  PROFIT = SEASON_REVENUE - TOTAL_LABOR_COST - TOTAL_FERT - FIXED_COSTS



## Conventions


Use MY_FIELD_HRS before WORKER_FIELD_HRS

The P&L allocates labor at the blended rate: total labor cost divided by total hours

Marginal cost is not guaranteed to rise monotonically here.

Do not round until outputs. At outputs, round money to 2 decimal places.
 We must plant at least one bed, but do not need to plant each crop.
 Crops are capped as in the inputs above
 Work stops when worker hours and my hours reach their max.
 Beds can be left empty.

## Validation rules
Every calcualted cell contains a formula
No error cells

ABS(PROFIT - 42762) <= 5


TOM_LABOR_HRS(t) = t x TOM_HRS x SEASON x (1 + TOM_DIMRETURNS)^t
99 = 1 x (90/36) x 36 X (1 + 0.1)

## Outputs

SEASON_REVENUE
t
a
m
WORKER_HOURS
MY_FIELD_HRS
TOM_MC
CAR_MC
MES_MC
PROFIT  

## Audit findings
Attempt 1: The workbooks failed several tests, including some simple ones like number of beds being greater than the cap, and number of beds being whole numbers. I attempted to make adjustements in the spec md folder.

Attempt 2: The model passed all checks except the profit variance tolerance. The model returned a negative profit. The model actually suggested only one bed each of each crop. I manually updated two of the starting crop numbers to 2, and ran Solver again. It again kept the starting crop numbers.
