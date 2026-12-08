# Risk Management and Safety Assessment Systems — 2024 Solutions

The examination instructed candidates to attempt **three** questions, use separate answer books for Sections A and B, state assumptions, and present clear, succinct answers with appropriate detail. Graph paper and mathematical tables were available; non-programmable calculators were permitted. **All four offered questions are answered here for revision.**

---

## Q1 — Project risk management

### (a) Limitations of the Critical Path Method from a risk-management perspective

The Critical Path Method (CPM) finds the longest path through a project network using assumed activity durations. It identifies tasks that determine the planned finish date, but a conventional CPM schedule is deterministic: it gives a baseline, not the likelihood of achieving it.

From a risk-management perspective, CPM alone:

- does not identify the uncertain events, their causes, consequences, likelihoods or owners;
- treats activity durations as fixed and does not quantify the range or probability of delay;
- can hide near-critical paths with little float that may become critical after a small delay;
- may overlook interactions between risks, shared resources and correlated delays;
- does not estimate the contingency needed for a chosen confidence level; and
- becomes stale when scope, progress, dependencies or risk exposure change.

For example, a supplier delay on a task with float may appear harmless in the baseline, but could consume the float and move another path onto the critical path. CPM is therefore useful for locating schedule sensitivity, but should be combined with a risk register, activity-level uncertainty estimates, monitoring and schedule contingency.

### (b) Difference between Risk Assessment and Utility, and how a company uses each

**Risk assessment** is the systematic identification and analysis of hazards or uncertain events, followed by evaluation of their likelihood, consequences and acceptability. It asks, for example: *What can go wrong, how likely is it, how severe would the outcome be, and are existing controls adequate?* A company uses it to prioritise treatment, meet its responsibilities, select safeguards, assign owners and monitor residual risk.

**Utility** is the satisfaction or benefit a decision-maker associates with a possible payoff, taking its preferences and attitude to risk into account. It asks: *How valuable is the potential benefit to the company relative to the uncertainty and downside?* A company uses utility and its risk appetite to compare options such as adopting a new process, investing in a technology, or accepting a schedule or financial exposure.

- A **risk-averse** company prefers a more certain outcome when expected benefits are otherwise comparable; additional payoff gives it diminishing additional utility.
- A **risk-neutral** company focuses more directly on expected outcomes.
- A **risk-seeking** company is more willing to accept uncertainty for a possible larger payoff.

For instance, a manufacturer may assess the likelihood and consequence of introducing a new metal-printing process, then use its risk appetite and expected production benefit to decide whether to invest and what controls to fund. Utility is not a substitute for risk assessment: commercial or schedule benefit cannot ethically justify exposing workers or the public to unacceptable risk. The Challenger case illustrates how schedule, political and organisational benefits can distort decisions when safety evidence is discounted.

### (c) Role of Risk Assessment during early WBS and PERT development

Risk assessment should begin while the **Work Breakdown Structure (WBS)** and activity network are being developed, rather than being added after the schedule is fixed. At this stage the team can still change scope, sequence, design and procurement with relatively little rework.

1. **Identify uncertainty at work-package level.** For each WBS element, identify sources of cost, time, technical, safety, supply and interface risk.
2. **Make the network realistic.** Identify dependencies, approvals, resource constraints, hand-offs and possible rework; include risk-related tasks such as testing, permitting, training and commissioning.
3. **Improve estimates.** Use optimistic, most-likely and pessimistic durations (and costs where relevant) where a single point estimate would conceal uncertainty.
4. **Map risks to activities and owners.** Record the cause, event, consequence, likelihood, impact, treatment, owner, trigger and residual exposure. Pay particular attention to critical and near-critical activities.
5. **Influence the project approach.** Avoid or reduce risk through design changes, different sequencing, alternative suppliers, prototypes, staged trials, additional resources or a different site/process. Add justified time and budget contingency.
6. **Plan monitoring.** Set review points and indicators so estimates and responses are updated when new information or a trigger occurs.

