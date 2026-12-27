# Voltyard interview guide

[Open Voltyard](https://atharva-0026.github.io/voltyard/) and choose **Demo**. While it runs, point out the current, the temperature reading and the moment the truck stops. The second scene is a new run at the depot.

## 1. What problem are you trying to solve?

An early warning gives a fleet operator time to act. A false alarm can take a working truck out of service. I built a simulator to measure both effects and show what a warning does to a truck and the vehicles around it.

## 2. What did you build yourself, and what did Three.js do?

Three.js supplies the 3D drawing tools. The project builds the depot and trucks from shapes, runs the routes, calculates battery temperatures and turns sensor readings into decisions. The charts and the exported files come from those calculations. Everything needed to run it fits in one offline HTML file. The tradeoff is that a single large file is harder to maintain.

## 3. Why does the fleet’s average charge change?

Each truck has its own battery size, route, load, charging rate and departure schedule. A heavy truck can use more energy on the same route. The display averages the 12 charge percentages, so a small pack and a large pack have equal weight. It does not tell you the fleet’s total stored energy.

## 4. How does the model calculate temperature?

Imagine 96 small blocks. Current warms each block, heat moves between neighbours and air carries some away. Every simulated second the program adds up those effects and updates all blocks together. If current doubles and resistance stays the same, electrical heating becomes four times as large.

The calculation follows one representative row of cells connected in series, arranged on an eight-by-twelve grid. The model assumes the other parallel rows share the current equally. It cannot show a fault in every physical cell of a real pack.

## 5. How much of the model is based on measurements?

The heat capacity of 541 joules per degree comes from a published measurement on a particular 20 Ah pouch cell. I used that value throughout. Resistance, cooling, contact between cells and sensor noise are assumptions. The README separates measured values from assumptions. A measured constant alone cannot validate the whole model.

## 6. What do the three faults change?

An internal short adds heat inside one cell. A cooling failure makes a group of cells lose less heat to the air. A bad sensor makes a reading drift upward while the simulated cell can stay cool. A cooling failure under a light load may never trigger a stop.

## 7. How do you know the simulator is not cheating when you press Inject fault?

The fault button changes the scenario. The detector sees only the time and 96 readings every five seconds. It keeps the same history when the fault begins. In the demo, watch the current stay on after injection. A separate test feeds a high reading without injecting anything and still gets a stop.

## 8. How can the system warn before 60°C?

A cell that is much hotter than its neighbours gets extra points. For example, a reading of 52°C with neighbours averaging 41°C gets seven extra points and reaches the score of 59. That score is different from a thermometer reading. The same eligible cell must qualify on three consecutive samples. A measured 60°C triggers a stop immediately.

## 9. Can you really tell a bad sensor from a hot cell?

Only in limited cases. The detector checks how far a reading sits above its neighbours and how that gap changes over time. A fast or steady upward drift can raise suspicion. A real hot spot can look similar, so the 60°C rule still applies.

All 100 simulated drifts were flagged, but only 73 flags came before the stop. All 100 trucks in those tests would still have stopped. A correct diagnosis and an avoided stop are different outcomes.

## 10. What happens after a warning?

The controller cuts external current and locks the truck. A moving truck pulls over. A charging truck stays put while the depot closes its bay and the two adjacent bays where present. Neighbours move to refuge. The short can still release heat inside the isolated pack, which is why the temperature can keep climbing at zero external current.

## 11. How do you know operator timing matters?

Repeat the same short on the same truck after a restart. In one run, boost cooling early. In the next, wait until the alarm. Compare the peak temperature and seconds above 60°C in **Actions**. An earlier boost has more time to remove heat. It cannot guarantee that the cell stays below the limit. Stopping charge, rerouting and clearing bays affect different parts of the scenario.

## 12. How did you choose the detector setting without looking at the answers?

A seed is a number that recreates the same run. I used seeds 1–100 to choose among 11 scores. A setting needed early warnings in at least 95% of crossings and at least 180 seconds of median warning time. Among those, I chose the fewest false stops. Score 59 won. I froze it before testing seeds 101–500.

The same simulator produced both sets. Every test run used the higher heat and load settings, compared with just 24 of the first 100. The test covers new examples from a familiar generator.

## 13. Why does the test lab keep power flowing after a warning?

If each detector switched off its own truck, each would change the future temperature. An early stop might even prevent the crossing I need to measure. The lab gives all rules the same one-hour recording and scores when each would act. In the live depot, the truck actually responds. The lab measures warning time and false stops. It cannot count accidents prevented.

## 14. Did the tuned detector actually perform better?

It depends on what you value. In 400 held-out runs, the tuned rule warned before all 138 simulated crossings. Its median lead was 194.5 seconds, a little over three minutes. Among 262 runs that stayed below 60°C it stopped 114 times, or 43.5%.

The previous rule had 226 false stops but gave 197 seconds more median warning. Some of its alarms came before injection. The simple limit gave only 2.5 seconds of median warning but made 14 fewer false stops than the tuned rule. I would show the curve and ask how much response time the operator needs and what an unnecessary stop costs.

## 15. What would you have to change before using this on real trucks?

First I would validate the temperatures against independent pack measurements and test on vehicle histories that were kept out of development. I would add missing, stuck and low-reading sensors, ageing, uneven current sharing and multiple faults. I would measure false stops per operating hour and missed events, with uncertainty estimates.

A real system would need independent safety review and controlled hardware tests. This exercise models heating and decisions. It cannot predict a fire or establish that an automatic stop is safe.
