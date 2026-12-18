# BakeOpt — Bakery Production Optimization System
An applied Optimization Theory project demonstrating constrained linear programming for minimum production cost and maximum profit. Open index.html in any modern browser. No dependencies, API keys or server needed.

## Model
Let x and y be divisible daily batches of bread and cakes. Each bread batch uses 2 kg flour and 1 oven-hour; each cake batch uses 3 kg and 2 oven-hours. Default capacities: 120 kg, 70 hours. Minimum order: 30 total batches, 10 bread and 5 cake. Costs: Rs 280 and Rs 430 per batch; selling prices: Rs 450 and Rs 720.

- Minimize C = 280x + 430y.
- Maximize P = 170x + 290y.
- Subject to 2x + 3y ≤ 120, x + 2y ≤ 70, x + y ≥ 30, x ≥ 10, y ≥ 5.
- Continuous production quantities and hypothetical data.

The algorithm finds intersections of every pair of constraint boundaries by Cramer's rule, tests feasibility, and evaluates the objective at all feasible vertices. A bounded nonempty convex polygon has an optimum at a vertex for a linear objective.

Default optimum for maximum profit: x=30, y=20, profit Rs 10,900. Cost-minimization optimum: x=25, y=5, cost Rs 9,150. Both satisfy the same constraints.

## Features
Interactive feasible region; change costs, prices, resources, and demand; switch objectives; corner table; resource utilization and slack; comparison and +1-unit sensitivity; downloadable CSV; printable report. Infeasible scenarios are handled explicitly.

## Deployment
Static HTML site; deploy the repository on Vercel as Framework Preset "Other". No build command or dependencies required; root directory is repository root.

Live project: https://bakeopt.vercel.app

## Cinematic 3D lab and mathematical walkthrough
The production diorama auto-orbits, supports drag, zoom and camera reset, and presents live quantities. Switch to the 3D objective surface to visualize the objective height over the feasible polygon. The mathematical walkthrough dynamically derives decision variables, revenues and margins, constraints, Cramer's rule intersection, all objective values, slack, sensitivity and a nonnegative KKT certificate. The presentation guide includes a live demo sequence and viva questions. Reduced-motion preferences disable automatic rotation by default.

## Animated process
Choose Baking process in the 3D studio. The six-stage, auto-playing 3D sequence covers ingredients and weighing, mixing and kneading, shaping and filling trays, oven baking, cooling and packaging, and customer delivery. Pause or select a stage manually and orbit/zoom the illustrative production floor. Actual model values for flour, oven-hours and delivered batch equivalents automatically update with the optimal solution. The stages are illustrative, not a timed production schedule: oven capacity represents aggregate oven-hours across available equipment.
