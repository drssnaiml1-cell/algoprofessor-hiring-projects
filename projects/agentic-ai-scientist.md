# Agentic AI Scientist

Agents that plan, use tools and stay under control.

[Back to all roles and how to apply](../README.md)

## Build projects

### AGT-01: Agent Reliability Harness: Measuring Tool-Calling Failure Modes

**Areas.** Agentic AI, LLM, Evaluation, FDE

**Problem.** Build a harness that runs a tool-calling agent over a fixed task suite and produces a failure taxonomy rather than a single pass rate. Classify every failed trajectory into categories such as wrong tool selected, malformed arguments, hallucinated tool, correct tool with wrong order, premature termination, and infinite retry. Report pass rate, cost and mean steps per task alongside the taxonomy.

**Why it matters.** Enterprises will not deploy agents they cannot measure; the evaluation layer is becoming its own category of company.

**Data.** GAIA validation split (165 tasks, gated on Hugging Face) for general assistant tasks; τ-bench or τ²-bench retail and airline domains for policy-constrained tool use. Build a local toy suite of 60 tasks over a mock file system and calculator API as the first baseline so the project does not depend on gated access.

**Tools.** Python, LangGraph or a hand-written loop, Pydantic for argument schemas, an open-weights model served by Ollama or vLLM plus one hosted model for comparison, SQLite for trajectory storage, Streamlit for the failure browser.

**Where to start.** Do not start with a framework. Write a 150-line agent loop yourself so you can log every tool call, its arguments and its result; frameworks hide exactly the data you need. The hard part is the classifier: hand-label 100 trajectories first, derive the taxonomy from what you actually see, then automate the labelling and report agreement with your hand labels. Fix the random seed and the task order, and run three repetitions per task, because agent pass rates are noisy.


### AGT-02: Planner–Executor Separation: Does Splitting the Brain Actually Help?

**Areas.** Agentic AI, LLM, Systems, FDE

**Problem.** Implement one agent in two architectures over the same task suite and the same tool set: a single monolithic ReAct-style loop, and a planner that emits a task graph which a cheaper executor model carries out. Hold the task suite, tools and total token budget fixed. Measure success rate, total cost, latency and recovery behaviour after an induced tool failure.

**Why it matters.** Every agent vendor claims a planning layer; almost nobody publishes the controlled comparison.

**Data.** A task suite you construct: 80 multi-step tasks over a mock e-commerce database (orders, refunds, inventory) seeded with Faker, plus 20 tasks requiring web retrieval from a locally cached document set. Publish the suite in the repository as the project’s reusable artefact.

**Tools.** Python, LangGraph or CrewAI for the multi-agent variant, a large model for planning and a 7B–8B open model for execution via Ollama, Docker Compose for the mock services, Prometheus or plain JSON logs for metrics.

**Where to start.** The honest comparison is the whole project; architecture is the easy part. Equalise the budget, otherwise the planner variant simply wins by spending more. Inject failures deliberately: return a 500 from one tool, return stale data from another, and see which architecture notices. Expect the monolith to win on short tasks and the split to win only when the task graph has more than four dependent steps; report that crossover point, it is your result.


### AGT-03: Self-Healing Data Pipeline Agent

**Areas.** Agentic AI, Data Engineering, MLOps, FDE

**Problem.** Build an agent that monitors a running ETL pipeline, detects a break (schema drift, null spike, late-arriving partition, type change, duplicate load), diagnoses the cause from logs and data profiles, and proposes a patch as a pull request. The agent must never apply a fix automatically; it must produce a ranked diagnosis with evidence and a diff for human approval.

**Why it matters.** Pipeline breakage is the single largest hidden cost in enterprise data teams; an agent that diagnoses and proposes fixes sells itself.

**Data.** Build a pipeline over the NYC TLC trip records or data.gov.in open datasets, then write a fault injector that creates each break class on a schedule. The injector and its fault catalogue are the dataset contribution.