For example, identifying a long-lead, unqualified component early could lead to supplier qualification and prototype testing before the component is placed on the critical path. The resulting WBS and PERT network are then both a plan and a basis for active risk control. They should be revised as the project develops.

### (d) Benefit of Monte Carlo Simulation over the Project Variance Method

The Project Variance Method uses a small number of duration estimates, usually the PERT optimistic, most-likely and pessimistic times, to estimate an expected duration and variance. It commonly approximates project duration using the expected critical path and the sum of that path’s activity variances. This is useful, but it can miss path switching and may rely on a simplified distributional assumption.

Monte Carlo Simulation assigns probability distributions to activities (and, if justified, costs and dependencies), repeatedly samples the project inputs, and recalculates the complete network for each trial. It produces an overall distribution of project outcomes rather than a single expected value and variance. It can therefore:

- estimate the probability of meeting a specified completion date or budget;
- report percentile forecasts such as P50 or P80 and help select contingency;
- capture skewed or otherwise non-normal activity distributions;
- represent several paths competing to become critical; and
- model correlations or shared risk drivers where evidence supports doing so.

For example, a project may have a most likely finish of 26 months but only a 70% simulated chance of finishing by month 28; the percentile date can guide a more defensible commitment. Simulation does not guarantee accuracy: poor distributions, unsupported correlations or incomplete risk identification produce misleading precision. The model must be validated and updated.

---

## Q2 — PERT schedule and delivery-window risk

**Assumptions:** Durations are in months; activities start as soon as all predecessors are complete; the PERT expected duration is used for the part (b) network; and the conventional single-critical-path variance approximation is used for project variance. For parts (c) and (d), total project duration is approximated by a normal distribution with that mean and variance. Results are approximate, especially because the expected critical and near-critical paths are close.

### (a) Network diagram, Gantt chart, critical path and project duration using most-likely durations

The precedence network is:

```mermaid
flowchart LR
    S((Start)) --> A
    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    C --> G
    E --> H
    F --> H
    G --> I
    D --> I
    H --> J
    I --> J
    J --> T((Finish))
```

Using most-likely durations, the complete path totals are:

| Path | Duration (months) |
|---|---:|
| A–B–E–H–J | $6+7+4+4+4=\mathbf{25}$ |
| A–C–F–H–J | $6+7+3+4+4=24$ |
| A–C–G–I–J | $6+7+3+4+4=24$ |
| A–D–I–J | $6+7+4+4=21$ |

Therefore, the most-likely-duration **critical path is A–B–E–H–J**, and the baseline project duration is **25 months**.

The early-start Gantt chart below uses one character per month; `#` denotes planned activity work. The first ruler line marks the tens of months and the second gives the month index. Finish times are the first month boundary after the activity’s duration.

```text
Tens   0         1         2
       0123456789012345678901234
A      ######                   0–6
B            #######            6–13
C            #######            6–13
D            #######            6–13
E                   ####        13–17
F                   ###         13–16
G                   ###         13–16
H                       ####    17–21
I                      ####     16–20
J                           #### 21–25
```

More precisely, H starts after both E and F: E finishes at month 17 and F at month 16. I starts after both G and D: G finishes at month 16 and D at month 13. J starts after both H and I, at month 21.

**Risk-management use:** the network makes dependencies and critical-path activities visible, so owners can monitor the chain A–B–E–H–J and protect its schedule. The Gantt chart communicates timing, overlap and hand-offs. Neither chart quantifies uncertainty or proves the planned date is achievable. A risk register should map delay events to activities; near-critical paths (especially A–C–F–H–J and A–C–G–I–J) should also be monitored because small changes can make them critical. Add contingency and revise the baseline when risks or progress change.

### (b) PERT expected task durations, task variances, expected project duration and project variance

For each activity:

$$
t_e=\frac{t_o+4t_m+t_p}{6},
\qquad
\sigma^2=\left(\frac{t_p-t_o}{6}\right)^2
$$

For example, for activity C:

$$
t_{e,C}=\frac{7+4(7)+12}{6}=\frac{47}{6}=7.833\text{ months},
\qquad
\sigma_C^2=\left(\frac{12-7}{6}\right)^2=0.694\text{ months}^2
$$

