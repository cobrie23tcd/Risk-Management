# Risk Management and Safety Assessment Systems — 2025 Solutions

This revision solution answers all four offered questions. In the examination, select three questions as instructed.

## Q1 — Project risk management

### (a) Gantt/critical-path limitations and quantitative alternatives

#### Limitation of a Gantt chart from a risk-management perspective

A Gantt chart is normally based on a single, deterministic estimate for each activity. The critical path then identifies the path with the longest planned duration, but this does **not** answer:

- how likely the planned duration is;
- how much a duration might increase or decrease;
- which risks could delay each activity;
- which near-critical paths may become critical;
- whether several risks are correlated; or
- how much cost or schedule contingency is required.

The planned critical path is therefore a point estimate rather than a representation of uncertainty. It can also become misleading if dependencies, resources, progress or risk exposure change during the project.

#### How a costed risk register addresses the limitation

A costed risk register explicitly connects an event to its cause, consequence, likelihood, impact, owner and treatment. It converts a qualitative risk score into financial exposure, allowing the project manager to:

1. identify risks affecting cost and schedule;
2. estimate a pessimistic impact assuming the event occurs;
3. calculate expected exposure as:

\[
\text{Expected exposure}=\text{Probability or risk magnitude}\times\text{Potential impact}
\]

4. compare expected loss with mitigation cost;
5. select and justify contingency; and
6. identify residual risk after mitigation.

Risks should be linked to project activities, especially critical-path activities. This addresses the Gantt chart's lack of an explicit risk explanation and gives owners, actions and a financial basis for prioritisation. However, a register remains dependent on the quality of the estimates and the assumed likelihoods.

#### How Monte Carlo simulation addresses the limitation

Monte Carlo simulation replaces single activity durations with probability distributions. Repeated trials sample durations and, where modelled, costs and correlations, then recalculate the complete network. The result is a distribution of total project duration and cost rather than one answer.

It provides:

- a probability of meeting a target date;
- P50, P80 or P90 completion dates;
- a quantitative contingency requirement;
- the probability that individual paths become critical;
- visibility of extreme outcomes; and
- the combined effect of multiple uncertainties.

Monte Carlo improves the Gantt/critical-path model by showing uncertainty, but it does not replace sound risk identification, treatment or ownership. Its outputs are only as reliable as its input distributions.

### (b) Benefit of a tornado diagram

A tornado diagram is a sensitivity-ranking tool. Each uncertain input is varied between an agreed low and high value while the others are held at their baseline. The horizontal bars show the corresponding change in cost or duration, normally ordered with the largest effect at the top.

Its principal advantage over a Monte Carlo output is **actionability**: it identifies which individual inputs or risks cause the greatest movement in the project outcome. This allows the project manager to:

- direct investigation, design work or data collection to the dominant uncertainties;
- prioritise mitigations with the greatest potential benefit;
- challenge assumptions with weak evidence; and
- explain the key drivers to a sponsor without interpreting a probability distribution.

A Monte Carlo result shows the combined overall uncertainty and confidence of the forecast but can obscure which inputs are driving the result. Tornado analysis therefore complements, rather than replaces, simulation. It is especially useful before and during a project when management must decide where to intervene.

### (c) Earned Value limitations

#### Predicting completion time and cost

Earned Value (EV) integrates planned value, earned value and actual cost, providing schedule and cost performance indices and trends. Its limitation is that an EV extrapolation assumes future performance will resemble past performance. It does not automatically account for:

- future risks or approvals that have not yet occurred;
- a changing critical path;
- resource constraints;
- one-off early delays;
- learning curves or later productivity improvements;
- non-uniform rates of expenditure; or
- the statistical uncertainty of the remaining work.

Schedule performance indices can also become misleading late in a project as EV approaches the full budget. EV is a useful performance indicator, not a probabilistic completion forecast by itself.

#### Mitigating risk

EV detects a variance or adverse trend, but it does not identify the cause, likelihood, consequence or suitable response. It therefore:

- cannot by itself select a mitigation;
- does not assign a risk owner;
- does not show residual risk or secondary risks;
- may prompt reaction after damage has already occurred; and
- can confuse spending on a planned mitigation with cost underperformance if the work is not properly baselined.

EV should be used together with a risk register, critical-path analysis, trend review and forward-looking risk assessments. A variance is the symptom; analysis is still required to find and treat the risk.

