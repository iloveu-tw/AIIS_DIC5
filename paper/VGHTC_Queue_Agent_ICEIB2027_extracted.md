# VGHTC_Queue_Agent_ICEIB2027.docx — text extraction

> Text extracted from the supplied PDF/DOCX. This is not a facsimile: images, precise equations, and layout may be lost. See MANIFEST.md for pending original binary files.

<PARSED TEXT FOR PAGE: 1 / 5>
                VGHTC Queue Agent: A Public-Data Domain Agent for
                Outpatient Call-Time Prediction and Departure Guidance
                                 Po-Jen Cheng | Artificial Intelligence and Data Science Program | Taiwan
Abstract—Uncertainty in outpatient consultation schedules imposes unnecessary waiting and travel burdens, particularly on older adults and
caregivers. Preliminary observations at Taichung Veterans General Hospital (VGHTC) documented 89 queue-stagnation events during a single
afternoon and nearly tenfold variations in consultation rates across clinics, highlighting the limitations of conventional queue-number-based waiting
time estimation. Existing outpatient progress systems primarily display current queue status but cannot reliably predict individual consultation times
due to dynamic patient arrivals, physician-specific service rates, priority rules, and missed-call procedures. To address these challenges, this paper
proposes VGHTC Queue Agent, a patient-centered domain AI agent that transforms publicly available outpatient queue data into uncertainty-aware
consultation time predictions and proactive departure recommendations. The proposed framework integrates periodic data acquisition, physician-
level temporal feature engineering, Light Gradient Boosting Machine (LightGBM) quantile regression (P20/P50/P80), domain-specific clinic
operating rules, and a deterministic monitor–reason–decide loop. A LINE-based interface enables proactive notifications without requiring access to
internal medical records. The proposed system will be evaluated through chronological backtesting against fixed-rule, historical-average, and rolling-
average baselines. Performance will be assessed using mean absolute error (MAE), pinball loss, prediction interval coverage, simulated missed-call
risk, excessive waiting time, and notification frequency. Expected contributions include a reproducible public-data-driven prediction framework and a
privacy-conscious outpatient decision-support prototype. This research aims to advance conventional passive queue monitoring toward proactive,
uncertainty-aware departure decision support, while leaving predictive performance and patient benefits to be established through future
experimental validation.
Index Terms—Outpatient waiting time prediction, domain AI agent, LightGBM, quantile regression, uncertainty-aware prediction, healthcare
decision support, public healthcare data.


                       I. INTRODUCTION                                       C. Research Gap and Objectives
A. Motivation and Clinical Context                                              Traditional appointment scheduling studies optimize
                                                                             hospital operations using detailed patient and provider
   Taiwan is undergoing rapid population aging; official                     information [3], [4]. More recent outpatient waiting-time
demographic projections anticipate a super-aged society,                     models account for patient dissatisfaction or physician-level
intensifying the need for accessible outpatient care [1]. For                service characteristics, but often use hospital information-
people coordinating work, transport, mobility assistance, and                system event logs not available to outside patients [5]. A
caregiving, an uncertain consultation start time is more than                public-data agent must address three gaps simultaneously:
an inconvenience. A number displayed on a hospital website                   limited observability, unequal costs of early and late arrival,
helps only if call progress is stable and call order                         and the need to update decisions as live clinic conditions
approximates the numerical sequence.                                         change.
   The public outpatient service of Taichung Veterans                           The research objectives are (1) to reconstruct a time-
General Hospital (VGHTC) provides a practical setting for                    indexed public queue dataset; (2) to infer physician- and
patient-side data acquisition [2]. Exploratory project notes                 session-specific call-time distributions; (3) to use early
supplied with this proposal describe 89 apparent call-number                 quantiles for safer departure recommendations and
plateaus in one afternoon and nearly a tenfold difference in                 median/upper quantiles for communication; and (4) to
observed clinic progression rates. These are preliminary                     measure practical value rather than prediction error alone.
descriptive observations, not an independently audited dataset               The agent is explicitly advisory and does not replace official
or evidence of model performance.                                            clinic calls.
B. Research Problem                                                          D. Proposed Contributions
   Let N denote a patient-selected registration number and                   1) A reproducible public-data collection and time-series