**Tools.** Python, Apache Airflow or Dagster, DuckDB, Great Expectations or Pandera for contracts, an LLM for diagnosis, GitPython plus the GitHub API for the pull request, Docker Compose.

**Where to start.** Give the agent structured evidence, not raw logs: a schema diff, a column-level profile before and after, and the last five successful run signatures. Agents reason badly over megabytes of log text and well over a compact structured delta. Measure diagnosis accuracy as top-1 and top-3 against the known injected fault, and measure how often the proposed patch actually makes the pipeline green when applied in a sandbox.


### AGT-04: Cost-Aware Agent Router Under a Hard Budget

**Areas.** Agentic AI, RL, LLM Optimization, FDE

**Problem.** Given a stream of heterogeneous requests and a hard monthly budget, learn a router that assigns each request to one of several models of differing cost and capability, or to a cached answer, so as to maximise answered quality subject to the budget. Treat it as a constrained bandit problem and compare against three fixed policies: always-cheap, always-expensive, and a static difficulty threshold.

**Why it matters.** Inference spend is the main operating cost of an AI product; routing is the margin.

**Data.** LMSYS Chatbot Arena human preference data for request diversity and pairwise quality signal; GSM8K and MMLU subsets for verifiable correctness; your own measured price and latency table per model.

**Tools.** Python, contextual bandit implementation (LinUCB and Thompson sampling), sentence-transformers for request embedding, Ollama or vLLM for local models plus one hosted API, Redis for the semantic cache, FastAPI.

**Where to start.** Difficulty prediction from the prompt alone is the crux, and it is harder than it looks. Start with a cheap proxy: prompt length, embedding distance to a labelled difficulty set, and whether a small model’s self-consistency over three samples agrees. Report a cost-quality Pareto curve, not a single number, and include the semantic cache as a router arm since it usually dominates everything else on repeated traffic.


### AGT-05: Computer-Use Agent for Legacy Form Filling

**Areas.** Agentic AI, CV, LLM, FDE

**Problem.** Build an agent that completes a structured data-entry task in a browser-based legacy form using screenshots and element trees, where no API exists. It must read a source document, locate the correct fields, enter values, validate what it entered against the source, and abort safely with a report when confidence is low. Measure field-level accuracy, task completion, and the rate of silent wrong entries, which is the metric that matters.

**Why it matters.** Hundreds of thousands of Indian back-office hours go into re-keying data into systems with no API; screen-level automation is the only route in.

**Data.** Build a deliberately awkward target: a locally hosted multi-page form (PHP or Flask) mimicking a government portal, with inconsistent field labels, hidden required fields and a confirmation page. Source documents from FUNSD or RVL-CDIP scanned forms.

**Tools.** Python, Playwright, a vision-language model for element grounding, accessibility-tree extraction as the cheap path, PaddleOCR or docTR for the source document, pytest for the regression suite.

**Where to start.** Prefer the accessibility tree and the DOM over pixels wherever they exist; use vision only where the page hides structure. The real engineering is verification: after filling, read the page back and diff against the source, and treat any mismatch as an abort rather than a retry. A silent wrong entry is far more expensive than a refusal, so weight your metric accordingly and say so.


### AGT-06: GraphRAG Against Vector RAG on Multi-Hop Questions

**Areas.** LLM, Graph ML, NLP, Data Engineering

**Problem.** Construct a knowledge graph from a document corpus by entity and relation extraction, then answer multi-hop questions by graph traversal plus generation. Compare rigorously against a strong vector RAG baseline and a hybrid, measuring accuracy by hop count, index construction cost and query latency.

**Why it matters.** Connecting entities across documents is where retrieval stops being search and starts being reasoning.

**Data.** HotpotQA and FRAMES for multi-hop questions with reasoning chains; optionally build a domain graph over Indian corporate filings or research paper citations and write 100 multi-hop questions by hand.

**Tools.** Python, Neo4j or NetworkX, spaCy plus an LLM for relation extraction, Microsoft GraphRAG as a reference implementation, Qdrant for the baseline, Cypher.