| Activity | $t_o$ | $t_m$ | $t_p$ | Expected duration $t_e$ (months) | Variance $\sigma^2$ (months²) |
|---|---:|---:|---:|---:|---:|
| A | 4 | 6 | 8 | 6.000 | 0.444 |
| B | 6 | 7 | 9 | 7.167 | 0.250 |
| C | 7 | 7 | 12 | 7.833 | 0.694 |
| D | 6 | 7 | 10 | 7.333 | 0.444 |
| E | 3 | 4 | 5 | 4.000 | 0.111 |
| F | 3 | 3 | 6 | 3.500 | 0.250 |
| G | 3 | 3 | 8 | 3.833 | 0.694 |
| H | 3 | 4 | 5 | 4.000 | 0.111 |
| I | 3 | 4 | 6 | 4.167 | 0.250 |
| J | 3 | 4 | 6 | 4.167 | 0.250 |

Expected path durations using the PERT means:

| Path | Expected duration (months) |
|---|---:|
| A–B–E–H–J | $6+7.167+4+4+4.167=25.333$ |
| A–C–F–H–J | $6+7.833+3.5+4+4.167=25.500$ |
| A–C–G–I–J | $6+7.833+3.833+4.167+4.167=\mathbf{26.000}$ |
| A–D–I–J | $6+7.333+4.167+4.167=21.667$ |

The PERT expected critical path is therefore **A–C–G–I–J**, with expected project duration:

$$
\boxed{T_{\text{expected}}=26.000\text{ months}}
$$

Using the single-critical-path approximation, sum only the variances on A–C–G–I–J:

$$
\sigma^2_{\text{project}}
=\sigma_A^2+\sigma_C^2+\sigma_G^2+\sigma_I^2+\sigma_J^2
=0.444+0.694+0.694+0.250+0.250
=\boxed{2.333\text{ months}^2}
$$

Thus $\sigma_{\text{project}}=\sqrt{2.333}=1.528$ months. The expected critical path has changed from the most-likely baseline (A–B–E–H–J), and the expected A–C–F–H–J path is only 0.5 month shorter. This changes the risk-management focus: manage C and G as well as I and J, and pay close attention to the near-critical paths and merge points. The one-path variance is an approximation; the close path totals make the result particularly sensitive to path switching.

### (c) Probability of readiness between $T_{\text{expected}}$ and $T_{\text{expected}}+1$ month

The requested interval is 26 to 27 months. Under the normal approximation:

$$
z_{\text{lower}}=\frac{26-26}{1.528}=0,
\qquad
z_{\text{upper}}=\frac{27-26}{1.528}=0.655\approx0.65
$$

Using the supplied table, $\Phi(0.65)=0.7422$ and $\Phi(0)=0.5000$. Therefore:

$$
P(26\leq T\leq27)=\Phi(0.65)-\Phi(0)
=0.7422-0.5000
=\boxed{0.2422\text{, or about }24.2\%}
$$

The chance of being ready within this specific one-month window is low—about one in four under the stated approximation. A high probability of finishing *by* the end of a deadline is not the same as a high probability of finishing *inside* a delivery window.

### (d) Is negotiating the later window from $T_{\text{expected}}+1$ to $T_{\text{expected}}+2$ months a good strategy?

The paper refers to a probability “calculated in part (b)”; the probability is actually requested in **part (c)**. Interpreting this as a request to compare the two one-month windows, the later interval is 27 to 28 months:

$$
z_{\text{lower}}=\frac{27-26}{1.528}=0.655\approx0.65,
\qquad
z_{\text{upper}}=\frac{28-26}{1.528}=1.309\approx1.31
$$

From the supplied table, $\Phi(1.31)=0.9049$ and $\Phi(0.65)=0.7422$:

$$
P(27\leq T\leq28)=0.9049-0.7422
=\boxed{0.1627\text{, or about }16.3\%}
$$

