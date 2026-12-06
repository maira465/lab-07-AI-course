# DECOMPOSITION — the task in named parts, before any code


## 1. Subproblems and boundaries
1. **Shop model.** Stock 0..10, order sizes that fit on the shelf, random daily demand, prices and costs in tenge, an optional delivery fee K. Boundary: it only defines the world; it does not choose orders.
2. **Scoring rule.** The exact expected discounted return of a policy from start stock 5 in an endless shop, gamma = 0.95. Regret = optimum minus score. Boundary: it judges policies and never produces one.
3. **Route A, order-up-to sweep.** Simulate episodes for every level S = 0..10, keep the level with the best mean return. Needs only a simulator.
4. **Route B, value iteration.** Repeat the Bellman backup on the table (P, R) until the values stop moving, then act greedily. Needs a model.
5. **Route C, Q-learning.** Live in the shop day by day: choose an order (epsilon-greedy), observe reward and next stock, update one Q entry. Needs only experience.
6. **Comparison.** Run A, B, C on the same shop, same gamma, same scoring rule, same ten seeds; report score, spread across seeds, regret and cost (days, backups, seconds).
7. **Changed condition and budget.** Add a delivery fee K > 0 and compare again; then give Q-learning and the sweep the same number of days.
8. **Recommendation.** Turn the measurements into a written choice for a kind of shop manager.

## 2. Inputs, outputs and data flow
| Subproblem | Inputs | Outputs |
|---|---|---|
| Shop model | prices, costs, demand probabilities, fee K | simulator (step), table P and R |
| Scoring rule | policy, shop parameters, gamma | one score in tenge |
| Route A | simulator, number of episodes, seed | order-up-to policy, days used |
| Route B | P, R, gamma, tolerance | policy, number of sweeps and backups |
| Route C | simulator only, number of days, seed, epsilon, alpha | policy, days used |
| Comparison | the three policies, the scoring rule, ten seeds | tables of mean, sd, min, max, regret, cost |
| Changed condition | fee K, budgets of days | tables for the fee shop and for each budget |
| Recommendation | all tables | JUSTIFICATION.md |

Data flow: shop model -> (simulator) -> A and C; shop model -> (P, R) -> B; A, B, C -> policies -> scoring rule -> scores -> comparison -> changed condition -> recommendation.

## 3. Constraints, assumptions and justification of the split
- **Constraints:** every route uses the same shop, gamma, scoring rule and seeds; gamma must be below 1 for the endless-shop score; orders must fit on the shelf; every number in the write-up must come from my own notebook run.
- **Assumptions:** the shop is synthetic with fixed demand probabilities; lead time is zero; unmet demand is lost; there is no end state, so the 100-day cut is truncation, not termination.
- **Why this split:** each route needs a different kind of information (a simulator, a transition table, experience). One subproblem per route keeps what each route needs visible and lets the comparison stay fair, because everything except the route is shared.
- **Alternative rejected:** splitting by pipeline stage (data collection, training, evaluation). It hides which route needs the model and which needs only samples, which is the main point of the comparison, and it would have mixed the routes' costs together.
