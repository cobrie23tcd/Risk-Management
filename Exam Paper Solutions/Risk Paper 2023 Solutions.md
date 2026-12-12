# Risk Management and Safety Assessment Systems — 2023 Solutions

The examination instructed candidates to attempt **three** questions, use separate answer books for Sections A and B, state assumptions, sketch illustrations where useful, and present informed, succinct answers. **All offered questions are answered here for revision.**

---

## Q1 — Project risk and utility

### (a) Risk assessment and utility

**Risk assessment** is the systematic process of identifying hazards or uncertain events, analysing causes and consequences, estimating likelihood and impact, evaluating acceptability, selecting controls, assigning owners and monitoring residual risk.

- It asks: *What can go wrong, why, how likely is it, how severe could it be, and is it adequately controlled?*
- A company uses it to meet legal and internal duties, prioritise resources, design and maintain safeguards, determine whether a residual risk is tolerable, and stop work when the evidence or controls are inadequate.

**Utility** is a measure of the value or satisfaction a decision-maker obtains from an outcome. It incorporates the organisation's preferences, risk appetite and attitude to uncertainty.

- It asks: *How valuable is the possible benefit compared with the possible downside?*
- A company uses utility, expected value and perhaps a utility curve to compare alternatives with different combinations of return and exposure.

A risk-averse company has diminishing marginal utility: an extra euro of certain benefit is worth less than the reduction in value caused by an uncertain loss. It therefore prefers a lower-expected-return but more certain outcome, or requires a risk premium before accepting variability. A risk-seeking company can accept a larger chance of loss for a larger potential reward, while a risk-neutral company is primarily concerned with expected value.

The two concepts complement one another. A project may be financially attractive on expected value but have unacceptable worker, environmental or reputational consequences. Safety risk assessment should impose clear acceptability limits; commercial utility cannot justify an intolerable risk.

### (b) Advantages of structuring project risk analysis around the WBS

1. **Complete, controlled scope**
   - The WBS breaks the project into manageable work packages, so each package can be checked for omissions and for technical, cost, schedule and safety risks.
   - It provides a traceable structure for mapping risks to work, rather than holding a generic list unrelated to the programme.

2. **Clear ownership and responsibility**
   - Each work package has a natural technical owner or workstream manager.
   - The register can assign risk owners, triggers, mitigation actions and residual-risk reviews to the responsible level.

3. **Better estimation and treatment**
   - Three-point estimates, budgets, deliverables and dependencies can be attached to work packages.
   - Management can identify whether a risk affects cost, duration, quality or safety and add justified programme and budget contingency.

Additional benefits are better scheduling of risk-related work such as prototypes, approvals and testing, and easier monitoring of progress and control effectiveness.

### (c) Project Variance Method and Monte Carlo Simulation

| Aspect | Project Variance Method | Monte Carlo Simulation |
|---|---|---|
| Input | PERT $t_o$, $t_m$, $t_p$ or three-point estimates for activity durations | Probability distributions for durations, costs, resources and, where justified, correlations |
| Main output | Expected project duration and one project variance/standard deviation | A distribution of total time and cost, percentile dates and cost outcomes |
| Critical path | Usually assumes the expected critical path and sums that path's task variances | Recalculates all paths repeatedly and captures path switching |
| Shape | Uses a normal-distribution approximation | Can retain skewed, bounded, discrete or custom distributions |
| Decision support | Approximate probability of meeting a target and range around the mean | Probability of meeting several dates/budgets, P50/P80/P90 outcomes and contingency confidence |

The **Project Variance Method** is:

$$
t_e=\frac{t_o+4t_m+t_p}{6},
\qquad
\sigma^2=\left(\frac{t_p-t_o}{6}\right)^2
$$

It is transparent and suitable for a quick exam or assessment estimate, but it is deterministic for the critical-path choice and only sums variances on the assumed critical path. It assumes independence and uses a normal approximation that may be poor for short, skewed, bounded or highly correlated activities.