**Where to start.** Build the graph on a small corpus first and inspect it by eye; extraction errors compound invisibly through traversal and you must see them early. Report cost honestly, because graph construction is often one or two orders of magnitude more expensive per document than embedding and that is the deciding factor in practice. Break results down by hop count: the expected shape is parity at one hop and a widening graph advantage from two hops upward, and if you do not see it, your extraction is the suspect, not the method.


### AGT-07: Grounded Answering with Refusal: Calibrating When Not to Answer

**Areas.** LLM, NLP, Trustworthy AI, FDE

**Problem.** Build a RAG system that must answer only when the retrieved evidence supports an answer and must refuse otherwise, with a citation for every claim it makes. Construct an evaluation set containing answerable questions, unanswerable questions whose topic is in the corpus, and out-of-domain questions, then report the full operating curve of answer rate against grounded accuracy.

**Why it matters.** In regulated industries a confident wrong answer is a liability and a refusal is a feature.

**Data.** SQuAD 2.0 for unanswerable questions with the same distribution as answerable ones; a domain corpus such as public service regulations or an open bank product terms set, with hand-written unanswerable questions for realism.

**Tools.** Python, a retrieval stack of your choice, an NLI model (DeBERTa-MNLI) for entailment checking, logit-based and self-consistency confidence estimates, FastAPI, Streamlit for the citation viewer.

**Where to start.** The citation requirement does most of the work: force the generator to emit claim-level spans and verify each span against its cited chunk with an entailment model, then refuse when verification fails. Calibration is the deliverable, so report a risk-coverage curve rather than a single threshold. Unanswerable-but-on-topic questions are the hard class and the only ones that distinguish a real system from a demonstration.


### AGT-08: Voice-First Advisory in the Farmer’s Own Language

**Areas.** NLP, LLM, Agentic AI, FDE

**Problem.** Build a voice-first question answering system for agricultural advisory in an Indian language, grounded in authoritative sources so it cannot invent agronomic advice. Evaluate end to end, from spoken question to spoken answer, measuring task success, groundedness and the latency a user actually experiences, and include a refusal path for questions outside the knowledge base.

**Why it matters.** Literacy and script are the real barriers to rural digital services, not connectivity.

**Data.** Kisan Call Centre transcripts and state agricultural university advisories as the grounding corpus, ICAR package-of-practices documents, IndicVoices or Common Voice for ASR adaptation, plus 100 spoken questions recorded with consented speakers.

**Tools.** Python, Whisper or IndicConformer for ASR, a retrieval stack over the advisory corpus, IndicTrans2 if the corpus language differs from the query language, Indic TTS, Twilio or an IVR simulator, FastAPI.

**Where to start.** Errors compound through the chain, so measure each stage separately as well as end to end; a 15 per cent word error rate becomes a 40 per cent task failure and only stage-wise measurement shows you where to spend. Agronomic advice must be grounded with citations and must refuse when unsupported, because wrong pesticide advice has physical consequences. Latency over a voice channel is a hard product constraint; state your budget and measure against it.


### AGT-09: Prompt Injection Through the Data Path

**Areas.** AI Security, Agentic AI, LLM, FDE

**Problem.** Build a retrieval or agent application, then attack it with indirect prompt injection planted in the documents, web pages or tool outputs it consumes. Construct a corpus of injection techniques, measure the success rate of each against the undefended system, then implement layered defences such as input isolation, instruction hierarchy, output filtering and privilege separation, and measure the residual success rate of each defence.

**Why it matters.** The moment an agent reads untrusted content, every document becomes an instruction channel, and this is the defining security problem of agentic systems.

**Data.** A document corpus you poison yourself with planted payloads at varying subtlety; public injection collections and the indirect injection literature for technique inspiration. All testing is confined to your own system.

**Tools.** Python, a RAG or agent stack of your choice, open and hosted models for comparison, Rebuff or LLM Guard as off-the-shelf defences, pytest for the attack suite.

