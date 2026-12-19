1. Where does the money crop stop, and why there?
My model first did not run Solver, and returned the number of beds that were originally input. By the third attempt, it did run Solver, but I had unsuccessfully set constraints, and the number of recommended beds were in the tens of millions and tens of billions. At the time of writing, I was not able to solve the issue. (It seems to be that the labor requirement calculation is throwing an error, so the model is assuming the farm has infinite labor available.
Looking at the provided solution and the price and marginal cost schedules, tomatoes are the most profitable crop. As seen in the marginal cost schedule, tomatoes stop being profitable after 10 beds. That is why an accurate model will present 10 tomato beds in the optimal solution. ![Tomato marginal cost against price](../figures/Tom-Price-MC.png)
2. Which constraints bind, and what would relaxing one be worth?
Binding constraints:
Beds are whole numbers. Each crop moves from profitable to unprofitable (and sometimes back to profitable) in large increments. Adding half beds or quarter beds would allow us to use some of that gap. ![Mesclun marginal cost against price](../figures/Mes-Price-MC.png)
Mesclun and carrot bedcaps. The scenario states caps for each crop, but tomatoes are optimized below their cap. They stop being profitable about halfway to their cap. However, carrots and mesclun are still profitable at their cap. Both crops are starting to fall in profitability, but look like they could add several more beds each. If the farm could expand, they could bring in more money.
Slack constraints are the maximum number of total beds and maximum number of workers.
Slack constraints:
3. Does any marginal cost curve ever fall, and what would explain it?
The charts created from my model all climbed, dipped, then climbed again. They are likely wrong, as I believe there is a large error in my labor calculations. ![Graphs of marginal cost](../figures/MC-Graphs.png)
If they did dip, what they say about marginal cost depends on what is driving the dip. Marginal cost can tell us when to stop creating a product, but it cannot tell us what inputs to adjust, or how to make another unit of the product more profitable.
4. Would each crop make money on its own, and does that matter?
Tomatoes are profitable up to 13 beds. Carrots are never profitable on their own. Mesclun is never profitable on its own. Fixed costs are owed no matter what you plant. When planting multiple crops, the fixed costs are shared, and marginal costs for each are lower. Looking at price against average variable cost would give us more insight into how the crops’ profitability compare.
5. Stage 1 hypothesis:
In Stage 1, I predicted that the most profitable mix would be 14 beds of tomatoes, 20 beds of carrots, and 30 beds of mesclun. My model erroneously stated that the most profitable mix of beds would number in the tens of millions and tens of billions for each crop. The stated correct most profitable mix is 10 beds of tomatoes, 20 beds of carrots, and 30 beds of mesclun. In my hypothesis, I assumed that leaving beds empty would mean leaving behind profit.