If the deliverable must become ready **during** the shutdown window, shifting the whole one-month window later is **not** a good way to maximise the chance of hitting it: the probability falls from about 24.2% to 16.3%, because the later interval is farther into the right-hand tail of the assumed duration distribution.

There is an important operational distinction. If the project can finish early, store the deliverable safely, and ship/install it during the later shutdown, then the later window can provide schedule slack: the chance of finishing by month 28 is about 90.5%, compared with about 74.2% by month 27. That can be beneficial, but it is a **deadline** argument, not a higher probability of finishing inside the one-month window. Confirm storage, preservation, transport, parent-project availability and the cost of the delay before agreeing.

---

## Q3 — Powder-based 3D metal printing

### (a) Four potential hazards and mitigations for a powder-based printing lab

For both titanium and tantalum, use the exact supplier’s safety data, particle-size information and process-specific assessment. Titanium powder is specifically identified in the course material as a reactive metal-powder hazard. Do not assume that titanium and tantalum powders have identical ignition sensitivity or toxicity; assess the supplied grade, morphology, contamination and operating conditions.

| Hazard (cause → potential consequence) | Risk mitigation |
|---|---|
| **1. Inhalation, eye or skin exposure:** powder can escape during loading, recovery, transfer or spill clean-up. Fine particles may reach the respiratory tract, contaminate surfaces, irritate or injure eyes, and be carried outside the work area. | Design out open handling; use a sealed printer and enclosed/inert glove box for powder transfer; provide suitable local extraction and controlled access; use approved spill and cleaning procedures (not compressed air or dry sweeping); maintain hygiene and exposure controls. Wear suitable respiratory, eye, hand and clothing PPE as a final layer. |
| **2. Combustible metal-dust fire or explosion:** a fine dust cloud mixed with air has much greater exposed surface area than bulk metal; an ignition source, including static discharge, can ignite it. | Prevent dust clouds and accumulation through enclosure and source capture; bond and earth equipment; use suitable anti-static tools and equipment; remove ignition sources; classify explosive-atmosphere zones and select equipment accordingly; document the explosion-protection assessment. Confirm fire response with the powder supplier and site plan—do not treat metal-powder fires as ordinary fires. |
| **3. Filter or residue fire:** fine particles and process residues can collect in filtration equipment; disturbed or contaminated material may ignite or re-ignite during operation, filter change or disposal. | Select and maintain filtration designed for the assessed dust hazard; monitor pressure/condition and define safe shutdown and filter-change procedures; isolate equipment before maintenance; keep contaminated filters/residues contained and segregated under the approved inerting/passivation procedure; label, store and dispose of hazardous waste through an authorised route. Do not improvise water treatment for reactive metal residues. |
| **4. Argon asphyxiation:** inert gas can leak or be released during purging and displace oxygen without smell or warning, causing collapse and death. | Keep gas supply and equipment in suitable locations; design ventilation for credible releases; use oxygen-depletion alarms and personal monitors where indicated; leak-test and maintain lines; restrict access, train staff and use a buddy system. Provide emergency response arrangements and prohibit unprotected rescue entry into an oxygen-deficient space. |

Other hazards include the enclosed Class 4 laser (interlocks and guarding should make normal operation equivalent to a safe enclosed system), electrical energy, hot surfaces, noise and the lifecycle risks of hazardous waste. The facility must control design, operation, maintenance, filter replacement, malfunction, spill response and end-of-life disposal—not only the print cycle. ATEX workplace and equipment requirements should be considered where a hazardous explosive atmosphere can occur; the applicable assessment and equipment depend on the actual powder and process.

### (b) Four post-processing risks and management using hazard precedence

Apply controls in this order: **eliminate; substitute or design out; reduce using engineering controls; warnings/safety devices; procedures, training and administration; then PPE.** PPE is a final layer, not a substitute for enclosure or extraction.

