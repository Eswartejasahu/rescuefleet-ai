# RescueFleet AI — Counterfactual Drone Rescue Twin
IGNITE 2026 | Hard PS3 | Multi-Objective Autonomous Drone Fleet Mission Planning Simulator

## One-line innovation
Other planners optimize distance. RescueFleet optimizes **expected lives saved** by simulating 220 possible futures before committing drones.

## Why different among 1000 participants
1. Survivability decay: delayed rescue loses lives exponentially, so urgency is mathematical, not a label.
2. Counterfactual Monte Carlo: wind shocks + drone failure simulated before choosing; median and worst-case reported.
3. Pareto plans: Max Lives vs Fastest vs Safest — judges see trade-offs, not one black-box answer.
4. Counterfactual regret: shows lives lost if command waits 5 minutes.
5. Sensor-aware assignment: thermal drone to thermal task, LiDAR to LiDAR task.
6. Explainable: every plan says why it was chosen; greedy baseline compared with % improvement.

## Algorithms (explain these to judges)
- A* search for routes avoiding no-fly zones.
- Genetic algorithm + local search over drone-task assignments and order (A* on a 64x42 grid).
- Objective: lives weighted by people, priority, sensor match and survivability decay with a per-task rate (tau), minus time, energy and conflict penalties.
- Monte Carlo: 220 futures with random wind shock / drone failure; median = expected, worst decile = bad case.

## Demo script (3 minutes)
1. Run planner. Point to expected lives vs greedy baseline.
2. Ask judge to add an urgent rescue point on the map. Replan happens live.
3. Ask judge to block a route. Routes redraw around it.
4. Judge controls: raise a task priority and cut a drone battery (-20% shock). Before -> After panel shows lives/time/coverage change.
5. Press Storm Shock. Wind rises, plan replans; show conflicts list with resolutions.
6. Switch Pareto plans: Max Lives -> Fastest -> Safest. Show trade-off numbers and objective-score table.
7. Close: "We don't send the nearest drone. We send the drone that saves the most lives across 220 futures."

## Honest limitations
Simulation only; survivability curve is an assumption; no real drone/weather API; synthetic scenario. AI tools were used transparently during development per guidelines; team can explain algorithms above.

## Submission checklist
- [ ] Public deployment URL working
- [ ] GitHub repo with README, regular commits, no API keys
- [ ] 3 test scenarios ready: normal, urgent add, storm/block
- [ ] PPT: problem, innovation, algorithm, demo metrics, limitations
- [ ] Every member can explain one part: A*, optimization, Monte Carlo, UI, pitch

## Live app numbers
- Max Lives: 54.6 expected lives, 10.8 min · Fastest: 46.3 lives, 9.6 min · Safest: 47.5 lives, 36% reserve
- +67% expected lives vs greedy nearest-drone baseline · 5-minute delay regret: about 10 lives (exact live value shown in app)