Monte Carlo repeatedly samples from input distributions and recalculates the network. It can report, for example, that the P80 completion date is week 112 or that the chance of finishing before week 103 is 72%. It can also show near-critical-path probabilities and the effect of shared risk drivers. It is not a substitute for realistic input distributions, and false precision is possible if assumptions are unsupported.

### (d) Decision tree outcomes A and B

The tree compares investing €1 million in a stock portfolio with buying government bonds. The stock portfolio has a 5.4% fee and two possible returns:

- 7.0% with probability 45%;
- 1.0% with probability 55%.

The government bond alternative returns 3.5%.

Using the stated fee as an initial fee deduction and the two stock outcomes for the remaining investment:

$$
\text{Fee}=1.000\,000(0.054)=€54\,000
$$

Expected gross return on the invested portfolio is:

$$
E(R_s)=0.45(0.07)+0.55(0.01)=0.0315=3.15\%
$$

One reasonable terminal-value interpretation is:

$$
E(V_s)=946\,000(1.0315)=€975\,819
$$

so **Outcome A** is approximately **€975,819**, or a net profit of approximately **€24,181 below the €1 million initial commitment**. An outcome based on applying the fee to the expected terminal value gives essentially the same expected result at the precision needed for this problem.

The bond outcome is:

$$
V_b=1.000\,000(1.035)=€1.035\,000
$$

so **Outcome B is €1,035,000**, or €35,000 net return.

Therefore, on expected monetary value alone, the bond alternative is better under the fee and return assumptions shown. The bond also removes most of the stock's variability.

The company decision differs according to risk appetite:

- a stock investor expects larger uncertainty and is accepting the chance of a lower return for the chance of higher upside;
- a bond buyer values certainty of income and principal as represented by the stated government-bond return;
- a risk-averse company will usually prefer the bond if the utility of certainty is greater than the extra uncertain upside;
- a risk-neutral company may compare expected values;
- a risk-seeking company may prefer stocks when the potential return and confidence in the 7% state justify the fee and downside.

The exact stock terminal value depends on whether the 5.4% fee is an acquisition cost, an annual management charge or a deduction from terminal proceeds. The course-based result should therefore state the interpretation rather than imply an unprovided contractual detail.

---

## Q2 — PERT schedule and delivery-window risk

**Corrected supply-chain question:** the 2023 examination was corrected at the beginning of the test. The paper distributed by the Exams Office showed the 51–55-week window, but the corrected window is **weeks 103 to 105**.

### (a) Expected durations and variances

For each activity:

$$
t_e=\frac{t_o+4t_m+t_p}{6},
\qquad
\sigma^2=\left(\frac{t_p-t_o}{6}\right)^2
$$

| Activity | $t_o$ | $t_m$ | $t_p$ | $t_e$ weeks | Variance weeks² |
|---|---:|---:|---:|---:|---:|
| A | 18 | 23 | 32 | 23.667 | 5.444 |
| B | 24 | 27 | 39 | 28.500 | 6.250 |
| C | 27 | 29 | 42 | 30.833 | 6.250 |
| D | 25 | 27 | 38 | 28.500 | 4.694 |
| E | 15 | 16 | 22 | 16.833 | 1.361 |
| F | 11 | 13 | 17 | 13.333 | 1.000 |
| G | 10 | 12 | 17 | 12.500 | 1.361 |
| H | 13 | 16 | 24 | 16.833 | 3.361 |
| I | 13 | 17 | 24 | 17.500 | 3.361 |
| J | 13 | 16.5 | 24 | 17.167 | 3.361 |

The complete paths are:

| Path | Expected duration |
|---|---:|
| A–B–E–H–J | $23.667+28.500+16.833+16.833+17.167=103.000$ weeks |
| A–C–F–H–J | $23.667+30.833+13.333+16.833+17.167=101.833$ weeks |
| A–C–G–I–J | $23.667+30.833+12.500+17.500+17.167=101.667$ weeks |
| A–D–I–J | $23.667+28.500+17.500+17.167=86.833$ weeks |

Therefore:

$$
\boxed{T_e=103.0\text{ weeks}}
$$

and the expected critical path is **A–B–E–H–J**.

For the conventional single-critical-path approximation:

$$
\sigma_p^2=5.444+6.250+1.361+3.361+3.361
=19.778\text{ weeks}^2
$$

$$
\sigma_p=\sqrt{19.778}=4.447\text{ weeks}
$$

**Project-management interpretation:** the baseline duration is 103 weeks, but B, E, H and J on the critical chain and C/F on the near-critical paths all require active monitoring. The A–C–F–H–J path is only about 1.2 weeks shorter, so path switching may occur.

### (b) Probability of being ready between weeks 103 and 105

The printed 51–55-week window is superseded by the corrected 103–105-week window.

Assume the independent critical-path durations aggregate approximately normally:

$$
T\sim N(103,\;4.447^2)
$$

The z-scores are:

$$
z_{103}=\frac{103-103}{4.447}=0,
\qquad
z_{105}=\frac{105-103}{4.447}=0.450
$$

The supplied normal table gives $\Phi(0)=50.00\%$ and $\Phi(0.450)\approx67.35\%$. The probability that $T$ is between the two corrected limits is:

$$
\boxed{P(103\le T\le105)=\Phi(0.450)-\Phi(0)=67.35\%-50.00\%=17.35\%}
$$

The 17.35% result is not because the project has no chance of finishing near week 103. It is small because the normal distribution is centred at week 103, while the two-week interval lies entirely to the right of the mean. About 50% of the normal approximation predicts completion before week 103 and about 32.65% after week 105.

This creates a significant supply-chain and contractual risk. The project has only about a 17.35% chance of completing in the available window under the stated PERT assumptions.

**Printed-distribution typo check:** if the now superseded 51–55-week window is used instead, the z-scores are about $-11.70$ and $-10.80$, giving an approximately zero normal-table probability. That is not the answer for the corrected test question.

### (c) How to increase completion probability within the window above 70%

There are at least four connected approaches. The 103–105 window is only two weeks wide, while the current PERT standard deviation is 4.447 weeks, so simply adding cost contingency or moving the baseline by a few days is unlikely to provide over 70% confidence.

#### 1. Schedule compression

For the corrected window, it is possible to move the mean, but a change of only a few weeks is not enough unless uncertainty is also reduced. Quantitatively, a symmetric 70% central interval spanning weeks 103–105 requires 70% of the distribution between $z=\pm1.036$:

$$
\sigma_{\text{required}}\leq\frac{105-103}{2(1.036)}
=0.965\text{ weeks}
$$

This is a very demanding target: it requires project completion uncertainty to be reduced from 4.447 weeks to less than about 0.97 weeks, and the window should be centred on the mean.

In practice, compression and sequence changes could include:

- redesign or scope reduction;
- parallel engineering and construction;
- early procurement and approved alternative suppliers;
- sub-assemblies, prefabrication or modular delivery;
- rapid prototype and test cycles;
- additional labour or specialist equipment;
- eliminating approval rework and hold points;
- reducing hand-offs and decision delays.

Each proposal should be schedule-logic, cost and safety assessed. No safety or qualification stage should be removed merely to obtain a probability target.

#### 2. Reduce critical-path uncertainty

At the current mean of week 103, even reducing uncertainty does not make the 103–105 interval a central window. With $\sigma=4.447$, moving the mean to week 104 gives:

$$
\Phi((105-104)/4.447)-\Phi((103-104)/4.447)
=\Phi(0.225)-\Phi(-0.225)
\approx17.8\%
$$

The practical purpose of variance reduction is therefore to make the two-week central window meaningful:

- convert the largest uncertain activities to firm dates;
- use lower-variance durations based on recent comparable work;
- eliminate B, E, H or J uncertainty through prototypes and early supplier qualification;
- make decisions earlier and freeze interfaces;
- obtain stronger resource commitments;
- remove change and rework risk;
- monitor triggers and apply pre-agreed mitigation before delay is absorbed.

The variance target means reducing uncertainty, not merely assigning an optimistic most-likely estimate. A standard deviation below about 0.97 weeks is required for a central 70% probability in a two-week window.

#### 3. Increase or move the supply-chain window

