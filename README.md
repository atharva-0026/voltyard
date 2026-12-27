# Voltyard · EV fleet safety simulator

**[Open the live simulator](https://atharva-0026.github.io/voltyard/)** · Choose **Demo** for a 60-second tour · [Interview guide](INTERVIEW.md)

Twelve simulated electric trucks drive routes, return to the depot and charge.  
Open a truck to inspect its battery, inject a fault and watch the response.  
Compare three warning rules on the same simulated readings to see what earlier warnings cost.

![Voltyard depot with six charging trucks, live fleet statistics and the green Demo button](screenshot.jpg)

## Results at a glance

**Simulated data only.** The settings were chosen on seeds 1–100 and then frozen. The table covers 400 separate one-hour tests on seeds 101–500. In 138 tests a modelled cell reached 60°C. In 262 it stayed below that limit across the entire pack.

| Rule | Warned before crossing | Median warning time | False stops in 262 runs below 60°C |
| --- | ---: | ---: | ---: |
| Previous rule | 138/138 | 391.5 s | 226 (86.3%) |
| 60°C reading alone | 79/138 | 2.5 s | 100 (38.2%) |
| Tuned rule · score 59 | 138/138 | 194.5 s | 114 (43.5%) |

The tuned rule cut false stops by 112 compared with the previous rule and lost 197 seconds of median warning time. Against the simple limit it warned early in 59 more cases and made 14 extra false stops.

## Limitations

- These are repeatable simulations. The 60°C boundary is an exercise setting. The model has no vehicle validation and cannot predict fires.
- The previous rule sometimes fired before a fault even started. That inflates its warning time. All 100 drifting sensors caused stops with every rule.
- The test runs use hotter air and heavier loads than most tuning runs. Their scenario mix does not establish how frequent faults are in a fleet.
- The test lab keeps power flowing so every rule sees the same readings. The interactive depot cuts power on a trip. Its outcome can differ.

[Detailed results](#results-on-the-400-test-runs) · [500 runs](Voltyard-500.csv) · [Curve data](Voltyard-curve.csv) · [Equations and constants](#how-a-cell-heats-up)

## Take the tour

From the depot, tap **Demo**. In the first 30 seconds an internal short heats cell 40 in EV-02. Watch the early warning, zero current and roadside stop. The next 30 seconds start a separate run with EV-09 charging in bay 03. Watch its charger switch off and both neighbours move to refuge.

The tour changes playback speed and camera position. It uses the same detector as a manual drill. **Pause** holds the tour. **Exit demo** or Escape restores your session immediately. Finishing the minute also returns to your original fleet, including its history and speed.

For offline use, save [index.html](index.html) and open it in a modern browser with JavaScript enabled. Three.js, the scene, the simulation and the test results are embedded. The simulator can draw the scene in software when WebGL 2 is unavailable. Slower devices may render fewer frames.

## How isolation works

An instructor can start a fault. The controller cannot see that button, the injected cell, the scenario type or the model’s true temperatures. It receives 96 probe values every five seconds, with their sampling time. The controller keeps the same history when a fault starts. The physical model, the instructor’s view and the scoring code still know what happened so you can compare the reading with the simulated truth.

**Starting a fault leaves power connected.** A detector trip cuts power, latches the truck and starts the appropriate manoeuvre. On a route it pulls over. In a bay it isolates, closes that bay and the immediate neighbours, and sends parked neighbours to refuge. The relevant position is where the truck is when the detector trips. A weak fault can go undetected. The driver may finish the trip or continue charging. An operator can manually pause charging before an alarm. That is a reversible hold, separate from automatic isolation.

## Try it in two minutes

1. Open **Fleet** and choose **EV-09** while it is charging. Pick a cell or keep the default, cell 40. Choose **Inject fault → Internal short**. The current stays negative initially. Watch the card for the power trip. Current then drops to 0 A. The short may keep heating the cell after isolation.
2. Choose **Back to depot** to see the neighbouring bays clear. Return with **View fault**. Try **Actions → Boost cooling** early in one drill and late in another. Compare peak temperature and time above the exercise limit.
3. Restart and inject **Bad sensor**. Toggle **True °C / Sensor °C** and open **Charts**. A high reading may be instrument drift. Yellow **Check sensor** records a suspicion. Only the stop rule latches the truck. A suspect probe that reaches 60°C still triggers the simulated stop.
4. Try **Cooling failure** on another run. The module loses cooling, which need not cause a large temperature rise under light loads. Try a short on a moving truck to see a roadside stop.
5. Open **Test lab**. It opens on the untouched test seeds. The green split button switches between the 100 tuning and 400 test runs. **Show curve** plots useful time against false stops. Use the minus and plus buttons to inspect other settings. The live controller stays fixed at 59. **Rerun 500** recomputes the saved results entirely on your device. **Runs CSV** and **Curve CSV** export both splits.


At 1×, one wall-clock second advances 30 simulated seconds at normal frame rates. The slider changes that factor. The sun or moon icon sets the time of day and outdoor temperature without replaying skipped hours of driving. Elapsed seconds in the data keep running independently of that lighting change. The fault picker, restart confirmation and test panel suspend the live simulation. Injecting a fault resumes it. The other controls and charts stay live. Space toggles pause, F opens the fleet, R resets the view and Esc closes a panel or goes back.

## What the operator controls mean

| Control | What changes | What to watch |
| --- | --- | --- |
| Stop charging | Disconnects a charging truck before a trip and holds the bay until resumed. An automatic interlock cannot be overridden. | Negative charging current goes to zero. Less charge is stored if interrupted sooner. |
| Boost cooling | Switches on a separate simulated fan across all 96 cells. It works independently of the primary cooling system. | Heat removal rises. Peak temperature and time above the exercise limit depend on when the fan starts. |
| Reroute | Before the north fork, a moving truck can switch to the short City loop. After the fork it keeps its lane and reduces remaining demand. | Lower energy use and resistive heating for the remainder of the trip. A stopped faulted vehicle cannot be sent back out. |
| Evacuate bay | Clears an occupied bay before a trip and closes it. On an isolated bay incident this expands the automatic adjacent-bay closure to all six. | Fewer vehicles nearby, fewer charging slots and potentially longer queues. The faulted truck stays isolated. |

The incident card shows the hottest reading initially and then the flagged sensor or trip cell. The drill label and coloured map are instructor aids. On desktop the card shows first trip, measured 60°C and calculated 60°C times relative to injection. A dash means that event has not happened. The action log and data file use elapsed seconds since restart.

**Exposure** sums other trucks within 12 scene units of the isolated vehicle, once per second after a bay trip. **Cleared in** measures time from that trip until all six bays are closed and the other parked trucks have finished moving. These are proximity and timing counters. They do not estimate injury or safe distances. The current truck card shows the hottest cell now. Actions retains the highest temperature since injection, or since restart on a truck without an injection.

A restart clears incidents and history and restores 1× speed. Export first. A drill supports one injected fault at a time. Every truck has an independent detector, even when there is no injected fault.

## Why the warning tradeoff matters

Imagine a hot reading from one sensor. A nearby cell warming up supports the idea that heat is spreading. A lone probe rising much faster than its neighbours can be faulty. Both explanations can look alike for several minutes. Waiting for evidence reduces some needless stops. It also uses up time an operator could have spent responding.


## How the fleet works

Each route, pack, load, departure window and charger rate is assigned deterministically, so a restart is repeatable. The roads compress a whole delivery route into the depot view. The distinct return lanes represent City, Port and Ridge. The map is schematic. It does not model actual stopping distances or traffic laws.

- The City, Port and Ridge loops represent 0.122, 0.162 and 0.182 km per map unit with base speeds of 44, 56 and 58 km/h. The speed varies by up to 3 km/h. The north lanes extend by 0, 8 or 16 units. Payload varies from 2 to 12 tonnes.
- Nominal pack voltage is 96 × 3.2 = 307.2 V. There are 25, 28, 32 or 40 parallel strings of 20 Ah cells. Capacity is voltage × 20 Ah × strings / 1,000, from 153.6 to 245.76 kWh. All 96 visible cells represent **one monitored series string**. The other strings set current sharing and capacity. Their individual temperatures are not solved. The cylindrical artwork is a schematic symbol.
- Drive power in kW is speed × (0.94 + 0.068 × payload + route allowance) × a variable load factor. Route allowances are 0, 0.14 and 0.37 kWh/km. With distance d in scene units and zero-based truck index i, the factor is 1 + 0.18 sin(0.12d) + 0.08 cos(0.3d + i). Reduced-demand mode multiplies power by 0.78.
- Charger limits are 130, 166, 208 and 238 kW. Charging tapers as charge rises beyond 80%. Each stop has a 79–95% target and a minimum stay. Departure needs both sufficient charge and a traffic opening. A truck without a free return slot queues. Closed bays cannot admit a new charging session. A committed arriving truck that cannot divert safely shows **Held back**. It waits there until restart. Trucks already in refuge also remain there.
- Positive current draws energy, negative current charges. Pack current is 1,000 × power in kW / 307.2. Each second, charge changes by −100 × pack current / (3,600 × 20 × strings) percentage points. The pack also loses the small amount of energy used by a local short. The display averages percentages equally across all trucks, including isolated ones.

All fleet values are design assumptions. This omits pack voltage dynamics, drivetrain and charger losses, regenerative braking, accessory energy and detailed routing.

## How a cell heats up

Imagine each cell as a small block that stores heat. Current warms it, neighbours share heat and air carries heat away. Each block has a single temperature. Once per simulated second the simulator computes all 96 new temperatures from the same previous set. Heat passing between two cells is added to one and subtracted from the other.

For cell i, with time step Δt = 1 s,

    Icell = Ipack / number of parallel strings
    Qelectric = Icell² × Ri
    Qlinks = G × sum of (Tneighbour − Ti)
    Qair = Hi × (Ti − Tair)
    Tnext = Ti + Δt × (Qelectric + Qshort + Qlinks − Qair) / C

Heat rates are in watts. A temperature difference has the same numerical value in °C and K. The 8 × 12 grid has two, three or four direct neighbours per cell. No wrapping or diagonal links. The four visual trays are zones of 24 cells. The same thermal link is used across a tray boundary.

| Parameter | Value used | Basis |
| --- | --- | --- |
| C, heat capacity | 541 J/K | Measured by Lin and colleagues for a 20 Ah LFP pouch at full charge [1]. Held constant here. |
| Ri, resistance | 0.002 Ω with fixed ±16% variation | Assumed. No ageing, charge or temperature dependence. |
| G, contact conductance | 0.09 W/K per shared edge | Assumed effective link including the interfaces. |
| Hi, cooling to air | 0.20 W/K with fixed ±10% variation | Assumed. Includes surface area. Auxiliary cooling adds 0.58 W/K. |
| Outdoor air | 28 + 5 sin((minute of day − 540) × π / 720) °C | Assumed day/night profile. |
| Initial live temperatures | 32.8 + 0.36 × truck index, with ±0.6°C spread | Assumed warm start. |
| Sensor sampling | 5 s, fixed ±0.35°C bias plus ±0.22°C sample noise | Assumed bounded uniform draws. Temperatures between readings are held for the sensor display. |

The energy balance follows the lumped thermal approach [2]. Only ohmic heating and the explicit short source are represented. The explicit time step is small compared with the thermal response. Even at maximum cooling, (4 × 0.09 + 0.22 + 0.58) × 1 / 541 is about 0.0022. The temperature update does not model electrochemical runaway, smoke, fire, gas, phase changes, venting, cell destruction or the propagation of a fire between trucks.

### Three faults, three different effects

- **Internal short.** One cell gets an assumed local heat rate of 3.2² / 0.37 ≈ 27.7 W. Its maximum heat budget is its initial stored 64 Wh scaled by charge at injection. Terminal current can go to zero while this source persists [3]. This is a bounded heat-source approximation. It does not solve the electrical short circuit.
- **Cooling failure.** Air conductance falls from 0.20 to 0.018 W/K before cell variation, in the selected 24-cell zone. There is no extra heat source. After disconnection the pack may simply cool more slowly. A warning is not guaranteed.
- **Bad sensor.** Only one reading drifts high by 0.085°C/s up to +42°C. The underlying cell receives no extra heat. Switch between true and sensed temperature to see the difference.

## What the controller calculates

These are designed exercise rules. Every threshold in this section is an assumption. The controller uses the latest readings and earlier readings only. It never consults a future crossing.

### 1. Check for a drifting probe

For each cell take its reading minus the mean of its two to four direct neighbours. Call that difference the **gap**. The change in the gap over 60 seconds is its **relative rise**. If a whole group warms together, much of that common change cancels out.

The cell must be at least 3°C above its neighbours. It must also show either a relative rise of at least 3.8°C in a minute, or a sustained, nearly linear drift. Three consecutive positive checks flag that particular probe. Flags persist until restart.

For the slower pattern, the current gap must be at least 9°C. Average five gaps ending now, two minutes ago and four minutes ago. The oldest average must be at least 1.4°C. The last two-minute gain must be at least 4.45°C and no more than 0.12°C smaller than the preceding gain. That branch needs 53 samples. The card records the gap and one-minute relative rise when the flag was raised.

This tests for positive drifting sensors. A stuck, disconnected, negatively biased or intermittently failing probe and simultaneous sensor failures are outside the experiment. A real hot spot can also rise faster than its neighbours.

### 2. Decide whether to stop

- **Hard limit.** Any measured value of 60°C or more immediately trips on that sample, including a suspect reading. I kept this conservative fallback because the simulated drift test cannot prove a cell is cool. Its cost is included in the results.
- **Early stop.** An unflagged probe must rise by at least 0.20°C in 60 seconds, be at least 2°C above the pack mean, or read at least 59°C. For an eligible sample, the score is the reading plus 0.7 times the part of the neighbour gap over 1°C. That extra gap is limited to 12°C. Ineligible samples score zero.
- Three consecutive five-second samples on the **same cell** must reach a score of 59. The score includes a local temperature difference. A score of 59 does not require a reading of 59°C. A suspect probe cannot cause this early stop while flagged. The hard limit still applies.
- A trip cuts external current and latches the simulated truck. A drift flag on its own is advisory. No attempt is made to infer a positive fault from the instructor’s choice.

### 3. Compare against the previous detector and a simple limit

The **previous** rule looks for a reading at least 4°C above the pack mean, or at least 48°C with a rise of 0.40°C in a minute. It needs three consecutive qualifying samples on one cell. The **60°C only** rule trips at the first reading at or above 60°C. All three see the same samples. The previous rule is the temperature detector from the earlier release. Its separate injection-triggered interlock has been removed.

## How the 500 trials work

Each seed produces one hour of temperature history for one pack. The three detectors and the full curve use that same history. The benchmark keeps current flowing even after a warning so the physical crossing can be measured consistently. The depot reacts to trips, so the outcome of a live drill can differ from the benchmark.

- **Tune on seeds 1–100.** There were 25 trials each for healthy operation, short, cooling loss and sensor drift, in that order repeated. During development the slower drift check initially flagged two genuine shorts. I tightened its minimum two-minute gain from 4.2 to 4.45°C and its tolerance from 0.33 to 0.12°C using only these seeds.
- I tried scores 46, 48, 50, 52, 53, 54, 55, 56, 57, 58 and 59. Settings had to warn before at least 95% of true crossings and give at least 180 seconds of median lead. Of the qualifying settings I picked the fewest false stops, then the longer median lead. Those selection criteria are exercise choices. Score **59** won with 27 false stops in 72 non-events, 28 of 28 crossings warned early and a median lead of 202 seconds. The previous rule had 52 false stops and a 426-second median. The 60°C rule had 25 false stops and a −3-second median.
- **Test on seeds 101–500.** The rule and score were frozen first. There were 100 trials per scenario. Alternative scores are plotted for comparison only. The lab checks that only the first 100 ordered seeds are used for selection.
- **The test set is hotter.** The existing generator adds 4°C of air temperature and 6 A per cell for every seed greater than 76. That affects 24% of the tuning runs and all 400 test runs. I preserved this behaviour for reproducibility. Comparing rules on the same seeds is fair. Differences between the two splits also reflect a different mix of loads and temperatures.
- The base air range is 29–40°C and the base current scale is 26–41 A per cell. Starting temperature is air plus 1–6°C with spatial variation. The current reverses every 240 seconds. Onset ranges from 120 through 239 seconds. A healthy control has a placeholder onset and no injected fault.
- Current magnitude equals the scale times (0.90 + 0.14 sin(phase + t/147) + 0.08 sin(t/47 + phase)). The phase is 6.28 times a seeded draw between 0 and 1. Short resistance varies from 0.31 to 0.50 Ω with a 54 Wh budget. Drift varies from 0.04 to 0.12°C/s. These are synthetic assumptions.
- The random generator multiplies a 32-bit state by 1,664,525, adds 1,013,904,223, keeps the low 32 bits and divides by 2³². The scenario seed is 123456 + 7919 times the run number. Cell and sensor seed is 101 times the run number plus 11.

## Results on the 400 test runs

A **physical event** means at least one calculated cell reached 60°C during the hour. A **false stop** means the rule tripped in a run with no physical event. A simulated defect can be genuine and still count as a false stop for this specific target. The count includes all suspect-sensor stops. An alarm in one run counts once.

**Lead** is the first physical crossing time minus the first alarm time. Positive is early and negative is late. The median covers detected crossing runs. A missed event means no alarm at any time. An alarm at or after the crossing is not an early warning.

| Test result | Previous rule | 60°C only | Tuned |
| --- | ---: | ---: | ---: |
| Warned before crossing | 138/138 | 79/138 | 138/138 |
| Missed entirely | 0 | 0 | 0 |
| Median signed lead | 391.5 s | 2.5 s | 194.5 s |
| False stops | 226/262 | 100/262 | 114/262 |
| False-stop percentage | 86.3% | 38.2% | 43.5% |
| Healthy controls stopped | 64/100 | 0/100 | 0/100 |
| Non-event cooling runs stopped | 62/62 | 0/62 | 14/62 |
| Drift runs stopped | 100/100 | 100/100 | 100/100 |
| Alarms before fault onset, excluding healthy runs | 18 | 0 | 0 |

**The tradeoff got worse in two ways.** The tuned detector lost 197 seconds of median lead compared with the previous detector. It also produced 14 more false stops than the simple 60°C rule. The previous rule alarmed before fault onset in 12 of the 138 physical events. Even when those 12 are removed from all three rules, the median leads on the remaining 126 events are 389.5, 2 and 198.5 seconds respectively.

All 100 shorts and 38 cooling failures crossed the physical limit. Tuned median lead was 175.5 seconds on the shorts and 242.5 on the cooling crossings. The detector flagged the right probe in all 100 drift runs, with a median delay of 60 seconds from injection. No other trial had a probe flag. **Only 73 flags came before the stop.** The other 27 came after the early rule had tripped. The 73 already flagged probes subsequently reached the hard limit. This is why recognizing drift did not prevent those 100 stops. In this data, 41 of the 114 false stops came through the early rule and 73 through the hard limit.

The tuned false-stop percentage rose from 37.5% in tuning to 43.5% in testing. Median lead fell from 202 to 194.5 seconds. The experiment uses only simulated positive drift and simulated temperatures. These findings cannot establish performance on real vehicles.

## How to read the curve and files

On the curve, higher means more advance warning. Farther left means fewer false stops. Every point on the connected line is an early score. Orange and blue show the two separate comparators. The green ring is the frozen score. The practical choice depends on the cost of stopping a truck and the time needed to respond. The exercise does not estimate those costs.

- **Voltyard-500.csv** contains all 500 simulated trials with a split column. Times are seconds from trial start. A value of −1 means no event. Truth is the physical crossing. Legacy and threshold are comparator times. Columns s46 to s59 are the first stop times for the tested scores. Sensor is the drift flag time and suspect is its cell number, with zero meaning none. The gap and relative rise fields describe that first flag. An empty lead indicates no paired alarm and physical event. Scenario settings for inactive fault types are unused.
- **Voltyard-curve.csv** gives totals for 11 scores plus both baselines for each split. The selected column marks the frozen rule. Choose **Show curve** in the test lab to see the plot.
- **Charts → Export CSV** saves the selected truck’s last 3,600 records at most, including events, snapshots and ten-second samples. After the limit the oldest 100 rows are trimmed together. An event can share a timestamp with a regular reading. The chart shows up to 30 minutes. The solid temperature line tracks the current physical maximum. The dashed line tracks the highest reading. Orange marks injection and green marks the detector stop. The red reference is 60°C.
- The truck file records the injected cell during a drill and the hottest physical cell otherwise. Stop time and reason identify the actual power cut. Probe flag time, suspect cell, gap and relative rise describe a separate diagnosis. Early time is blank on a hard-limit-only trip. Detector times are seconds since restart. A blank means unseen. Incident age and high-temperature duration start at injection. Exposure and all-bays-clear time start at a bay trip.

## Checks and remaining limitations

- In three EV-09 drills using cell 40, the scenario began 90 simulated seconds after restart. Starting current was −423.18 A. The short tripped 375 seconds after injection and the calculated cell reached 60°C after 701 seconds. The bad sensor was flagged after 55 seconds and the 60°C reading cut power after 295 seconds. The cooling failure had no trip during the next 900 seconds. The pack remained on charge. This is one consequence of removing the injection shortcut.
- Across 120 separate short drills on 12 trucks at ten schedule positions, the measured rules tripped 330–500 seconds after injection. At trip time 55 were in bays and 65 on roads. The 68 occupied neighbouring bays reached refuge. Current stayed at zero in the next 450 seconds on each affected truck. A separate high reading without an injection also latched the truck. An empty detector decision did not.
- A full simulated day without injected faults completed 16 or 17 trips per truck. Fleet mean charge varied from 58.3% to 76.4% in ten-second samples. Traffic can queue after closures. No real road or battery system was tested.
- The 500-run replay reproduced the included table and curve. Independent checks recomputed the 26 plotted and baseline rows from the trial data and matched the original 100 runs on physical peaks, crossing times and both comparator times. Desktop and narrow-screen layouts were reviewed with the offline renderer.
- Prior exports named Voltyard-100-runs.csv and Voltyard-EV-10.csv describe the earlier release. The old EV-10 log used immediate isolation. Use the new Test lab and truck exports for this version.


## Sources and boundaries

1. Jie Lin, Howie N. Chu, Charles W. Monroe and David A. Howey, [Anisotropic thermal characterisation of large-format lithium-ion pouch cells](https://arxiv.org/abs/2112.09768). The 541 J/K heat capacity and 20 Ah reference size come from this experiment. The measured properties do not validate this pack layout or its contacts.
2. [PyBaMM thermal models, lumped model and heat sources](https://docs.pybamm.org/en/stable/source/examples/notebooks/models/thermal-models.html). Reference for heat storage, resistive losses and exchange with ambient air. Voltyard implements its own simplified equations.
3. US Department of Energy, [Implantation, Activation, Characterization and Prevention/Mitigation of Internal Short Circuits in Lithium-Ion Cells](https://www.energy.gov/sites/prod/files/2014/03/f10/es142_sriramulu_2012_p.pdf), slide 3. Background on why a local short can persist despite external isolation.

The links are optional reading. All other constants, operating limits, operator behaviours and scenarios are assumptions for the exercise. No production battery management system, sensor logs or manufacturer calibration were used.
