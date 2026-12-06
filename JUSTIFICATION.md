# JUSTIFICATION — which route, and why

## 1. How each route was applied
- **Value iteration.** My `bellman_backup` returns q = R + gamma * (P @ v), summing over the next state. It passed `check_bellman_backup`. On the lecture shop (K = 0) it converged in 386 sweeps with 25,476 backups and 0 days of experience, and scored 8,460.2 tenge. At K = 200 it scored 6,065.5 tenge with 24,882 backups.
- **Q-learning.** `epsilon_greedy` picks a random order that fits with probability epsilon = 0.2 and otherwise the best order that fits. `q_update` moves Q(s,a) toward r + gamma * max Q(s', a') and does not set the future to zero at the end of an episode, because the calendar cut is truncation, not termination. Both passed `check_q_learning`. I kept the default alpha = 0.5, half-life 50, epsilon = 0.2.
- **Order-up-to sweep.** Supplied by the harness: 30 episodes per level, 33,000 simulated days.
- **Common conditions.** gamma = 0.95, exact endless-shop score from stock 5, seeds 0 to 9, 100,000 days for Q-learning in the main tables.

## 2. Principles underneath each route
- **Value iteration** repeats the Bellman optimality backup. For gamma < 1 this backup is a contraction, so the values converge to one fixed point and the greedy policy for it is optimal. That is why its score is the optimum, but it needs the model (P and R).
- **Q-learning** replaces the expectation over next states with one sampled day. It needs no model, but every update is noisy, so it must try all legal orders (epsilon-greedy) and use a step size that decays, so that the noise averages out. A constant step size keeps the policy jittering.
- **The order-up-to sweep** searches only one family of policies ("top up to S") and estimates their value by noisy simulation. If the best policy is not in that family, more simulation cannot fix it.

## 3. Evidence from my notebook (ten seeds)
- **Lecture shop, K = 0.** Sweep 8,460.2 (regret 0.0, level 4 on all seeds); value iteration 8,460.2 (the optimum); Q-learning mean 8,421.0 (sd 41.5, min 8,341.5, max 8,460.2, regret 39.2) after 100,000 days.
- **Why K = 200.** Table 4a shows the best order-up-to rule losing more as the fee grows: regret 54.3 at K = 50, 352.1 at K = 100, 983.3 at K = 200, 1,896.2 at K = 300, 2,864.5 at K = 400. I chose K = 200 because the loss is large (983.3 tenge, about 16 % of the optimum 6,065.5) and the optimal policy becomes "order up to 6 when stock <= 2", which is not an order-up-to rule.
- **Fee shop, K = 200.** Optimum 6,065.5. Sweep 5,082.2 (regret 983.3, sd 0.0, level 4 on every seed). Q-learning mean 5,979.3 (regret 86.2, sd 108.2, min 5,691.6, max 6,044.3).
- **Equal days (4c, K = 200), mean regret of Q-learning vs sweep:** 1,000 days: 641.8 vs 1,004.2; 3,000 days: 351.4 vs 1,004.2; 10,000 days: 204.6 vs 1,004.2; 30,000 days: 46.2 vs 983.3; 100,000 days: 86.2 vs 983.3. The sweep needs at least 2,200 days, so at 1,000 and 3,000 days it used 2,200.
- **Cost (sec/run, K = 200).** Value iteration 0.02, sweep 0.78, Q-learning 4.38.

## 4. Recommendation and defence
**For a shop manager who knows the demand distribution and prices (for example from sales records) and pays a delivery fee, I recommend value iteration.** At K = 200 it is exactly optimal (6,065.5 tenge), needs 0 days of experience and 0.02 seconds, and has no variation across seeds. The sweep is 983.3 tenge worse at K = 200 and its sd across seeds is 0.0, so the loss comes from the policy family (always "order up to S"), not from noise; more days did not change it (983.3 at 30,000 and at 100,000 days). Q-learning got close (regret 86.2 at 100,000 days, 46.2 at 30,000), but it needs far more days than a real shop has (the README notes that 100,000 days is about 274 years), and its result varies between runs (sd 108.2, worst regret 373.9 at 100,000 days, from the 4c table).

**For a manager with no delivery fee,** order-up-to-4 is already optimal (regret 0.0 at K = 0), so the sweep is enough and simplest.

**Conditions that would reverse the choice:**
- If the demand distribution is unknown and cannot be estimated, value iteration has no table, and a sample-based method such as Q-learning (with a simulator or lots of logged data) becomes the option.
- If the fee is near zero, the sweep's regret is small (54.3 at K = 50), and its simplicity may win.
- If the state space were too large for a table, value iteration would no longer be cheap.

## 5. Limits of this comparison
- One synthetic shop with a fixed demand distribution, and one fee (K = 200) for the equal-days test.
- Ten seeds. Q-learning's mean regret at 30,000 days (46.2, sd 40.5) is lower than at 100,000 days (86.2, sd 108.2), but the difference is within the spread, so I do not claim that more days made it worse.
- I did not tune alpha, the half-life or epsilon.
- Value iteration used the true P. In practice P must be estimated from data, and the cost of estimation error is not measured here.
- All scores are from start stock 5 only.
- The sweep used 30 episodes per level for the main table; other numbers of episodes were used in the budget test, and its pick changed on some seeds there (mean regret 1,004.2, max 1,192.5 at small budgets).

## AI-use declaration
I used Claude (Anthropic's chat assistant) throughout this assignment. It explained the task, wrote the code for `bellman_backup`, `epsilon_greedy` and `q_update`, suggested the fee K = 200 from my table 4a, and drafted DECOMPOSITION.md and this document. I ran every notebook cell myself and pasted its outputs back to the assistant. The three functions pass the supplied checks, and every number in this document is copied from my notebook's output (and results.json). I read the drafts and edited them before committing. I used no other AI tools.