**Where to start.** Privilege separation is the only defence with a real security argument behind it, as filtering is a cat-and-mouse game; design your system so a compromised generation step simply cannot reach a dangerous tool, and measure what that costs in capability. Report residual success rather than claiming prevention. Keep everything inside your own infrastructure and document the ethics properly, since this is offensive-technique work conducted for defensive purposes.


## Research projects

### AGT-10: Token Budgeted Multi Agent Language Model Reasoning for Real Time Financial News Arbitrage

**Areas.** Large Language Models, Token Optimisation

**Problem.** Language model pipelines that read financial news and produce trading signals face a hard tradeoff. Deeper reasoning chains and multi agent debate improve signal quality but consume tokens and wall clock time, and in news driven trading the alpha decays within seconds. The open problem is the design of an adaptive reasoning controller that allocates a strict token budget across candidate news items and reasoning depths, learning from realised profit and loss which items deserve expensive reasoning and which can be resolved by a cheap classifier.

**Where to start.** Formulate the allocation as a budgeted bandit or knapsack problem where the reward is realised alpha net of latency decay, and the cost is measured tokens. Investigate early exit criteria based on inter agent agreement entropy. Report the full Pareto frontier of profit against total token spend rather than a single operating point.


### AGT-11: Toward Self Improving Trading Agents with Bounded Autonomy and Verified Safety Envelopes

**Areas.** Artificial General Intelligence, Safe Autonomy

**Problem.** Systems that autonomously propose, test and deploy their own trading strategies represent a step toward general capability in a narrow but high consequence domain. The barrier is not capability but containment, because an agent that modifies its own objective or exploits a simulator artefact can accumulate catastrophic exposure before human review. The open problem is a formal safety envelope within which an agent may self improve, together with a proof that no sequence of permitted self modifications can exit the envelope.

**Where to start.** Investigate runtime verification and shielding applied to an agent that edits its own strategy code, with a monotone invariant on aggregate exposure that is checked before deployment rather than after. Study the tension between envelope tightness and the rate of discovered improvement. Include a deliberate red team attempt at specification gaming as part of the evaluation.


### AGT-12: Generalist Clinical Agents with Bounded Scope of Practice and Verified Escalation Behaviour

**Areas.** Artificial General Intelligence, Agentic Systems

**Problem.** Agentic systems that plan investigations, order tests and draft clinical documents approach general capability within medicine, but a general agent has no intrinsic notion of scope of practice and will attempt tasks for which it is not licensed or competent. The open problem is a formal specification of scope of practice for an autonomous clinical agent, an enforcement mechanism that cannot be circumvented by the agent’s own planning, and evidence that escalation to a human occurs reliably at the boundary.

**Where to start.** Investigate capability gating enforced outside the model in the tool layer, combined with competence estimation that triggers escalation, and adversarial evaluation in which the agent is prompted to exceed its scope. Measure escalation recall at the boundary and the rate of unnecessary escalation. Involve clinical governance experts in defining the scope specification.


### AGT-13: Retrieval Augmented Advisory Generation in Low Resource Languages with Agronomic Verification

**Areas.** Retrieval Augmented Generation, Multilingual NLP

**Problem.** Advisory systems that answer farmer questions in regional languages must ground responses in agronomic recommendations that are specific to crop, growth stage, soil and local regulation, since a generically correct but locally inapplicable pesticide recommendation is harmful and sometimes illegal. Retrieval quality in low resource languages is poor, and the advisory corpora themselves are multilingual and inconsistently structured. The open problem is a retrieval and generation pipeline that maintains agronomic correctness and regulatory compliance across languages with scarce training data.

**Where to start.** Explore cross lingual retrieval over a normalised agronomic knowledge structure with an explicit compliance checking stage against permitted input registers. Build an evaluation set validated by agricultural extension officers. Report harmful recommendation rate as a primary metric, and measure performance per language rather than pooled.


### AGT-14: Toward Autonomous Farm Management Agents with Long Horizon Planning and Economic Accountability

**Areas.** Artificial General Intelligence, Autonomous Planning