S(t) the clinic state observable at time t. The operational                    labeling protocol, with explicit limits on inferred call-time
question is not merely the difference N − current_number. It                   ground truth.
is the uncertain time at which N may be called, subject to                   2) A LightGBM quantile model augmented by queue-state,
changing arrivals, consultation service rates, interruptions,                  physician-history, stagnation, and clinic-lifecycle features.
and clinic policies. The downstream decision is when to leave                3) A rule-constrained notification agent that separates
a given location while trading off early waiting against a late                probabilistic estimation from deterministic safety and
arrival.                                                                       interaction policies.
   The system must work without internal appointment                         4) A patient-centered evaluation protocol balancing missed
calendars, patient records, or check-in logs. This restriction                 turns, avoidable waiting, and alert fatigue against statistical
creates a distinctive learning problem: public snapshots offer                 accuracy.
incomplete and indirect information about the hidden service                    The remainder of this paper reviews predictive and operational
process. The resulting prediction is therefore a proxy for call              research in Section II, introduces domain reasoning in Section III,
progression, not a guarantee of clinical service or                          describes the architecture in Section IV, defines the evaluation in
appointment order.                                                           Section V, and discusses expected outcomes in Sections VI–VII.




                                          VGHTC QUEUE AGENT | RESEARCH PROPOSAL | EVALUATION PENDING
<PARSED TEXT FOR PAGE: 2 / 5>
                      II. RELATED WORK                                                       III. DEEP DOMAIN ANALYSIS
A. Analytics and AI Technology                                                A. Five Design Mindsets
   Queueing theory formalizes system-level relationships                      M1. Waiting depends on the evolving system state, not only a
among arrival rate, work in process, and waiting time; Little’s                numeric queue gap.
Law offers a useful long-run reference, not an accurate                       M2. Variance and stalls matter: identical average rates can hide very
                                                                               different risk [6].
instant-by-instant individual departure clock [6]. Quantile
                                                                              M3. Service rates are physician- and session-dependent rather than
regression directly estimates asymmetric conditional waiting-                  globally stationary [5].
time distributions [7], while gradient-boosted decision trees                 M4. Prediction errors have asymmetric consequences: leaving too
accommodate nonlinear interactions and mixed temporal                          late may miss a call; leaving too early increases idle waiting.
features; LightGBM supplies a computationally efficient                       M5. Queueing is an open system: new arrivals, human responses,
implementation [8]. Conformalized quantile regression offers                   and changing rules require periodic reevaluation.
a possible later-stage calibration method, provided its                       B. Three Unresolved Design Debates
exchangeability or temporal-validity assumptions are                          D1. Queueing formula versus data-driven ML: keep simple service-
examined [9].                                                                   rate estimates as baselines, then test whether ML adds value.
   Machine-learning evidence in hospital scheduling                           D2. Accuracy versus conservatism: compare a P20-guided departure
                                                                                policy with median-based and fixed-buffer alternatives.
demonstrates the importance of estimating no-shows and
                                                                              D3. First-come-first-served versus priority/recall handling: represent
heterogeneous service duration [4]. Shin et al. additionally                    public policy as rules while acknowledging unobserved events.
evaluate dissatisfaction-aware waiting-time estimation using
interpretable models and asymmetric loss [5]. These studies                   C. Ten Questions for Domain Verification
motivate modeling beyond average rates but do not by                          The following review questions will guide expert interviews and
themselves validate a patient-side system that relies only on                 edge-case testing: (Q1) Why can the same number gap imply
                                                                              different waits? (Q2) What changes when many patients are absent?
public queue displays.                                                        (Q3) When is a conservative departure preferable? (Q4) What if the
B. Domain Know-How and Workflow                                               clinic pauses for 45 minutes? (Q5) Which evidence supports
                                                                              physician effects? (Q6) How do rolling averages compare with ML?
   Outpatient flows involve clinic sessions, check-in timing,                 (Q7) Which rules must override predictions? (Q8) What if the API
physician-specific consultation pace, interruptions, priority                 becomes stale? (Q9) What identifiers are actually necessary for
queues, and the handling of missed turns. Classical                           notification? (Q10) Can alerts alter patient arrival behavior and
scheduling reviews show the competing objectives of patient                   hence the learned distribution?
waiting, provider utilization, and service access [3]. The                    D. Research Position
VGHTC outpatient information pages confirm a publicly                            The proposed position is a hybrid: use quantile regression
documented clinical workflow [2]; detailed priority and recall                to capture observed uncertainty; deterministic domain rules to
logic must be verified with current hospital rules before                     prevent inadmissible recommendations; and transparent
deployment.                                                                   baselines to quantify added predictive value. Unlike a generic
   Physician-level speed estimates are more meaningful than                   conversational bot, the agent’s decisions must be replayable