---

## Q2 — Three-point schedule and delivery-window risk

The course method treats the risk score as a magnitude relative to the maximum matrix score:

\[
\text{Risk magnitude}=\frac{\text{Impact}\times\text{Likelihood}}{25}
\]

The pessimistic duration is therefore multiplied by the risk magnitude to obtain \(t_m\). The optimistic duration is \(0.75t_m\). Both durations are rounded **up** to the nearest whole day as instructed.

\[
t_e=\frac{t_o+4t_m+t_p}{6},
\qquad
\sigma^2=\left(\frac{t_p-t_o}{6}\right)^2
\]

### (a) Optimistic, most-likely and pessimistic times

For example, Activity A has:

\[
\text{Magnitude}=\frac{3\times5}{25}=0.60
\]

\[
t_m=\lceil30(0.60)\rceil=18\text{ days}
\]

\[
t_o=\lceil18(0.75)\rceil=14\text{ days}
\]

| Activity | Impact × likelihood | Risk magnitude | \(t_p\) | \(t_m=\lceil t_pM\rceil\) | \(t_o=\lceil0.75t_m\rceil\) |
|---|---:|---:|---:|---:|---:|
| A | 15 | 0.60 | 30 | 18 | 14 |
| B | 12 | 0.48 | 25 | 12 | 9 |
| C | 4 | 0.16 | 41 | 7 | 6 |
| D | 16 | 0.64 | 10 | 7 | 6 |
| E | 9 | 0.36 | 5 | 2 | 2 |
| F | 10 | 0.40 | 27 | 11 | 9 |
| G | 8 | 0.32 | 42 | 14 | 11 |
| H | 9 | 0.36 | 23 | 9 | 7 |
| I | 16 | 0.64 | 15 | 10 | 8 |
| J | 6 | 0.24 | 5 | 2 | 2 |

### (b) Expected activity times and project critical path

| Activity | \(t_o\) | \(t_m\) | \(t_p\) | \(t_e\) days | Variance, days² |
|---|---:|---:|---:|---:|---:|
| A | 14 | 18 | 30 | 19.33 | 7.11 |
| B | 9 | 12 | 25 | 13.67 | 7.11 |
| C | 6 | 7 | 41 | 12.50 | 34.03 |
| D | 6 | 7 | 10 | 7.33 | 0.44 |
| E | 2 | 2 | 5 | 2.50 | 0.25 |
| F | 9 | 11 | 27 | 13.33 | 9.00 |
| G | 11 | 14 | 42 | 18.17 | 26.69 |
| H | 7 | 9 | 23 | 11.00 | 7.11 |
| I | 8 | 10 | 15 | 10.50 | 1.36 |
| J | 2 | 2 | 5 | 2.50 | 0.25 |

All complete paths are:

| Path | Expected duration |
|---|---:|
| A–B–E–H–J | 49.00 days |
| A–C–F–H–J | 58.67 days |
| A–C–G–I–J | 63.00 days |
| A–D–I–J | 39.67 days |

Therefore:

\[
\boxed{t_{e,\text{proj}}=63.0\text{ days}}
\]

and the expected critical path is **A–C–G–I–J**. When merged, H finishes through its later predecessor by day \(56.17\), I finishes by day \(60.50\), and J finishes by day \(63.00\).

### (c) Confidence of completion by \(t_e+5\) days

Only critical-path activities contribute to the project variance in this calculation:

\[
\sigma_p^2=7.11+34.03+26.69+1.36+0.25=\boxed{69.44\text{ days}^2}
\]

\[
\sigma_p=\sqrt{69.44}=8.33\text{ days}
\]

The requested deadline is:

\[
t_s=63+5=68\text{ days}
\]

\[
z=\frac{68-63}{8.33}=0.60
\]

From the supplied cumulative normal table:

\[
\Phi(0.60)=0.7257
\]

Therefore:

\[
\boxed{P(T\leq68)=72.57\%}
\]

The project has approximately 72.6% confidence of finishing no later than \(t_e+5\). This is good as a one-sided deadline probability, but it is incomplete for a perishable deliverable that must also avoid arriving too early.

### (d) Probability of completion within \(t_e\pm5\) days

The acceptable interval is day 58 to day 68:

\[
z_{lower}=\frac{58-63}{8.33}=-0.60
\]