**Problem.** A farm manager integrates agronomy, machinery logistics, labour, market prices, weather and credit over a season, with decisions that are irreversible and separated from their consequences by months. This is a natural testbed for long horizon autonomous planning under partial observability. Current agents cannot maintain a coherent plan across such a horizon or attribute a poor outcome to the decision that caused it. The open problem is an architecture supporting seasonal horizon planning with credit assignment that a farmer can audit and contest.

**Where to start.** Explore hierarchical planning with an explicit economic model as the reward substrate, combined with counterfactual attribution that identifies which decisions contributed to the realised margin. Evaluate in a coupled agronomic and economic simulator across multiple synthetic seasons, then in a limited real trial. Include the farmer’s ability to override as a first class element of the design.


### AGT-15: Small Language Model Orchestration for Offline Capable Ambient Assistants under Strict Token and Memory Budgets

**Areas.** Token Optimisation, Large Language Models

**Problem.** Household assistants must respond within a few hundred milliseconds, work when the internet connection fails, and run on hardware costing a small fraction of a server accelerator. Large models satisfy capability but not cost, latency or offline operation, while small models fail on compositional household requests. The open problem is an orchestration scheme in which a small local model handles the majority of interactions and escalates selectively, with total token expenditure and memory footprint as first class optimisation targets rather than afterthoughts.

**Where to start.** Explore learned escalation policies conditioned on predicted local competence, aggressive conversational state compression, and speculative decoding with a local draft model. Measure end to end latency at high percentiles and offline task coverage. Report capability against monetary cost per thousand interactions.


### AGT-16: Household Scale Autonomous Agents with Multi Resident Preference Conflict Resolution

**Areas.** Artificial General Intelligence, Multi Agent Systems

**Problem.** A home contains multiple residents with conflicting preferences over temperature, lighting, media, spending and privacy, and children whose requests must be treated differently from adults. An autonomous household agent therefore faces a social choice problem embedded in a control problem, with no single principal to optimise for. The open problem is an agent architecture that aggregates conflicting preferences transparently, respects asymmetric authority within a household, and can explain to any resident why a decision went against them.

**Where to start.** Explore social choice mechanisms embedded in the control policy with authority weights that are explicit and configurable, plus explanation generation grounded in the aggregation rule. Study manipulation resistance, since residents will learn to game the system. Evaluate with real multi person households over an extended deployment rather than in simulation only.


### AGT-17: Adversarially Robust Retrieval Augmented Generation against Indirect Prompt Injection in Autonomous Agents

**Areas.** Retrieval Augmented Generation, Large Language Model Security

**Problem.** An agent that reads documents, web pages or emails and then acts can be hijacked by instructions embedded in the content it retrieves, because the model does not reliably distinguish data from instruction. This is currently the principal security barrier to deploying autonomous agents with real permissions. The open problem is an architecture that enforces a separation between retrieved content and the instruction channel with a guarantee stronger than prompt level mitigation.

**Where to start.** Investigate architectural separation such as constrained decoding over a permitted action grammar, provenance tagging that survives through the model, and privilege scoping in which retrieved content cannot elevate capability. Build a benchmark of adaptive injection attacks including obfuscated and multilingual payloads. Report attack success rate against capability retention.


### AGT-18: Token Efficient Automated Incident Triage and Reporting for Security Operations Centres

**Areas.** Token Optimisation, Applied Large Language Models

**Problem.** Analysts spend a large fraction of their time reconstructing what happened from telemetry and writing incident narratives. Language model assistance is effective but the cost of feeding full telemetry context for every alert is prohibitive at enterprise alert volumes. The open problem is a triage pipeline that selects the minimal evidential context sufficient for a correct determination, with the sufficiency verified rather than assumed.

**Where to start.** Investigate learned evidence selection guided by an information sufficiency criterion, with hierarchical summarisation of telemetry and caching of recurring infrastructure context. Validate that determinations made on reduced context match those made on full context. Report analyst time saved and cost per alert triaged alongside determination accuracy.


### AGT-19: Containment Architectures and Evaluation Protocols for Highly Capable Autonomous Cyber Agents