A more realistic short-term response is to negotiate the commercial window. At the current mean and standard deviation, an approximately 70% symmetric window around week 103 would require a half-width of:

$$
1.036(4.447)\approx4.61\text{ weeks}
$$

Thus an approximately **98.4–107.6-week** symmetric window would provide about 70% confidence under the normal approximation. A wider, asymmetric window or an earlier shipment/partial shipment arrangement should be negotiated if a 103–105-week commitment cannot be made reliably.

#### 4. Quantitative contingency and programme protection

- create a costed risk register linked to critical and near-critical activities;
- calculate activity expected exposure and mitigation cost;
- set an explicit P80 or P90 completion commitment using Monte Carlo rather than a single 103-week critical path;
- hold programme and budget contingency for critical-path recovery;
- define owners, milestones, triggers and reporting frequency;
- track Earned Value and critical-path progress;
- update the PERT and Monte Carlo models as evidence changes.

Monte Carlo should include correlation, rework and shared supplier events. It may show that nominal risk reduction is insufficient or that the window choice is the real issue.

**Conclusion:** if the commercial obligation forces the 103–105-week window, the project requires major scope/schedule redesign and a radical reduction in uncertainty. If that is not feasible, the defensible decision is to renegotiate the shipment window or split delivery, not to report an optimistic PERT mean and pass the schedule risk to the supply chain.

### (d) Normal and beta distributions in PERT

The normal distribution is continuous and symmetric, unbounded in both directions, and described by mean $\mu$ and standard deviation $\sigma$. A PERT beta distribution is bounded by $t_o$ and $t_p$, and can be right- or left-skewed. PERT therefore commonly uses beta-shaped activity distributions while:

$$
t_e=\frac{t_o+4t_m+t_p}{6},
\qquad
\sigma^2=\left(\frac{t_p-t_o}{6}\right)^2
$$

The two models affect the Project Variance Method as follows:

- normal project completion is centred on the mean and has equal likelihood tails;
- a beta activity distribution cannot produce a duration below optimistic or above pessimistic;
- the beta or other bounded distributions can model a short, skewed task more realistically;
- the normal approximation can give unrealistic negative tails for very short activities;
- PERT beta activity distributions do not by themselves eliminate path switching or merge-point effects;
- assuming a normal aggregate project duration can fail if only a few skewed tasks dominate or multiple competing paths exist.

The mean and variance equations may remain the same for a conventional PERT calculation, but Monte Carlo can show different percentile deadlines if beta distributions replace normal distributions. The Project Variance Method remains an approximation; it is most credible where the critical path contains several independent, moderate-variance activities and path switching is limited.

---

## Q3 — Powder-based 3D metal printing

### (a) Four principal hazards and mitigations

#### 1. Fine-particle inhalation and skin/eye contamination

**Titanium hazard:** titanium powder is a reactive material. Fine particles can become airborne during loading, sieving, build recovery, spill cleanup and postprocessing. Steel powder is also a serious inhalation and contamination hazard even though it is not necessarily reactive to the same degree. The exact toxicity and explosibility depend on grade, size, morphology, coatings and contamination.

**Controls:**

- eliminate open handling by using sealed containers and closed powder transfer;
- substitute a less hazardous particle grade or process where technically equivalent;
- use inert-gas/glove-box handling and LEV at powder-release points;
- classify and control the building airflow and prevent powder migration;
- use approved wet/contained cleaning rather than dry sweeping or compressed air;
- provide task-specific respiratory, eye/face, cut-resistant and antistatic protection;
- monitor exposure and establish decontamination and health-surveillance arrangements.

#### 2. Combustible-metal dust fire or explosion

A dust cloud is far more combustible than the same metal in bulk because the surface area to volume ratio is much larger.

**Controls:**

- minimise dust generation and cloud formation;
- avoid ignition sources and control hot work;
- bond and earth conductive equipment and use suitable antistatic handling;
- classify explosive-atmosphere zones and use equipment compliant with the applicable ATEX product/workplace assessment;
- maintain low-oxygen inert atmospheres in the printer and powder-handling enclosure;
- segregate dusty areas and prevent dust accumulation;
- provide explosion protection, isolation and suitable emergency response.