| Step / hazard and possible harm | Controls in precedence order |
|---|---|
| **1. Powder removal and component clean-down:** residual powder can become airborne, contaminate the room or form an ignitable cloud; inhalation or eye exposure can harm workers. | **Eliminate/design out:** design parts and build orientation to reduce trapped powder and manual handling. **Engineering:** use an enclosed powder-removal station with suitable extraction/inerting and antistatic tools. **Warnings/safety:** access controls, alarms and clear contamination labels. **Administration:** trained authorised operators, validated clean-down/spill procedures, housekeeping and documented waste handling; do not use compressed air or dry sweeping. **PPE:** task-assessed respirator, eye/face protection, gloves and suitable clothing. |
| **2. Wire EDM removal from the build plate:** electrical shock, wire breakage, sharp edges, entanglement or contact with dielectric fluid/sludge can injure the operator. | **Eliminate/design out:** reduce support material or make the plate easier to release by design. **Engineering:** enclosed, interlocked machine; guards; sound electrical installation; safe clamping and collection of fluid/sludge. **Warnings/safety:** interlocks, emergency stop and isolation indicators. **Administration:** competent operators, inspection, safe loading/unloading and lockout/isolation for maintenance. **PPE:** eye/face protection, appropriate gloves for handling sharp parts, and protective clothing. |
| **3. Grinding/abrasive removal of scaffolds:** wheel failure or ejected fragments can cause impact injury; metal dust, sparks, noise and vibration can cause respiratory, fire/explosion or longer-term harm. | **Eliminate/substitute:** redesign to reduce scaffolds or use a less hazardous finishing method. **Engineering:** guarded and correctly rated tools, secure workholding and source-capture extraction suitable for the dust; manage ignition sources. **Warnings/safety:** guards, interlocks and clear exclusion zones. **Administration:** trained operators, wheel/tool inspection, maintenance, exposure monitoring and controlled work area. **PPE:** face/eye and hearing protection, appropriate clothing and respiratory protection where residual exposure remains. |
| **4. Dust, filters and waste from finishing:** accumulated reactive powder/dust in extraction equipment or waste containers can ignite; mishandling may release contaminants or expose waste handlers. | **Eliminate/reduce:** remove powder before abrasive work and minimise dust generation. **Engineering:** capture at source using a system designed for the assessed dust; provide safe, contained collection and segregation. **Warnings/safety:** label containers and identify fire/explosion hazards. **Administration:** inspect extraction, control filter changes, keep incompatible wastes separate, document storage and use authorised disposal; use a competent specialist for passivation or disposal. **PPE:** selected for the maintenance or waste task and used only as supplementary protection. |

Assign an owner to each control, set inspection and maintenance triggers, verify training and interlocks, and review residual risk after a material, machine or process change. In particular, filter servicing and disposal must be planned as hazardous tasks.

### (c) Lessons from the asbestos scandal relevant to 3D metal printing

Asbestos had useful engineering properties and was widely adopted before the long-term consequences of exposure were adequately recognised and controlled. The lesson for 3D metal printing is primarily about **risk governance and delayed harm**, not that asbestos and metal powders are the same hazard.

- **Do not equate usefulness with safety.** Performance, novelty or commercial benefit does not establish that a material is safe.
- **Treat uncertainty as a reason to investigate and control exposure.** Absence of immediate symptoms or complete long-term data is not proof of no harm.
- **Assess the complete lifecycle.** Include powder manufacture, transport, storage, printing, maintenance, spills, filter changes, waste, recycling and decommissioning.
- **Protect people before widespread use.** Prefer elimination, substitution, containment and source control over relying on worker behaviour or PPE.
- **Keep evidence transparent and independent.** Record material identity, particle characteristics, exposure information, incidents and changes; investigate health concerns and update the assessment.
- **Avoid transferring risk to others.** Contractors, cleaners, maintenance staff, waste handlers and future occupants must be included, not only the printer operator.
- **Use monitoring and accountable oversight.** Assign owners, enforce procedures, inspect controls and retain the ability to stop work when safeguards fail.

The asbestos experience shows why a research or pilot facility should not wait for definitive evidence of harm before applying proportionate precaution, exposure control and lifecycle planning.

---

## Q4 — Hazard analysis, standards and consumer safety

### (a) What is HAZOP and how can it be used in a final-year MAI or research project?