a single hospital-wide average, but two clinics with the same                 from stored observations and configuration.
numerical gap can still differ because the fraction already
checked in is hidden or partially observed. Therefore,
reported queue length, current calling number, time since the
last transition, and session phase should be treated as a joint
state representation rather than interchangeable proxies.
         TABLE I. Representative Literature and Deployment Gap
         Source             Approach                Patient-side limitation
Gupta–Denton [3]      Scheduling review        Requires operating context
Babayoff et al. [4]   No-show, service ML      Uses hospital records
Shin et al. [5]       Asymmetric wait ML       HIS events and features
This proposal         Public quantiles + agent Needs external validation


  Research gap: Existing scheduling and waiting-time prediction
work provides strong analytical foundations, but accessible public
observations and patient departure policy must be jointly modeled,
checked, and evaluated.




                                             VGHTC QUEUE AGENT | RESEARCH PROPOSAL | EVALUATION PENDING
<PARSED TEXT FOR PAGE: 3 / 5>
         IV. PROPOSED VGHTC QUEUE AGENT                                    B. Public Observation Model
A. Eight-Module System Architecture                                           Each snapshot is represented by s_t = (timestamp,
                                                                           department, physician, clinic, session, current number, last
   Fig. 1 specifies eight interacting functions, mapped to the
                                                                           number, reported check-ins, missed-call count, lifecycle
required domain-agent pipeline: (1) a patient supplies a clinic
                                                                           state), subject to actual field availability. The project analysis
and selected number; (2) LINE provides lightweight queries
                                                                           mentions roughly 57,000 accumulated observations; the raw
and consented subscription; (3) a deterministic planner
                                                                           extract, unique sessions, sampling intervals, and
maintains the session state; (4) a collector samples public
                                                                           completeness remain to be independently verified before this
progress; (5) a quantile engine estimates time to call; (6) a
                                                                           quantity is used in empirical claims.
knowledge layer checks priority, recall, breaks, and closure;
                                                                              For a selected number N, a provisional call-time label is
(7) a decision layer calculates safe departure timing; and (8)
                                                                           the first observation t* in the same session satisfying
interaction logic communicates updates and records minimal
                                                                           current_number(t*) >= N. Because called numbers can be
feedback.
                                                                           skipped or recalled, t* is a proxy, not necessarily the
                                                                           individual consultation time. Cases with missing transitions,
                                                                           restarts, ambiguous priority recalls, or session termination are
                                                                           flagged or censored. Feature computation uses information
                                                                           available at prediction time only.
                                                                           C. Physician-Level Quantile Prediction
                                                                             Let x_t,N contain queue gap, estimated checked-in backlog
                                                                           when available, recent call transitions, stall duration,
                                                                           physician/session identifiers, weekday, and time-of-day.
                                                                           Three quantile models estimate remaining time W conditional
                                                                           on x_t,N at τ in {0.2, 0.5, 0.8}:
                                                                                qτ(x) = arg min_f Σ ρτ(Wi − f(xi)), ρτ(u) = u[τ − I(u < 0)].
  Fig. 1. Proposed eight-module architecture and data/decision paths.
                                                                             A LightGBM objective approximates each conditional
   A scheduled collector on a cloud service persists timestamped           quantile [7], [8]. For P20/P50/P80 to be meaningful,
snapshots in a versioned local database, such as SQLite. The
                                                                           monotonic ordering and empirical calibration must be tested.
nominal observation cycle is 60 s, subject to rate limits and
published access conditions. The analytics layer is separated from         A nominal P20–P80 interval covers approximately 60% only
the orchestration layer so that failed predictions cannot trigger          under adequate calibration; the proposal does not assume that
uncontrolled messages. Optional LLM functionality may explain a            coverage in advance [9].
warning but is not authorized to set thresholds or fabricate missing
call states.                                                               D. Departure Rule and Lifecycle Guardrails

Design Principle                                                             When the session is active and the input is fresh, the
                                                                           conservative candidate departure time is derived from the
  Only observed values and documented policy are treated as facts.
