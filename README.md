# RescueFleet AI — Counterfactual Drone Rescue Twin
IGNITE 2026 | Hard PS3 | Multi-Objective Autonomous Drone Fleet Mission Planning Simulator

## Live links (open these first)
- **3D Command Center:** https://eswartejasahu.github.io/rescuefleet-ai/3d.html
- **2D Planner (main brain, all numbers):** https://eswartejasahu.github.io/rescuefleet-ai/
- **Repository:** https://github.com/Eswartejasahu/rescuefleet-ai

## One-line innovation
Other planners optimize distance. RescueFleet optimizes **expected lives saved** by simulating 220 possible futures before committing drones.

> "We don't send the nearest drone. We send the drone that saves the most lives across 220 futures."

## Why different among 1000 participants
1. Survivability decay: delayed rescue loses lives exponentially, so urgency is mathematical, not a label.
2. Counterfactual Monte Carlo: wind shocks + drone failure simulated before choosing; median and worst-case reported.
3. Pareto plans: Max Lives vs Fastest vs Safest — judges see trade-offs, not one black-box answer.
4. Counterfactual regret: shows lives lost if command waits 5 minutes.
5. Sensor-aware assignment: thermal drone to thermal task, LiDAR to LiDAR task.
6. Explainable: every plan says why it was chosen; greedy baseline compared with % improvement.
7. Two layers: a 3D flooded-city command center judges can watch, backed by a 2D planner where every number is computed live.

## How PS3 requirements are covered
1. Virtual environment — 2D grid planner + 3D flooded city.
2. Drones / tasks / battery / no-fly zones / priorities — 5 drones, 10 rescue points, battery %, red no-fly zones, P1–P5 priorities.
3. Real assignment + routing algorithm — A* routing + genetic algorithm + local search.
4. Judge changes — add urgent SOS, block a route, change priority, cut battery, storm shock; live re-plan.
5. Routes / assignments / conflicts / scores — map routes, objective table, Before → After panel.
6. Heterogeneous drones — thermal / camera / LiDAR, different speed, battery and range; sensor matching in the score.
7. Baseline comparison — greedy nearest-task baseline, beaten by +67% expected lives.
8. Conflicts — separation/overlap detected, resolved with altitude layers (60–100 m) + launch stagger.
9. Runtime — about 0.9 seconds per re-plan, shown in the app.

## Algorithms (explain these to judges)
- A* search for routes avoiding no-fly zones (f = g + h, on a 64x42 grid).
- Genetic algorithm + local search over drone-task assignments and order.
- Objective: lives weighted by people, priority, sensor match and survivability decay with a per-task rate (tau), minus time, energy and conflict penalties.
- Monte Carlo: 220 futures with random wind shock / drone failure; median = expected, worst decile = bad case.
- Sensors: thermal detects body heat at night/in smoke, camera for clear daytime, LiDAR maps buildings/debris. Sensor match scores 1.0, mismatch 0.72.

## Architecture
- `index.html` — 2D planner: scenario, A*, genetic optimizer, Monte Carlo, Pareto plans, baseline, conflicts, Before → After. Canvas rendering.
- `3d.html` — 3D command center: Three.js flooded night city, 5 drones flying glowing routes, storm shock, tap-to-add SOS, orbit / follow / cinematic cameras.
- `rescuefleet-ai-pitch.pptx` — pitch deck.
- No backend, no build step, no API keys. Everything runs in the browser; hosted on GitHub Pages.

## Setup / run locally
1. Clone or download this repository.
2. Open `index.html` for the 2D planner, or `3d.html` for the 3D command center, in any modern browser.
3. Or just use the live links above — nothing to install.

## Sample data
Built-in synthetic flood scenario: 5 heterogeneous drones (thermal/camera/LiDAR, different battery, speed, range), 10 rescue points with people counts, priorities and required sensors, no-fly zones, and wind starting at 14 km/h. Judges can change all of it live.

## Three test scenarios
1. **Normal run** — press Play / Run planner: Max Lives plan shows 54.6 expected lives in 10.8 min, +67% vs the greedy baseline.
2. **Urgent SOS added** — tap the map/city to add an urgent rescue point: the planner reassigns (thermal drone to a thermal SOS) and the Before → After panel shows the lives/time change.
3. **Storm shock / route blocked** — wind rises 14 → 32 km/h or a route is blocked: routes redraw around no-fly zones, assignments shift to stronger/nearer drones, conflicts are listed with their resolutions.

## Demo script (3 minutes)
1. Open the 3D command center, press Play — flooded city, drones launch and fly their routes.
2. Switch to the 2D planner. Point to expected lives vs the greedy baseline (+67%).
3. Ask the judge to add an urgent rescue point. Re-plan happens live.
4. Ask the judge to block a route. Routes redraw around it.
5. Judge controls: raise a task priority, cut a drone battery (-20% shock), press Storm Shock. Before → After shows lives/time/coverage change.
6. Switch Pareto plans: Max Lives -> Fastest -> Safest. Show trade-off numbers and the objective-score table.
7. Close: "We don't send the nearest drone. We send the drone that saves the most lives across 220 futures."

## Live app numbers
- Max Lives: 54.6 expected lives, 10.8 min · Fastest: 46.3 lives, 9.6 min · Safest: 47.5 lives, 36% reserve
- +67% expected lives vs greedy nearest-drone baseline · 5-minute delay regret: about 10 lives (exact live value shown in app)

## Honest limitations
Simulation only; survivability curve is an assumption; no real drone/weather API; synthetic scenario. AI tools were used transparently during development per guidelines; the team can explain the algorithms above.

## Submission checklist
- [x] Public deployment URLs working (3D + 2D, links above)
- [x] GitHub repo public, with README, no API keys
- [x] 3 test scenarios ready: normal, urgent add, storm/block
- [x] PPT: problem, innovation, algorithm, demo metrics, limitations
- [ ] Every member can explain one part: A*, optimization, Monte Carlo, UI, pitch
- [ ] Backup: screen-record the full demo in case venue internet dies