A **Hazard and Operability Study (HAZOP)** is a structured, team-based examination of a process or design to find deviations from its intended operation. The team divides the system into **nodes**, defines the intended operation and applies **guide words** to parameters (for example flow, pressure, temperature, level, composition or sequence). Each deviation is traced through its causes and consequences, existing safeguards and residual risk; recommendations are assigned to owners and tracked to closure.

Common guide words include **No/None**, **More**, **Less**, **As well as**, **Part of**, **Reverse** and **Other than**. A record should include the node, parameter, guide word/deviation, cause, consequence, safeguards, residual risk, recommendation, owner and close-out status.

**Example — laboratory powder transfer:** for a node transferring powder from a sealed container to a printer, **No flow** could be caused by a blockage or failed transfer mechanism, leading to incomplete processing or an unsafe attempt to clear the blockage. **More flow** or **Other than powder** could prompt consideration of a spill, wrong material or contamination. Safeguards might include sealed connections and material identification; recommendations could include a verified isolation/purge procedure, interlock or improved connection design.

For a student or research project, define the system boundary and intended operation; gather the process diagram, layout, sequence and material data; include designers, operators and a safety adviser; conduct the structured review; assign recommendations and owners; and verify closure before operation. HAZOP is most useful once the design is mature enough to describe nodes and parameters. At an early concept stage, a broad HAZID is usually more proportionate.

### (b) Are HAZID, FMEA or Fault Tree approaches more appropriate? Rationale for selection

The method depends on the question, design maturity and available information. The methods complement one another; no one method finds every hazard.

#### HAZID — broad early identification

**Hazard Identification (HAZID)** is a structured, usually qualitative review to identify hazards, causes, consequences and existing safeguards across a system or project.

- **Select it** early, when the design is still conceptual, the hazard landscape is broad, or people, equipment, procedures and the environment need to be considered together.
- **Example:** before setting up a metal-printing lab, use HAZID to review powder handling, fire/explosion, gas supply, ventilation, laser use, access, maintenance and waste.
- **Limitation:** results depend on scope, team experience and systematic recording; it does not by itself quantify failure probability or fully model complex interactions.

#### FMEA — bottom-up component or function failures

**Failure Mode and Effects Analysis (FMEA)** examines each item or function in turn: its intended function, possible failure modes, causes, local and system effects, detection, existing controls and recommended actions. Severity, occurrence and detectability rankings may be used to prioritise work.

- **Select it** when component functions and design details are known and the question concerns how equipment failures affect the system.
- **Example:** assess a printer’s oxygen sensor, gas valve, filter-monitoring system or safety interlock, including failure to detect or respond.
- **Limitation:** one-item-at-a-time analysis can miss combinations, common-cause failures, external events, human actions or hazards that do not originate in a component failure.

#### Fault Tree Analysis (FTA) — causal combinations for a defined top event

**Fault Tree Analysis** starts with a clearly defined undesired **top event** and works downward to show combinations of causes using Boolean **AND** and **OR** gates.

- **Select it** when a severe, specific outcome has been identified and the team needs to understand the combinations that could produce it; quantify only if suitable failure data and assumptions exist.
- **Example:** for the top event “metal-powder fire in the filter,” an OR gate could include ignition during operation or maintenance; an AND gate could represent the simultaneous presence of a combustible dust cloud and an effective ignition source.
- **Limitation:** FTA depends on a well-defined top event and complete causal model; uncertain data can create false precision, and it does not automatically identify other top events.

**Selection:** for an early MAI/research project, start with HAZID; use HAZOP for deviations in a sufficiently defined process; use FMEA for detailed component reliability; and use FTA for selected high-consequence events or combinations. A proportionate study may use more than one, with clear scope and follow-up.

### (c) Role of standards in safety and risk, using SWiFT 19

Standards provide shared technical definitions, test methods, performance criteria and information requirements. They help designers, manufacturers, users and regulators apply safety requirements consistently, compare products and demonstrate that specified controls have been considered. They support, but do not replace, legal duties, a project-specific risk assessment or competent engineering judgement.