Uncertain call-order inferences are made explicit to users; on stale       early call-time quantile, rather than the median:
data or session closure, the agent displays status rather than a falsely         t_depart = max(t_now, t_now + q0.2(x) − travel − buffer).
precise arrival recommendation.                                              This is a policy candidate, not an optimization result.
                                                                           Travel duration and a positive safety buffer are supplied or
                                                                           chosen by the user and are examined in sensitivity tests.
                                                                           Guardrails prohibit negative or stale estimates, suppress
                                                                           obsolete subscriptions, limit alert frequency, and flag
                                                                           unexpected queue resets. The number chosen by the patient is
                                                                           not proof that the patient is registered or checked in.




                                         VGHTC QUEUE AGENT | RESEARCH PROPOSAL | EVALUATION PENDING
<PARSED TEXT FOR PAGE: 4 / 5>
E. Agent Monitoring and Decision Logic                                                      V. EVALUATION PROTOCOL
                                                                           A. Study Design and Baselines
                                                                              Evaluation will use chronological, session-aware
                                                                           backtesting, preserving observation order and holding out
                                                                           later dates. Hyperparameter search and imputation are
                                                                           restricted to training periods; multiple snapshots from one
                                                                           session must not leak across train and test folds. Separate
                                                                           reporting by physician, department, and time-of-day will test
                                                                           generalization. A future prospective pilot may be performed
                                                                           only after offline calibration and safeguards pass.
                                                                              Three baselines will be compared: B0, a fixed minutes-per-
                                                                           number rule; B1, a physician/session historical mean service
 Fig. 2. Event-driven monitoring, notification, and failure suppression.   rate; and B2, a rolling recent-transition mean. The LightGBM
Algorithm 1. Deterministic Monitor–Decide Loop                             median is compared on time error, while its three quantiles
                                                                           are tested on scoring rules and reliability. Proposed ablations
 01 Read subscription N, clinic, travel, buffer
 02 Fetch newest public snapshot s; check TTL                              remove physician identity, stall features, and domain guards
 03 IF stale/closed: send status; suspend alert                            in turn.
 04 Update physician-level features from history
 05 Obtain (q20,q50,q80) from model                                        B. Statistical and Decision Metrics
 06 Apply lifecycle/priority rule constraints
                                                                                            TABLE II. Planned Evaluation Metrics
 07 t_leave <- now + q20 - travel - buffer
 08 IF trigger and cooldown passed: notify                                     Dimension               Metric                Interpretation
 09 Record policy decision; await next event                               Point forecast    MAE (min)             Absolute call-time error
Algorithm 2. Quantile Forecast Construction                                Quantiles         Pinball loss          Asymmetric forecast error
 01 Partition sessions chronologically                                     Calibration       P20–P80 cover         Observed interval coverage
 02 Build observable features at each timestamp                            Safety            Late-arrival rate     Simulated missed-call risk
 03 Derive/censor proxy call labels per session                            Efficiency        Early wait (min)      Avoidable pre-call waiting
 04 Fit LightGBM for tau={.2,.5,.8}
                                                                           Notifications     Alerts/session        Burden and duplication
 05 Evaluate pinball loss and calibration
 06 Return ordered quantiles or no-estimate
                                                                              For interval calibration, compare empirical coverage with
                                                                           the nominal 0.60 target and inspect stratified conditional
                                                                           coverage. The call-time proxy makes all offline late-arrival
                                                                           and early-wait calculations simulated policy outcomes, not
                                                                           measured changes in patient behavior. Traffic assumptions
                                                                           (e.g., 10–40 min travel), safety buffers, polling gaps, and
                                                                           recall scenarios will be varied explicitly.
                                                                           C. Robustness and Success Criteria
                                                                              Success requires improvement over at least one transparent
                                                                           baseline without an unacceptable increase in late-arrival risk
                                                                           or messages per session. Metrics will be reported with test-set
                                                                           size, session counts, confidence intervals where justified, and
                                                                           failure cases. Stale data, missing fields, physician switches,
                                                                           priority recalls, and unexpected resets will be evaluated as
                                                                           separate stress scenarios; no performance thresholds are
                                                                           asserted as achieved at proposal stage.




                                          VGHTC QUEUE AGENT | RESEARCH PROPOSAL | EVALUATION PENDING
<PARSED TEXT FOR PAGE: 5 / 5>
  VI. EXPECTED OUTCOMES AND LIMITATIONS                                                       REFERENCES