The exact ATEX marking and equipment category depend on powder, environment and the zone classification. A CE declaration for the machine does not replace the employer's hazardous-area and process-risk assessment.

#### 3. Filter, residue or waste fire

Powder accumulated in filters, cyclones or waste containers can self-heat or reignite. It may be disturbed during filter replacement or be exposed to air after maintenance.

**Controls:**

- use extraction designed for combustible metal dust and maintain it under a planned inspection regime;
- monitor pressure and filter condition;
- isolate and inert the system before filter opening or maintenance;
- use sealed labelled filter and waste containers;
- keep titanium residue separate and manage it through an approved passivation or disposal method;
- do not improvise burning, wetting or mixing reactive residue;
- restrict the task to trained staff and use a competent waste contractor.

#### 4. Inert-gas asphyxiation

Argon or nitrogen can leak or be deliberately released and displace oxygen without odour or warning. In a confined or poorly ventilated area, workers can collapse before realising there is a hazard.

**Controls:**

- locate gas cylinders and supply lines safely outside occupied zones;
- provide maintained ventilation and oxygen-depletion alarms;
- use personal oxygen monitors where the exposure assessment requires them;
- restrict entry to controlled areas and prohibit lone work;
- provide clear access and emergency egress;
- train staff in pre-entry checks and safe shutdown;
- prohibit rescue entry unless rescuers have the required breathing apparatus and procedures.

**Lifecycle:** the laboratory assessment must cover design, commissioning, operation, maintenance, spills, filter changes, production interruption, waste, decommissioning and building maintenance. The laser, high-energy electrical system and hot surfaces also require guarding and interlocks.

### (b) Four post-processing risks and hazard precedence

Controls follow: **eliminate; substitute/design out; engineering; warnings/safety devices; procedures/training; PPE**.

| Post-process risk | Management using hazard precedence |
|---|---|
| **Powder removal and component clean-down**: retained powder becomes airborne or dust; contamination spreads to workers or general building areas. | **Eliminate/design out:** reduce trapped powder and avoid manual shaking or break-out. **Engineering:** enclosed negative-pressure clean-down station, local extraction and inert/antistatic tools. **Warnings:** contamination status and alarms. **Administration:** competent authorisation, no compressed air/dry sweeping, spill response and verified cleaning. **PPE:** final layer of respirator, eye/face protection, gloves and antistatic clothing. |
| **Wire EDM removal**: electrical shock, cutting wire failure, entanglement, sharp parts, dielectric exposure and contaminated sludge. | **Eliminate/reduce:** redesign support structure and locate removeable fixtures safely. **Engineering:** interlocked enclosure, isolation, guards, safe clamping and sealed sludge collection. **Warnings:** interlock indicators and residual-energy warning. **Administration:** electrical inspection, lockout, training and approved fluid/sludge disposal. **PPE:** face/eye protection and chemical-resistant clothing/gloves selected for dielectric exposure. |
| **Grinding/abrasive support removal**: wheel burst or ejecta, sharp edges, hot particles, dust, noise, vibration and fire/ignition. | **Eliminate/substitute:** redesign to reduce scaffolds or use a lower-hazard cutting process. **Engineering:** guard, correct wheel rating, rigid workholding, spark and ejection controls and source-capture extraction suitable for metal dust. **Warnings:** guarded exclusion area and tool inspection status. **Administration:** competent use, wheel checks, hot-work control and dust-accumulation inspection. **PPE:** face/eye and hearing protection, anti-entanglement clothing and respiratory protection when residual exposure remains. |
| **Filter and waste handling**: reactive residue can ignite or release harmful dust during filter change, storage or transport. | **Eliminate/reduce:** minimise residue and keep powder contained. **Engineering:** enclosed, isolated and inert filter-change system with contained sealed waste collection. **Warnings:** labels and lockout status. **Administration:** approved passivation, filter-change and hazardous-waste procedure, trigger-based inspections and specialist waste contractor. **PPE:** supplementary only. |
| **Manual handling and component cooling**: heavy plates, hot components or sharp edges cause crushing, burns and cuts. | **Eliminate/reduce:** handling aids and design for lower weight. **Engineering:** hoist, lifting fixtures, stable rests and interlocked access. **Administration:** lifting plan, cooling check and trained two-person handling. **PPE:** footwear and heat/cut-resistant protection. |