**Areas.** Artificial Superintelligence Safety, Governance

**Problem.** Autonomous agents capable of discovering vulnerabilities and composing exploits are approaching a capability level at which the offence and defence balance is materially affected, and the evaluation of such capability is itself hazardous. The open problem is the design of containment architectures and evaluation protocols that permit rigorous measurement of dangerous capability without creating the capability’s uncontrolled availability, together with a defensible threshold framework for when further scaling should be paused.

**Where to start.** Investigate sandboxed evaluation environments with formally verified isolation, staged capability elicitation with pre committed stopping rules, and information hazard controls over what results are published. Engage with existing frontier evaluation frameworks and propose measurable improvements. This work is primarily architectural and empirical rather than model building, and should be conducted with institutional ethics oversight.


### AGT-20: Generalist Embodied Driving Agents with Verified Operational Design Domain Awareness

**Areas.** Artificial General Intelligence, Embodied AI

**Problem.** End to end foundation models for driving demonstrate broad competence but have no reliable internal notion of the boundary of their competence, so they behave confidently in conditions they have never encountered. Safe deployment requires the system to recognise that it has left its operational design domain and to hand over or achieve a minimal risk condition. The open problem is a verified competence boundary detector for a generalist driving policy, where the boundary is defined by behavioural evidence rather than by a hand written condition list.

**Where to start.** Investigate learned out of domain detection over the policy’s internal representations, calibrated against demonstrated performance degradation, with the handover behaviour treated as a verified fallback controller. Evaluate on deliberately out of domain conditions withheld from training. Report detection latency relative to the time required for a safe handover.


### AGT-21: Retrieval Augmented Maintenance Assistants Grounded in Machine Specific Configuration and History

**Areas.** Retrieval Augmented Generation, Industrial Knowledge

**Problem.** Maintenance technicians need procedures that account for the specific configuration, revision level and repair history of the machine in front of them, whereas retrieval over generic manuals returns procedures that are correct for a different revision and can be dangerous when applied. The open problem is retrieval and generation that is conditioned on verified machine identity and configuration state, with refusal when the applicable documentation cannot be confirmed.

**Where to start.** Investigate retrieval keyed on a machine digital identity with configuration aware filtering and explicit applicability verification before a procedure is presented, plus refusal behaviour when applicability is uncertain. Evaluate with a corpus containing multiple revisions of similar procedures. Report the rate of presenting inapplicable procedures, which is the safety relevant metric.


### AGT-22: Autonomous Process Engineering Agents that Propose, Simulate and Justify Manufacturing Changes

**Areas.** Artificial General Intelligence, Scientific Discovery

**Problem.** Improving a manufacturing process requires hypothesis formation, simulation, experimental design, physical trial and economic justification, a loop that is currently entirely human. An agent capable of closing this loop would represent general capability within an engineering discipline. The open problem is an agent that proposes process changes, validates them in simulation, designs a minimal physical trial and produces a justification that a process engineer can audit and reject.

**Where to start.** Investigate an agent architecture combining a physical simulator, an experimental design module and a cost model, with mandatory human approval gates and a record of the reasoning behind each proposal. Evaluate the quality of proposed changes against those generated by experienced engineers. Measure the fraction of proposals that survive engineering scrutiny.


### AGT-23: Retrieval Augmented Grid Operator Support with Verified Procedural Compliance under Emergency Conditions

**Areas.** Retrieval Augmented Generation, Decision Support

**Problem.** During a grid emergency, an operator must apply the correct procedure from a large and jurisdictionally specific body of operating instructions under severe time pressure. A retrieval assistant that surfaces a plausible but incorrect procedure creates a new failure mode. The open problem is retrieval and presentation that verifies the applicability of a procedure to the current system state and jurisdiction, and that fails visibly rather than guessing.

**Where to start.** Explore retrieval conditioned on structured system state with mechanical precondition checking of each candidate procedure against telemetry, and presentation that shows the evidence for applicability. Evaluate with historical emergency events and operator assessment. Report inapplicable procedure presentation rate and time to correct action.