A. Expected Research Deliverables                                   [1] National Development Council, Taiwan, “Population Projections for
                                                                        the R.O.C. (Taiwan), 2024–2070,” 2024. [Online]. Available:
E1. A timestamped, documented set of public clinic-progress             https://www.ndc.gov.tw/nc_8456_38548
   observations, with provenance, missingness reports, and          [2] Taichung Veterans General Hospital, “Outpatient Services” and
   session-level labels.                                                public outpatient progress information. [Online]. Available:
                                                                        https://www.vghtc.gov.tw/en/CP/6705
E2. A reproducible LightGBM quantile model and
                                                                    [3] D. Gupta and B. Denton, “Appointment scheduling in health care:
   calibration report, with transparent comparison against B0–          Challenges and opportunities,” IIE Trans., vol. 40, no. 9, pp. 800–
   B2.                                                                  819, 2008, doi: 10.1080/07408170802165880.
E3. A LINE-based prototype implementing subscriptions,              [4] O. Babayoff et al., “Improving hospital outpatient clinics
   safety buffers, cooldown, and explainable status                     appointment schedules by prediction models,” J. Med. Syst., vol. 47,
                                                                        art. 5, 2023, doi: 10.1007/s10916-022-01902-3.
   notifications [10].
                                                                    [5] J. Shin, D. A. Lee, J. Kim, C. Lim, and B.-K. Choi, “Dissatisfaction-
E4. An evidence-based decision report presenting                        considered waiting time prediction for outpatients with interpretable
   point/quantile quality and simulated patient-side trade-offs.        machine learning,” Health Care Manag. Sci., vol. 27, pp. 370–390,
                                                                        2024, doi: 10.1007/s10729-024-09676-5.
   These are planned outputs. The supplied attachments do
                                                                    [6] J. D. C. Little, “A proof for the queuing formula: L = λW,” Oper.
not establish that the final model is more accurate, that               Res., vol. 9, no. 3, pp. 383–387, 1961, doi: 10.1287/opre.9.3.383.
interval coverage is calibrated, or that actual patients            [7] R. Koenker and G. Bassett, Jr., “Regression quantiles,”
experience fewer missed calls or less waiting. Any such                 Econometrica, vol. 46, no. 1, pp. 33–50, 1978.
statement will require preregistered evaluation definitions,        [8] G. Ke et al., “LightGBM: A highly efficient gradient boosting
audited observations, and prospective validation.                       decision tree,” in Adv. Neural Inf. Process. Syst. (NeurIPS), vol. 30,
                                                                        2017.
B. Feasibility, Privacy, and Failure Modes                          [9] Y. Romano, E. Patterson, and E. J. Candès, “Conformalized quantile
                                                                        regression,” in Adv. Neural Inf. Process. Syst. (NeurIPS), vol. 32,
   The data layer relies on publicly available clinic
                                                                        2019.
information and avoids acquiring medical histories.
                                                                    [10] LINE Developers, “Send messages—Messaging API.” [Online].
Nevertheless, a LINE user ID or subscription token can                  Available:
constitute identifying or linkable data. The prototype will use         https://developers.line.biz/en/docs/messaging-api/sending-messages/
explicit opt-in, purpose-limited storage, access controls, short
retention, and deletion after subscription completion. It must
also respect institutional access policies and avoid
unsupported claims of zero server burden. Notification quotas
and cloud operating costs need verification before
deployment.
   Important limitations include coarse polling resolution,
non-observability of actual check-in/consultation events,
potential nonstationarity, incomplete recall rules, API
changes, and self-selection of users. A historical replay can
assess prediction and simulated departure policy but cannot
prove causal improvements in hospital operations or patient
satisfaction.
       VII. CONCLUSION AND FUTURE WORK
   VGHTC Queue Agent proposes a domain-constrained
alternative to passive outpatient queue displays: learn
physician-specific conditional call-time quantiles from public
progress, combine them with clinic rules, and translate the
estimates into cautious departure advice. The primary
methodological distinction is the joint treatment of sparse
observability, asymmetric patient risk, and deterministic
event-driven notification, rather than model fitting alone.
   Next steps are to audit raw observations, refine censored
call-time labels, assess temporal calibration against baselines,
and conduct prospective usability studies. Patient benefits
remain hypotheses until these studies are completed.

                                     VGHTC QUEUE AGENT | RESEARCH PROPOSAL | EVALUATION PENDING