Each control should have an owner, inspection or testing trigger and closure evidence. Residual risk should be reassessed after a material, powder grade or process change.

### (c) Lessons from asbestos

Asbestos illustrates the danger of adopting a high-performance material before full lifecycle and chronic-health evidence is understood. It was valued for fire resistance and insulation, but occupational exposure caused disease with long latency, while the original benefits did not eliminate or disclose the later harm.

Relevant lessons for 3D metal printing are:

- do not equate useful properties or market acceptance with safety;
- particle form, size and chemistry can create hazards absent from the bulk material;
- absence of immediate symptoms is not evidence of no risk;
- assess chronic exposure, not just acute fire or contact hazards;
- control the full lifecycle: synthesis, transport, storage, printing, maintenance, filters, waste and decommissioning;
- prefer closed, contained and designed-in controls over PPE;
- include workers, maintenance staff, cleaners, contractors and waste handlers;
- use independent toxicology and exposure evidence and update SDS/process assessments;
- monitor, document and investigate emerging health concerns;
- stop or change work promptly when controls are not effective.

The risk assessment must therefore treat uncertainty as a reason for precautionary containment, not a reason to defer basic controls.

---

## Q4 — Hazard analysis and consumer safety

### (a) HAZOP

A **HAZOP** is a structured, team-based examination of a process or system against its intended operation. It divides the design into **nodes**, identifies relevant parameters and applies **guide words** to generate deviations.

Example guide words:

- **No/None:** the intended flow or action does not occur;
- **More/Less:** the quantity or rate is above or below intention;
- **Reverse:** flow or sequence occurs in the opposite direction;
- **As well as:** an additional substance or action occurs;
- **Part of:** composition or output is incomplete;
- **Other than:** the wrong material or operating state occurs.

A HAZOP record should include node, parameter, guide word/deviation, cause, consequence, existing safeguards, residual risk, recommendation, owner and closure evidence.

For a final-year MAI or research project:

1. define the system and operating limits;
2. obtain a process diagram, P&ID or functional sequence;
3. define nodes and intended conditions;
4. include the operator, designer and safety perspective;
5. examine deviations systematically;
6. assess existing controls and residual risk;
7. assign recommendations and actions;
8. verify closure before commissioning.

**Example:** a powder-transfer node could apply *No flow* to the transfer parameter. Causes may include blockage or valve failure. Consequences include failed printing and an unsafe attempt to clear the transfer line. Existing safeguards may include sealed transfer and interlocks. Recommendations may include a verified purge/isolation procedure and fail-safe detection.

HAZOP is most appropriate for a sufficiently mature process; a broad HAZID is more suitable at an early concept stage.

### (b) HAZID, FMEA and Fault Tree selection

#### HAZID — broad early identification

HAZID identifies hazards, causes, consequences and existing safeguards across people, procedures, equipment and environment.

- select it early, for a conceptual design or facility-wide review;
- example: screen powder fire, inert gas, ventilation, laser, maintenance, occupancy and waste hazards before 3D-printing lab layout is fixed;
- it is broad but may not provide enough causal or component detail.

#### FMEA — bottom-up component failure

FMEA examines item/function, failure mode, cause, local/system effect, detection and controls. It prioritises concerns using severity, occurrence and detectability or a project-specific ranking.

- select it when the equipment and functions are sufficiently defined;
- example: oxygen sensor failure, gas valve stuck closed/open, filter condition sensor fault or interlock failure;
- it can miss combinations, human factors and hazards that are not a component failure.

#### Fault Tree — top-event causal combinations

Fault Tree Analysis starts with a defined top event and uses Boolean AND/OR gates to show causal combinations.

- select it for a specific severe event with an important system-logic question;
- example, top event: *filter fire*. An OR gate may combine several ignition sources; an AND gate may combine a dust cloud with adequate ignition energy and lack of effective suppression;
- it is difficult to complete if the top event or causal model is poorly defined and can imply false precision if failure data are weak.

