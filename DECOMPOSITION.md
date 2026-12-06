# DECOMPOSITION — the task in named parts, before any code

## 1. Subproblems
1. Shop model: stock states, orders, demand, prices, delivery fee K.
2. Scoring: exact expected discounted return from stock 5, gamma = 0.95, regret = optimum - score.
3. Route A, order-up-to sweep: simulate the shop, try levels S, keep the best.
4. Route B, value iteration: Bellman backup on the transition table until V settles.
5. Route C, Q-learning: epsilon-greedy choice and sampled update from days of experience.
6. Comparison: same shop, same gamma, same ten seeds, same scoring rule.
7. Condition change and budget: a fee K > 0, then equal numbers of days for Q-learning and the sweep.
8. Recommendation: choose a route for a type of shop manager.

## 2. Inputs, outputs, data flow
- Shop model -> (simulator) -> Route A; (table P, R) -> Route B; (sampled days) -> Route C.
- A, B, C each output a policy (stock -> order).
- Scoring takes a policy and outputs its exact score; the comparison takes scores, seeds, env steps and backups and outputs tables and results.json.
- Recommendation takes the tables and outputs JUSTIFICATION.md.

## 3. Constraints, assumptions, justification of the split
- Constraints: same gamma, scoring, seeds for all routes; numbers only from my notebook.
- Assumptions: demand and prices are synthetic and the shop is endless (no end state).
- Chosen split: one subproblem per route, because each route needs different information (simulator, table, experience).
- Rejected split: by pipeline stage (data / training / evaluation). It hides what each route requires, which is the main point of the lab.