\[
z_{upper}=\frac{68-63}{8.33}=+0.60
\]

By symmetry:

\[
\Phi(-0.60)=1-\Phi(0.60)=0.2743
\]

\[
P(58<T<68)=0.7257-0.2743
\]

\[
\boxed{P(58<T<68)=0.4514=45.14\%}
\]

This means there is:

- 27.43% probability of completing more than five days early;
- 45.14% probability of completing inside the window; and
- 27.43% probability of completing more than five days late.

### (e) Evaluation of the proposed day-63 to day-68 window

The proposed interval is \(63\leq T\leq68\):

\[
z_{lower}=0,\qquad z_{upper}=0.60
\]

\[
P(63<T<68)=\Phi(0.60)-\Phi(0)
\]

\[
\boxed{P(63<T<68)=0.7257-0.5000=0.2257=22.57\%}
\]

Thus, shifting the lower boundary to the mean has **halved** the chance of hitting the original window. There is:

- a 50% chance of completing before day 63;
- a 22.57% chance of completing in the proposed window; and
- a 27.43% chance of completing after day 68.

This is generally a poor strategy for the project if early completion cannot be used. The later start of the window removes the left half of the previous delivery range without protecting against the late tail. It is only attractive if the product can be completed early and delivery can be independently scheduled, with sufficient safe storage. A better negotiation would seek a later window centred on a more conservative percentile, for example around the predicted P80 date, or increase schedule controls on the critical path A–C–G–I–J.

---

## Q3 — Emerging materials and 3D metal printing

### (a) Four major powder-based 3D metal-printing hazards

#### 1. Inhalation and dermal exposure to fine powder

Titanium and aluminium powders can contain particles only several micrometres in diameter. Airborne powder can be inhaled deeply into the lungs, contact the eyes or skin, and transfer contamination around the building. Both the direct material properties and uncertainty over chronic exposure must be considered.

**Controls:** closed transfer, an inert-gas glove box or sealed powder-handling station, local extraction, controlled wet wiping rather than dry sweeping or compressed air, restricted access, appropriate respirator, coveralls, gloves and eye/face protection, hygiene facilities, exposure monitoring and health surveillance where required.

#### 2. Combustible-dust fire or explosion

Bulk Ti and Al may not behave as readily combustible solids, but a suspended cloud has very high surface area and can ignite explosively. A spark, hot work, damaged equipment or electrostatic discharge may be sufficient, and aluminium or titanium fires cannot always be tackled as ordinary fires.

**Controls:** minimise cloud formation, bond and earth conductive equipment, use antistatic tools and flooring, eliminate ignition sources, classify the hazardous area, use appropriately ATEX-rated equipment, maintain a low-oxygen inert build atmosphere, provide separation/segregation and use a suitable Class D response capability. ATEX product and workplace requirements and an explosion-protection assessment should inform the design.

#### 3. Filter, build-chamber or waste ignition

Fine powder and process soot accumulate in filters and waste containers. They may self-heat or reignite, and contaminated filters can represent an explosive or fire hazard during service or disposal.

**Controls:** keep used filters and reactive residue contained under inert conditions until safely passivated by an approved procedure, inspect and maintain filtration, prevent incompatible mixing, define filter-change procedures, isolate the equipment before maintenance, use sealed labelled containers, and send hazardous waste to an authorised service.

#### 4. Argon asphyxiation

Argon is used to reduce oxygen in the build chamber and handling system. Leaks or poor ventilation can displace oxygen in the room without smell or warning, causing collapse within a few breaths.

**Controls:** segregated limited-access enclosure, oxygen-depletion sensors with alarms at suitable heights and as personal monitors, active ventilation with adequate air changes, external gas storage and secure supply lines, emergency egress, no lone work, a buddy system, gas-leak checks and training. No rescue should place another person in the same atmosphere without suitable equipment and procedures.

The high-power Class 4 laser is an additional major hazard: fully enclose and interlock it, reducing operator exposure to a Class 1 system during normal operation, and control maintenance access using the laser-safety procedure.

### (b) Post-processing risks and hierarchy-of-controls management

Hazard precedence should be:

1. eliminate the hazard;
2. substitute or design it out;
3. use engineering controls;
4. use administrative controls; and
5. use PPE as the final layer.