**Selection rationale:** HAZID for early completeness, HAZOP for mature process deviations, FMEA for item/function failure, and Fault Tree for logical combinations leading to a severe top event. A project may use them in sequence rather than choosing only one.

### (c) Role of standards

Standards provide shared terms, test methods, performance criteria, design requirements and information obligations. They help manufacturers and users demonstrate that specified controls have been considered, but they do not replace a legal duty or project-specific risk assessment.

**SWiFT 19:2020 — barrier masks for consumers**

NSAI issued SWiFT 19 as a rapid consensus specification for non-medical consumer barrier masks during COVID-19. It supported a minimum level of consistency in:

- design and construction;
- material and manufacture;
- defined performance and test requirements;
- packaging, marking and use information.

It helped manufacturers and consumers distinguish a specified barrier mask from an untested or improvised product. It did not make a barrier mask a medical mask or respirator, and compliance did not guarantee protection in every setting.

The lessons are that standards can respond quickly to emerging products, improve market consistency and establish evidence for conformity assessment. Their limitations are that they may be rapid, industry-specific or superseded as evidence changes. Exact CE, PPE or product requirements depend on the product and applicable legislation.

For 3D metal printing, relevant standards families include machinery safety, hazardous-dust and explosion protection, laser safety, ATEX equipment/workplace obligations, extraction and filtration, gas systems and waste. The product-specific design and exact edition must be established; an assessment should not name a limit or standard as compliant without confirming applicability.

### (d) CCPC: role and enforcement

The **Competition and Consumer Protection Commission (CCPC)** is Ireland's statutory competition and consumer-protection authority. In product-safety matters, it:

- monitors and receives information on consumer products;
- publishes recall and safety notices;
- investigates where a product presents an identified risk;
- coordinates with HSA, HPRA and other competent authorities where statutory responsibility overlaps;
- obtains evidence, orders product action under applicable legislation and can support prosecution.

It is not the general workplace-safety regulator. The HSA ordinarily regulates safety at work, while product authorisation and technical duties remain divided between the relevant competent authorities.

Two clear examples:

1. **Black Diamond Neve Strap Crampons, recall notice 30 May 2024**
   - Cause: heel-cup attachment screws could loosen, allowing detachment and a fall/injury hazard.
   - Response: the supplier recall advised owners to stop use and obtain a refund.
   - Enforcement relevance: the notice records the hazard and corrective action and provides market-surveillance information.

2. **My First Bath Animals bath toys sold through TK Maxx/Homesense, recall notice 1 October 2024**
   - Cause: a small detachable part could create a choking hazard.
   - Response: the supplier recall advised customers to stop use and return the toy.
   - Enforcement relevance: a hazardous consumer product was identified and removed, and purchasers were given a clear remedy.

Under applicable Irish product-safety legislation, authorised enforcement officers may inspect, obtain information and require action such as withdrawal, recall, prohibition, seizure or destruction. Formal notices and prosecution also remain possible. The exact power depends on the product law and the facts.

CCPC activity is relevant because it provides market surveillance, harm reporting and enforcement pressure that encourages manufacturers and distributors to identify, recall and correct unsafe products. It is not a complete substitute for CE conformity obligations or for the HSA's occupational safety duties.

**Verified official information:**

- [CCPC product-safety role](https://www.ccpc.ie/enforcement-and-regulation/product-safety/the-role-of-the-ccpc)
- [CCPC Black Diamond recall notice](https://www.ccpc.ie/consumer-advice/product-safety/product-safety-notifications/details/black-diamond-equipment-recalls-neve-strap-crampons-(green-2024-version))
- [CCPC bath toys recall notice](https://www.ccpc.ie/consumer-advice/product-safety/product-safety-notifications/details/tjx-ireland-unlimited-company-t-a-tk-maxx-and-homesense-recalls-my-first-bath-animals--bath-toys)
- [NSAI SWiFT 19:2020](https://www.nsai.ie/images/uploads/general/SWiFT19.pdf)
