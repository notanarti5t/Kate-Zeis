---
type: brief
engagement: perfect-competition
capability: marginal-analysis
date: 2026-09-29
status: committed          # committed | superseded
hypothesis: "Tomato-heavy mix; the labor penalty does not close the revenue gap"
---

# <Engagement> — engagement brief

## The problem
I own a small farm, and must decide the mixture of three crops that I will plant in my 64 beds. There is a 36 week growing season. To work these crops, I have 720 hours of my own labor, and up to 5,760 hours of external paid labor. Each crop has a different bed cap (20 for tomatoes, 20 for carrots, and 30 for mesclun), requires a different amount of labor and fertilizer, and most importantly, will bring a different amount of revenue. Interestingly, each crop becomes less efficient to grow as I plant more. This diminishing efficiency (or rate of return) is also different for each crop (10% for tomatoes, 2.5% for carrots, and 1.25% for mesclun). There are $20,000 of fixed costs for the season, and although I have up to 70 beds of crops available to plant, I only have 64 beds to plant them in.

## What I am assuming
I am assuming that the fertilizer/bed cost is per season, and not weekly or monthly (or god forbid, daily). I am assuming that the revenue per bed is per season. I am assuming that my labor costs are not subtracted from revenue. We don't have a budget, so we don't know if we will run out of funds for labor or fertilizer before the season ends. We don't know if we can split the beds among multiple crops, or if we can leave beds empty. I am assuming that profitability is calculated by subtracting labor costs, a portion of fixed costs, and fertilizer costs from revenue. I am assuming that revenue/bed is constant, and that diminishing returns come from increased labor costs. I would want to verify all of these before building a model.


## Hypothesis
I expect the mix to be most profitable at 14 beds of tomatoes, 20 beds of carrots, and 30 beds of mesclun. This maxes out mesclun, taking advantage of the lower diminishing rate of return and reasonable labor cost. It then maxes out carrots, leaving only 14 beds for tomatoes. While tomatoes have the highest revenue for the original bed ($8,800 compared to $2,094 for carrots and $2,700 for mesclun), I believe their very high rate of diminishing return and the high labor cost (2.5 hrs/wk/bed compared to carrots' 0.833 and mesclun's 0.25) will make a larger number of tomato beds less profitable than the two other crops. 

## How I would know I was wrong
I would know I was wrong if the model produces a more profitable mix, especially if it maxes out both mesclun and carrots, but asks for fewer than 14 beds of tomatoes. My hypothesis states that it is more profitable to fill all the beds, but a model may show that it is more profitable to leave some beds empty.