| Post-process and risk | Hazard reduction and management |
|---|---|
| **Component clean-down:** retained reactive powder can become airborne or ignite; contamination may spread outside the controlled area. | **Eliminate:** design the build so powder drains internally; specify safe unpacking and cleaning. **Engineering:** clean in an enclosed/negative-pressure inert station with suitable extraction and antistatic tools. **Administrative:** approved sequence, permit, contamination check, no compressed air or dry sweeping, housekeeping and waste record. **PPE:** antistatic clothing, suitable gloves, eye protection and respirator. |
| **Wire EDM:** electrical shock, pinch/crush risk, splashing dielectric, hot conductive waste, aerosol and contaminated slurry. | **Eliminate/reduce:** minimise removal volume and support by design. **Engineering:** enclosed, interlocked machine, electrical maintenance and guards, sealed collection of dielectric and sludge, local extraction. **Administrative:** authorised operators, isolation/lockout, fluid and waste checks. **PPE:** face/eye protection, chemical-resistant gloves and protective clothing appropriate to the task. |
| **Grinding or abrasive removal:** ejected fragments or wheel breakage, entanglement, sharp supports, hot particles, fine dust, ignition and silica/metal contamination. | **Eliminate/substitute:** redesign to reduce scaffolds or use a lower-energy process. **Engineering:** guards, correct rated wheel, emergency stop, dust collection, interlocked extraction and safe clamping. **Administrative:** inspection, wheel/tool condition, hot-work controls, controlled area and competent supervision. **PPE:** face shield and safety glasses, hearing protection, gloves where compatible with entanglement controls, respirator and protective clothing. |
| **Titanium or aluminium dust accumulation after cutting/grinding:** fire/explosion, respiratory exposure and contamination. | **Eliminate/reduce:** avoid dry abrasion and process only clean, powder-free parts. **Engineering:** capture at source, explosion-rated extraction where required, bonding and safe spark control, non-combustible/appropriate vacuuming. **Administrative:** frequent cleaning inspection, ignition-source control and segregation. **PPE:** use only as a back-up to engineering controls. |
| **Manual handling of components/build plates:** cuts, trapped fingers, back injury or dropping the hot/heavy item. | **Eliminate/reduce:** handles, lifting points and lighter fixtures. **Engineering:** hoist, lifting jig, edge protection and guarded access. **Administrative:** lifting plan, cooling verification, two-person/team lift and planned route. **PPE:** heat-resistant, cut-resistant and safety footwear. |

The important point is not merely to list PPE. PPE is the least reliable layer because it depends on correct selection, fit, inspection and human behaviour. Controls must be verified, documented and reviewed after any process or material change.

### (c) Lessons from asbestos for nano-cooling fluids

Asbestos was a useful insulator and reinforcement material, but utility was confused with safety. Hazard evidence existed long before effective global elimination, while industrial and economic interests delayed action. Fibres could be inhaled, remain in the body and produce disease with a long latency. The consequences included asbestosis, lung cancer and mesothelioma, continuing occupational exposure and major remediation and compensation liabilities.

The relevant lessons are:

1. **Do not assume “new” means safe.** Performance advantages do not establish toxicological safety.
2. **Physical form matters.** Particle size, length-to-width ratio, rigidity, agglomeration, solubility and biopersistence can control toxicity. A nanomaterial may behave differently from the same bulk substance.
3. **Chronic and delayed effects must be considered.** Short-term testing and absence of immediate symptoms are not proof of safety.
4. **Apply the precautionary principle.** Contain exposure and restrict manufacture/use while uncertainty remains, particularly for fibrous or persistent particles.
5. **Control the full life cycle.** Include synthesis, transport, formulation, leakage, maintenance, spills, filter replacement, wear, disposal and decommissioning.
6. **Use safety-by-design.** Prefer liquid-borne, immobilised or less persistent formulations where performance permits; design sealed systems and extraction for foreseeable release.
7. **Characterise and monitor.** Establish particle chemistry, shape, size distribution and release potential; monitor workplace air and review health effects.
8. **Require independent evidence.** Separate scientific assessment from commercial claims, retain transparent data and permit external scrutiny.
9. **Plan for change.** Update risk assessments when material grade, supplier, concentration or process changes.
10. **Recognise the governance issue.** Clear regulation, enforcement and exposure limits are needed because the cost of prevention is normally far lower than the future health and liability cost.