### AGT-24: Autonomous Grid Operation Agents with Verified Human Override and Escalation Semantics

**Areas.** Artificial General Intelligence, Critical Infrastructure Autonomy

**Problem.** Increasing automation of grid operation raises the prospect of agents that manage contingencies faster than human operators can follow, which creates a control transfer problem: the human remains accountable while lacking the situational awareness to intervene meaningfully. The open problem is an autonomy architecture in which the agent maintains the operator’s situational awareness as an explicit objective and in which override remains effective at every level of automation.

**Where to start.** Investigate agent designs with awareness maintenance as a component of the objective function, formal verification of override paths, and evaluation with professional operators in a control room simulator. Measure operator situational awareness and intervention effectiveness, not only automation performance. Include analysis of automation induced skill degradation over time.


### AGT-25: Conversational Commerce Agents with Verified Product Grounding and Regulatory Claim Compliance

**Areas.** Large Language Models, Retrieval Augmented Generation

**Problem.** Assistants that recommend products generate claims about specifications, compatibility, safety and regulatory status. An unsupported claim about a product creates legal liability for the retailer and real harm to the customer, and catalogue data is itself inconsistent and frequently wrong. The open problem is a generation architecture in which every product claim is traced to a verified catalogue attribute and in which claims requiring regulatory backing are blocked when that backing is absent.

**Where to start.** Explore attribute level grounding with a claim classifier that identifies regulated claim types and enforces stricter evidence requirements for them, plus detection of catalogue inconsistency. Build an evaluation corpus with deliberately erroneous catalogue entries. Report unsupported claim rate stratified by claim risk category.


### AGT-26: Autonomous Supply Chain Agents with Negotiation Capability and Auditable Commercial Accountability

**Areas.** Artificial General Intelligence, Multi Agent Systems

**Problem.** Agents that autonomously source, negotiate and commit to purchase orders across a supplier network would compress procurement cycles substantially, but an agent that commits an organisation contractually raises questions of authority, auditability and collusion, particularly when the counterparty is also an agent. The open problem is a negotiation architecture with enforceable authority limits, complete auditability of the reasoning behind each commitment, and demonstrated resistance to tacit collusion between automated counterparties.

**Where to start.** Investigate agent negotiation with cryptographically enforced mandate limits, structured records of concession reasoning, and explicit testing for emergent collusive equilibria in repeated automated negotiation. Evaluate in a multi agent market simulation with human procurement professionals as a baseline. Treat the competition law implications as a substantive section.


### AGT-27: Token Efficient Citizen Service Agents at National Scale under Public Budget and Equity Constraints

**Areas.** Token Optimisation, Public Service Delivery

**Problem.** A national citizen service assistant must serve very large query volumes in many languages at a cost per interaction that a public budget can sustain, without providing systematically worse service in less resourced languages or to citizens with lower digital literacy. The open problem is cost optimisation that does not silently allocate cheaper and weaker models to the populations already least well served.

**Where to start.** Explore routing and compression strategies with an explicit equity constraint on service quality across language and demographic groups, and measurement of resolution quality per group. Evaluate on real service interaction distributions. Report cost per resolved interaction alongside the quality gap between best and worst served groups.


### AGT-28: Governance Architectures and Capability Thresholds for Increasingly General Public Sector AI Systems

**Areas.** Artificial Superintelligence Governance, Policy

**Problem.** As systems deployed in public administration become more general, the existing procurement, audit and accountability apparatus, which assumes a bounded tool with a fixed function, ceases to apply. The open problem is a governance architecture with measurable capability thresholds triggering escalating oversight, designed to be implementable by a public body with realistic technical capacity rather than by a frontier laboratory.

**Where to start.** Investigate operationalisable capability measurement tied to defined oversight tiers, with the measurement procedure itself auditable and resistant to gaming by vendors. Ground the proposal in an analysis of existing public procurement and audit practice. Validate through structured engagement with public administrators and produce an implementable specification rather than a set of principles.
