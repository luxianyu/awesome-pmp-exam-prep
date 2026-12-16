---
layout: default
title: PMP core formula sheet
permalink: /formula-sheet.html
---

# PMP core formula sheet

A compact revision sheet of the formulas most often practised for the PMP exam, grouped by area, with a short note on how to read each result. It is a study aid, not a complete list. The full set of 59 formulas from the PMLyceum study guide, with the notes on each, is on the [PMLyceum formula sheet](https://pmlyceum.com/pmp/formulas/), which is free to read or print. For key points and common traps in every lesson, see the [PMLyceum cheat sheet](https://pmlyceum.com/pmp/cheat-sheet/).

"Common exam practice" below marks conventions that questions often assume but that are not fixed rules.

[Back to the resource list](./)

## Schedule

**Three-point estimating** (t_O optimistic, t_M most likely, t_P pessimistic)

- Triangular: t_E = (t_O + t_M + t_P) / 3
- Beta (PERT): t_E = (t_O + 4t_M + t_P) / 6. Common exam practice: use this when the question does not name a distribution.
- Activity standard deviation (PERT): σ = (t_P − t_O) / 6

**Critical path and float**

- Critical path duration = the longest path through the network; it sets the shortest project duration.
- For a simple finish-to-start chain with lags or leads, path length = sum of durations + lags − leads.
- Early start and early finish, Day 1 start convention: ES = max(EF of predecessors) + 1; EF = ES + duration − 1. If the project start is counted as Day 0, the ±1 disappears.
- Late finish and late start, Day 1 start convention: LF = min(LS of successors) − 1; LS = LF − duration + 1.
- Total float = LF − EF = LS − ES
- Free float = min(ES of successors) − EF − 1 (consecutive day counting, finish-to-start, no leads or lags)

**Crashing**

- Crash cost slope = (crash cost − normal cost) / (normal duration − crash duration). Common exam practice: crash the lowest-slope activity on the critical path first, then check the critical path again.

## Finance

**Cost estimates and reserves**

- Cost baseline = total work package cost estimates + contingency reserve
- Project budget = cost baseline + management reserve

**Earned value management**

| Measure | Formula | Reading |
| --- | --- | --- |
| Schedule variance (SV) | EV − PV | > 0 ahead of schedule, < 0 behind |
| Cost variance (CV) | EV − AC | > 0 under budget, < 0 over budget |
| Schedule performance index (SPI) | EV / PV | > 1 ahead of schedule, < 1 behind |
| Cost performance index (CPI) | EV / AC | > 1 under budget, < 1 over budget |

**Forecasts**

- EAC, basic identity = AC + ETC
- EAC, atypical variance (remaining work at the planned rate) = AC + (BAC − EV)
- EAC, typical variance (current cost performance continues) = BAC / CPI
- EAC, when both cost and schedule performance matter = AC + (BAC − EV) / (CPI × SPI)
- EAC, new estimate = AC + bottom-up ETC
- ETC = EAC − AC
- VAC = BAC − EAC (below 0 means a forecast overrun)
- TCPI, target BAC = (BAC − EV) / (BAC − AC)
- TCPI, target EAC = (BAC − EV) / (EAC − AC)

**Value evaluation**

- PV = FV / (1 + r)^n
- NPV = Σ CF_t / (1 + r)^t − I₀ (NPV above 0 is acceptable; between options, the larger positive NPV is preferred)
- IRR = the discount rate at which NPV equals zero
- Payback period, equal periodic inflows = I₀ / CF (add any construction period with no inflows if payback is measured from project start)
- ROI = net investment gain / investment cost × 100%
- Benefit-cost ratio = PV(benefits) / PV(costs) (above 1 is acceptable)

## Quality

- Control limits (simplified exam model) = μ ± 3σ
- σ from the control limits = (UCL − LCL) / 6

## Stakeholders and communication

- Number of communication channels = n(n − 1) / 2, where n is the number of participants as defined by the question

## Risk

- Risk score = probability × impact
- Contingency reserve from the S-curve = total cost at the chosen confidence level − base estimate excluding reserve
- Expected monetary value (EMV) = Σ (Pᵢ × Vᵢ)

## Procurement

- Point of total assumption (FPIF) = target cost + (ceiling price − target price) / buyer's sharing ratio
- FPIF final price = actual cost + final profit, not above the ceiling price. Below the PTA, the final profit is the target profit plus the seller's share of the cost difference; above the PTA, the price is capped at the ceiling and the seller bears the overrun.
- CPFF final payment = actual cost + fixed fee
- CPIF final fee = target fee + seller's sharing ratio × (target cost − actual cost), kept within any minimum and maximum fee the contract sets
- CPIF buyer's final payment = actual cost + final fee

## Agile and hybrid

- Average velocity = sum of accepted story points over the iterations / number of iterations (only accepted stories count)
- Iterations needed = remaining story points / velocity, rounded up
- Ideal burndown remaining on day n = committed total − n × (committed total / number of days)
- Little's law: average time = average number of items in the system / throughput. Counting work in progress gives average cycle time; counting the backlog queue as well gives average lead time.

---

Maintained by the PMLyceum team. PMLyceum is an independent site and is not affiliated with or endorsed by PMI. PMP®, PMBOK® and PMI® are registered marks of Project Management Institute, Inc.

[Back to the resource list](./)