For nano-cooling fluids, a practical programme would include a material inventory and Safety Data Sheet, sealed filling and draining, task-specific exposure assessment, spill and disposal procedures, release/compatibility testing, worker training, maintenance inspection and an active review of emerging toxicology. Lack of evidence should be treated as uncertainty, not evidence of no hazard.

---

## Q4 — Hazard analysis, standards and consumer protection

### (a) HAZOP and its use in a final-year/research project

A **Hazard and Operability Study (HAZOP)** is a structured team review of a defined process. The design is divided into **nodes**, each with an intended function. At every node, guide words are applied to relevant parameters to identify deviations, causes, consequences, existing safeguards, residual risk and recommendations.

Common guide words include:

- **No / None:** the intended action does not occur;
- **More / Less:** a parameter is above or below intention;
- **As well as:** an additional material or action occurs;
- **Part of:** composition or quantity is incomplete;
- **Reverse:** the direction is opposite; and
- **Other than:** an unintended operation occurs.

For an MAI or research project:

1. define the boundaries and intended operation;
2. obtain a P&ID, functional diagram, process sequence or prototype layout;
3. identify nodes and operating parameters;
4. involve design, user and safety expertise;
5. apply guide words systematically;
6. record cause–deviation–consequence–safeguard–action;
7. rank the residual risk;
8. assign every action an owner and date; and
9. verify closure and repeat the study after a material design change.

**Example — laboratory cooling-fluid loop:** one node is the pump-to-heat-exchanger loop. Applying **Less Flow** could identify a blocked filter or air lock. Consequences may be overheating, pressure rise or damaged electronics. Existing safeguards might include a temperature interlock. Recommendations could add independent over-temperature shutdown, flow monitoring, a relief path and a tested shutdown procedure. **As Well As Nanoparticles** could prompt consideration of contamination of the air or surfaces after a leak.

HAZOP is most powerful once the concept is sufficiently mature to describe intended parameters. At an early concept stage it may be too detailed and HAZID is more suitable.

### (b) HAZID, FMEA and Fault Tree selection

The methods are not interchangeable. The appropriate technique depends on the design maturity, the question being asked and available data.

#### HAZID

HAZID is a broad, structured, usually qualitative identification workshop. It uses guidewords/categories to examine hazard, cause, consequence and existing safeguards.

It is appropriate:

- early in a project;
- when multiple types of hazards must be found;
- before a detailed design exists;
- for interfaces with people, environment, location and operations; or
- when the aim is to produce an initial hazard register.

Its weakness is that detail and completeness depend on the team, scope and consistent definition of hazard/cause/consequence. It is less good at modelling precise failure combinations or quantifying top-event probability.

#### FMEA

FMEA is a bottom-up, component or function-centred analysis. For each credible failure mode it records causes, local and system effects, detectability, controls and commonly severity/likelihood/detectability rankings.

It is appropriate when:

- the design and component functions are known;
- specific equipment reliability is critical;
- the team needs to compare design or maintenance changes;
- control hardware, sensors or a mechanical subsystem is under review.

Its weakness is that it analyses one item at a time and can miss hazards without component failure, external events, software interactions or human/process deviations. Common-cause and combination failures can also be difficult to represent.

#### Fault Tree Analysis (FTA)

FTA starts with a defined undesired **top event** and works deductively downward to identify the combinations of causes. AND and OR logic can demonstrate redundancy and, with valid failure probabilities, estimate the probability of the top event.

It is appropriate when:

- a severe accident has already been defined;
- the important question is “what combinations cause this?”;
- redundant safeguards or common causes must be evaluated;
- quantitative reliability data are available; or
- compliance requires an explicit top-event frequency.

Its weakness is that it does not discover every possible top event, and incorrect scope or unreliable input data can create false precision.

**Selection rationale:** use HAZID to establish the hazard landscape, HAZOP for deviations in a mature process, FMEA for component failure modes, and FTA for a small number of high-consequence events requiring causal or quantitative analysis. These are complementary layers rather than competing alternatives.

### (c) Role of standards in handheld laser welding

Handheld laser welding creates a disruptive technical opportunity, but it also moves a normally fixed and guarded laser process into a less controlled operator and workplace environment. Important risks include:

- direct, diffuse or reflected Class 4 laser radiation causing permanent eye or skin injury;
- exposure because the beam is invisible or its reflection is not anticipated;
- fumes and metal/oxide particulates;
- electric shock and high-voltage equipment;
- fire and ignition of nearby combustible material;
- loss of the safe beam termination;
- unexpected activation or defeated interlocks;
- ergonomic handling risks; and
- exposure of bystanders and maintenance personnel.

Standards turn broad duties into repeatable, testable safety requirements. They support:

- hazard analysis and classification of the laser;
- controlled access and designated laser-controlled areas;
- interlocked guarding, key control and redundant enabling controls;
- beam termination, shutter/scan and fault detection;
- shielding or wavelength-specific protection;
- warning, labelling and instructions;
- validation of safety-related control systems;
- electrical and electromagnetic conformity;
- fumes extraction and respiratory/workplace assessment;
- user training, maintenance, inspection and incident procedures; and
- evidence for conformity assessment and CE/UK marking as applicable.

Relevant standards families may include laser-product safety (such as IEC/EN 60825), laser processing-machine requirements (for example ISO 11553), machinery risk assessment (ISO 12100), and control-system safety (ISO 13849-1), together with the applicable Machinery, Low Voltage, EMC and workplace requirements. The exact harmonised standards and legal obligations must be established for the specific product and market.

A standard is not proof that every use is safe. The manufacturer must produce a conforming device, while the employer/user must preserve interlocks, select suitable PPE and screens, control the controlled area, provide extraction, train users and monitor changes. Compliance, physical controls and organisational controls are therefore layered.

### (d) CCPC and relevance to risk and safety

The **Competition and Consumer Protection Commission (CCPC)** is Ireland's independent statutory competition and consumer-protection authority. It promotes fair competition and protects consumer welfare. For non-food consumer products within its remit, it also acts as the market-surveillance authority and competent authority for EU/Irish product-safety law.

Its role links risk and safety by:

- investigating unsafe or non-compliant consumer products;
- inspecting businesses and products;
- cooperating with Customs and EU safety networks;
- requiring information and checking technical compliance;
- issuing compliance/fixed-payment measures where the legislation allows;
- requiring withdrawal, removal or recall and warning the public;
- bringing prosecutions; and
- publishing recall and enforcement information.

#### Example 1 — Unsafe or non-compliant products

The CCPC's 2024 annual-report summary states that it recalled, withdrew or prevented **178,596 unsafe or non-compliant products** from reaching the Irish market. The work included almost 10,000 babies' sleepsuits and over 2,400 toy construction trucks. It followed consumer complaints, EU referrals, proactive investigation and work with Revenue Customs. The powers used were market-surveillance inspection/investigation, product testing/compliance assessment and withdrawal/recall or prevention of supply.

#### Example 2 — Misleading retail pricing

The CCPC issued fixed-payment and compliance notices after consumer-protection inspections and brought prosecutions against five retailers. Tesco Ireland pleaded guilty to two sample counts concerning display of promotional Clubcard prices. The relevant powers included inspection, investigation, statutory compliance/fixed-payment mechanisms and criminal prosecution.

These examples show that a regulator can act before harm through inspection and market prevention, and after a breach through recall, notices, prosecution and publication. Manufacturers, importers and distributors should therefore treat CE marking and other compliance claims as evidence that must be supported by a correct risk assessment, technical documentation, testing and traceability—not as a substitute for actual product safety.

### CCPC references

- CCPC, [Product safety](https://www.ccpc.ie/enforcement-and-regulation/product-safety).
- CCPC, [2024 Annual Report release, 29 July 2025](https://www.ccpc.ie/news-and-media/news/article/2025/07/29/ccpc-2024-annual-report--dawn-raids--monopoly-blocked--unsafe-products-removed--and-44k-consumer-queries-answered).

---

## Course concepts to reuse in exam answers

- State assumptions before calculating.
- Separate a **hazard** (potential to cause harm) from a **risk** (likelihood and severity of harm).
- Apply a consistent risk matrix and explain its scales.
- Distinguish inherent, current and residual risk.
- Follow hazard precedence: eliminate, reduce, engineer, warn/procedure, PPE.
- Give owners, triggers, controls and monitoring, not only a list of hazards.
- Connect management theory to a real process, material, regulator, standard or failure case.
- Use calculations, a small table and a final boxed conclusion when a numerical answer is requested.

