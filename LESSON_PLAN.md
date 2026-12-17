# 20-Day Rocketry Unit

**Courses:** Principles of Engineering (POE), Engineering Design and Development (EDD); optional collaboration with Physics and AP Physics
**Teams:** groups of 2-3 with assigned roles (team leader, technician, scribe, safety officer); pilot: 10 students, 5 rockets
**Motors:** Estes 18 mm B6-4 and C6-5 (total liftoff weight, including motor, must stay under 113 g)
**Process:** PLTW engineering design process (design brief, concept sketches, decision matrix, post-analysis)
**References:** Stine, *Handbook of Model Rocketry*; Estes Education units (see [CURRICULUM_ALIGNMENT.md](CURRICULUM_ALIGNMENT.md))

## Essential Questions

- How accurately do simulation and calculation predict the motion of a model rocket? (Estes Launchpad Kinematics)
- How do body tube dimensions, mass distribution and fin configuration affect stability and altitude? (Estes Engineering Estes Rockets Level 2)
- How do different methods of measuring altitude compare in accuracy and practicality? (Estes Angles and Altitudes)

## Standards (NGSS)

- HS-PS2-1: Analyze data to support the claim that Newton's second law describes the relationship among net force, mass and acceleration
- HS-ETS1-1: Define criteria and constraints
- HS-ETS1-2: Break a complex problem into smaller solvable parts
- HS-ETS1-3: Evaluate a solution based on prioritized criteria and trade-offs
- HS-ETS1-4: Use computer simulation to model solutions
- CCSS.MATH HSS.ID.B.6: Represent data on two quantitative variables on a scatter plot and describe how they are related
- Science and Engineering Practices: developing models; analyzing data; using mathematics and computational thinking; constructing explanations with Claim-Evidence-Reasoning (CER)

## Daily Schedule

### Phase 1: Rocketry foundations (Days 1-4)

| Day | Topic | Activities | Product |
|---|---|---|---|
| 1 | Launch the challenge and safety | Present design brief (criteria, constraints, 113 g limit, motor choice). Review NAR Model Rocket Safety Code. Balloon-rocket challenge on a string to introduce the design process (Ask, Imagine, Plan, Create, Improve). | Signed safety contract, design brief, Ask Table 1 and 2 |
| 2 | Forces, propulsion and G-forces | Stine reading: motor codes, impulse, thrust curves. Newton's laws and G-forces; modify the balloon rocket with penny payloads and compare time to travel 1 ft. | Notebook calculations |
| 3 | Kinematics and thrust-to-weight | Thrust = total impulse / burn time. Net force = thrust - weight; a = F/m. Powered ascent and coast phase with kinematic equations (B6-4 burns about 0.8 s). | Practice calculations |
| 4 | Stability, recovery and OpenRocket intro | Center of gravity vs center of pressure, fins, drag; parachute sizing. Model a baseline Alpha III in OpenRocket. Analyze simulation data: payload mass vs apogee, graph, short CER. | Baseline simulation, graph, CER |

### Phase 2: Design (Days 5-9)

| Day | Topic | Activities | Product |
|---|---|---|---|
| 5 | Concept sketches | Each student sketches 3+ rocket concepts (body tube, nose cone, fins, sensor bay). | Concept sketches |
| 6 | Decision matrix | Weighted criteria (mass, stability, altitude, printability, payload room). Teams choose a design. | Decision matrix |
| 7 | OpenRocket design, prediction and experiment plan | Build chosen design. Record predicted apogee, max speed and stability margin. Write hypothesis, variables, data to collect and analysis method. Teams share plans for peer feedback. | Prediction sheet, experiment plan |
| 8 | Fusion 360: nose cone and fins | Parametric design of nose cone and fins. | CAD files |
| 9 | Fusion 360: centering rings and engine block | Fit 18 mm motor tube and body tube. Add sensor bay features and static-port holes. | CAD files |

### Phase 3: Build and test (Days 10-14)

| Day | Topic | Activities | Product |
|---|---|---|---|
| 10 | Slice and print | Slice in PETG or ASA. Print nose cones, fins, rings, engine blocks. | Printed parts |
| 11 | Soldering I | Solder headers to the RP2040-Zero. Breadboard test of ADXL345 and BMP180. | Working breadboard |
| 12 | Soldering II | Solder sensors and battery connector to prototype board. | Sensor pack |
| 13 | Firmware and ground test | Upload logging code. Verify sensor readings and data download. Practice measuring altitude with the Mini AltiTrak and trigonometry. | Test data, practice altitude estimates |
| 14 | Assembly and quality control | Glue fins, rings, motor mount and shock cord. Weigh rocket, check CG and mass limit. Peer quality-control check, then teacher sign-off. Pre-launch calculations and error considerations. | Finished rocket, QC checklist |

### Phase 4: Launch (Days 15-17)

| Day | Topic | Activities | Product |
|---|---|---|---|
| 15 | Pre-flight review | Final predictions. Safety inspection. Assign launch roles (range safety, launch control, trackers, recorder). | Pre-flight checklist |
| 16 | Launch day | Pre-assigned launch order. Fly rockets. Ground trackers record altitude estimates with the Mini AltiTrak. Retrieve sensor data. Record video of each launch. | Flight data |
| 17 | Backup launch and repairs | Re-fly or repair as needed. | Second flight data |

### Phase 5: Analysis and presentation (Days 18-20)

| Day | Topic | Activities | Product |
|---|---|---|---|
| 18 | Data analysis | Plot altitude and acceleration. Compare simulated, calculated and measured apogee. Graph mass vs apogee across teams. Identify anomalies. | Graphs |
| 19 | Post-analysis and CER | Explain differences between prediction, sensor data and ground-tracker estimates. Recommend design changes. Build a CER slide deck. | Post-analysis report, CER slides |
| 20 | Presentations and quiz | Teams present CERs (4 minutes plus 2-3 minutes of questions). Class quiz. | Presentation, quiz |

## Assessments

- Design brief and concept sketches (Days 1-5)
- Decision matrix (Day 6)
- OpenRocket prediction accuracy and reasoning (Day 7)
- Fusion 360 files and print quality (Days 8-10)
- Soldering and electronics checklist (Days 11-13)
- Peer quality-control check and launch role performance (Days 14-16)
- Post-analysis report (Day 19)
- CER presentation scored on a 25-point rubric (slide organization, claim, evidence, reasoning, engagement and delivery; adapted from Estes) (Day 20)
- Short multiple-choice quiz on mass, acceleration, altitude, simulation and altimeters (Day 20)

## Differentiation and Extensions

- Roles rotate so every student builds, codes and analyzes.
- Visual step-by-step guides and checklists for building, soldering and launching.
- Small-group sessions for students who need extra help, and peer pairing.
- Sentence frames and word walls for English learners.
- Extensions: guest speakers or virtual visits with aerospace engineers; career research reports; advanced simulation; second flight with different ballast or motor; calculate drag from sensor data; add more sensors.

## Safety

Follow the NAR Model Rocket Safety Code at all times. Use only commercially manufactured Estes motors with a launch controller, an electrical interlock and a safe launch area. Students never modify motors. Check local and state regulations and notify site leadership before launching.
