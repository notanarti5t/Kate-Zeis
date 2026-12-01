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
This model determines the most profitable mix of crops to plant. It must answer this question according to the restraints.

## Inputs — the named contract
| Name | Value | Unit | Source |
|---|---|---|---|
| `TOM_PRICE` | 8800 | USD per bed | Case scenario, crop table |
| `TOM_HRS`   | 2.5  | hours per week per bed | Case scenario, crop table |
| `TOM_BEDCAP` | 20 | beds | Case scenario, crop table |
| `TOM_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `TOM_DIMRETURNS` | 0.1 | rate | Case scenario, crop table |

| `CAR_PRICE` | 2094 | USD per bed | Case scenario, crop table |
| `CAR_HRS`   | 0.833  | hours per week per bed | Case scenario, crop table |
| `CAR_BEDCAP` | 20 | beds | Case scenario, crop table |
| `CAR_FERTILIZER`   | 440  | USD per bed | Case scenario, crop table |
| `CAR_DIMRETURNS` | 0.025 | rate | Case scenario, crop table |

| `MES_PRICE` | 2700 | USD per bed | Case scenario, crop table |
| `MES_HRS`   | 1.25  | hours per week per bed | Case scenario, crop table |
| `MES_BEDCAP` | 30 | beds | Case scenario, crop table |
| `MES_FERTILIZER`   | 880  | USD per bed | Case scenario, crop table |
| `MES_DIMRETURNS` | 0.0125| rate | Case scenario, crop table |

Every input gets a name, a value, a unit, and a source. You choose the names.
The requirement is that they exist and are used consistently below.

## Structure
Each sheet or region, and what it is for.

## Calculation logic
In named-range notation, never cell addresses:

  LABOR_HRS(q) = q x HRS_PER_BED x WEEKS x (1 + DIM_PCT)^q

"Column D times column E" is not a specification — it describes a spreadsheet
that does not exist yet.

## Conventions
The rules that are not visible in the formulas: costing order, allocation basis,
rounding, what happens at the boundaries. State all of them. A convention you
leave out is a convention the builder invents.

## Validation rules
The conditions the finished artifact must satisfy — check figures as acceptance
criteria, hand calculations, and structural rules ("every calculated cell
contains a formula", "no error cells").

## Outputs
Each result the model reports, by name.

## Audit findings
Added AFTER the build. For each check: what you checked, what you found, what
you did about it.