**SWiFT 19:2020, “Barrier masks for consumers — Requirements,”** is a useful example. During the urgent COVID-19 response, NSAI developed a rapid, consensus-based specification for **non-medical, non-PPE barrier masks** for the public. It set out requirements covering design, manufacture, performance, packaging, marking and information for use, to be applied alongside relevant public-health advice. A common specification helped manufacturers and consumers distinguish a defined consumer barrier mask from an untested product.

Its limitations are important: a SWiFT is a rapidly developed specification, not legislation in itself; a consumer barrier mask is not thereby a medical mask or respirator; and compliance does not guarantee that transmission is prevented or that the mask is suitable for every use. Standards can become outdated as evidence and technology change. For products subject to CE-marking legislation, a standard may support conformity assessment, but CE marking is the manufacturer’s declaration of conformity with the applicable legislation—not a general safety guarantee. The relevant standards and legal route depend on the particular product.

### (d) CCPC and its relevance to risk and safety; two examples and enforcement powers

The **Competition and Consumer Protection Commission (CCPC)** is Ireland’s statutory competition and consumer-protection authority. For specified non-food consumer products, it acts as a market-surveillance and competent authority: it monitors compliance, investigates concerns, works with other authorities and processes or publishes consumer-product recall information. It is not the general workplace-safety regulator: for example, workplace machinery, chemicals and occupational safety fall principally within the remit of the **Health and Safety Authority (HSA)**, while medical products have other competent authorities.

Depending on the product legislation and circumstances, authorised officers can inspect and test products, obtain information, and use formal notices to enforce compliance. Under Ireland’s General Product Safety Regulations, for example, an authorised officer may serve a **contravention notice** or a **prohibition notice**; in cases of non-compliance, the Regulations provide for steps including withdrawal, recall, seizure or destruction. Prosecution may also follow an offence. The exact power and procedure depend on the applicable legislation. A recall notice should not automatically be described as a recall ordered by the CCPC: businesses commonly carry out the recall, while the CCPC monitors, processes and communicates it.

Two documented examples from 2024:

1. **Black Diamond Neve Strap Crampons (30 May 2024):** the CCPC published a recall notice after screws could loosen and allow the heel cup to detach, creating a fall/injury hazard. Customers were advised to stop using the product and contact the company for a refund. This illustrates market surveillance and consumer risk communication around a corrective recall.
2. **My First Bath Animals’ Bath Toys sold by TK Maxx/Homesense (1 October 2024):** a small part could come out when a filled toy was squeezed, creating a choking hazard. The notice advised customers to stop use and return the product for a refund. This illustrates the identification and communication of a foreseeable product hazard and the use of recall as corrective action.

These are examples of published product-safety recall activity; the notices identify the businesses as carrying out the recalls. More generally, the CCPC’s market-surveillance and legal enforcement powers support prevention, investigation and corrective action. Its effectiveness is bounded by its statutory remit, available evidence and the product legislation involved, so it must coordinate with bodies such as the HSA and HPRA rather than replace them.

**Sources for current remit and the dated examples:**

- [CCPC — The role of the CCPC in product safety](https://www.ccpc.ie/enforcement-and-regulation/product-safety/the-role-of-the-ccpc)
- [CCPC — Black Diamond Neve Strap Crampons recall, 30 May 2024](<https://www.ccpc.ie/consumer-advice/product-safety/product-safety-notifications/details/black-diamond-equipment-recalls-neve-strap-crampons-(green-2024-version>)
- [CCPC — My First Bath Animals’ Bath Toys recall, 1 October 2024](https://www.ccpc.ie/consumer-advice/product-safety/product-safety-notifications/details/tjx-ireland-unlimited-company-t-a-tk-maxx-and-homesense-recalls-my-first-bath-animals--bath-toys)
- [Irish Statute Book — S.I. No. 726/2024, European Union (General Product Safety) Regulations 2024](https://www.irishstatutebook.ie/eli/2024/si/726/made/en/)
- [NSAI — SWiFT 19:2020, Barrier masks for consumers](https://www.nsai.ie/images/uploads/general/SWiFT19.pdf)

