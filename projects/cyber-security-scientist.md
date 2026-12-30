# Cyber Security Scientist

Safe models, data, devices and agents.

[Back to all roles and how to apply](../README.md)

## Build projects

### CYB-01: Prompt Injection Through the Data Path

**Areas.** AI Security, Agentic AI, LLM, FDE

**Problem.** Build a retrieval or agent application, then attack it with indirect prompt injection planted in the documents, web pages or tool outputs it consumes. Construct a corpus of injection techniques, measure the success rate of each against the undefended system, then implement layered defences such as input isolation, instruction hierarchy, output filtering and privilege separation, and measure the residual success rate of each defence.

**Why it matters.** The moment an agent reads untrusted content, every document becomes an instruction channel, and this is the defining security problem of agentic systems.

**Data.** A document corpus you poison yourself with planted payloads at varying subtlety; public injection collections and the indirect injection literature for technique inspiration. All testing is confined to your own system.

**Tools.** Python, a RAG or agent stack of your choice, open and hosted models for comparison, Rebuff or LLM Guard as off-the-shelf defences, pytest for the attack suite.

**Where to start.** Privilege separation is the only defence with a real security argument behind it, as filtering is a cat-and-mouse game; design your system so a compromised generation step simply cannot reach a dangerous tool, and measure what that costs in capability. Report residual success rather than claiming prevention. Keep everything inside your own infrastructure and document the ethics properly, since this is offensive-technique work conducted for defensive purposes.


### CYB-02: Data Poisoning and Backdoors in the Training Supply Chain

**Areas.** AI Security, DL, Trustworthy AI

**Problem.** Demonstrate a backdoor attack on a model you train, where a small fraction of poisoned training examples causes a targeted misclassification on inputs carrying a trigger while leaving clean accuracy intact. Then evaluate defences: activation clustering, spectral signatures, fine-pruning and data provenance checks, measuring detection rate against poisoning fraction and trigger subtlety.

**Why it matters.** Models are trained on scraped data and downloaded weights, and almost nobody verifies either.

**Data.** CIFAR-10 or GTSRB traffic signs for the vision backdoor, or a text classification set for the NLP variant; you create the poisoned subsets, and the poisoning recipe is part of the deliverable.

**Tools.** Python, PyTorch, the Adversarial Robustness Toolbox or BackdoorBox, timm, scikit-learn for the defence analysis, matplotlib.

**Where to start.** The alarming result is how small the poisoning fraction can be while remaining effective, often well under one per cent, and establishing that curve on your own data is the core experiment. Defences work well against the obvious triggers used in papers and much worse against subtle blended ones, so vary trigger subtlety deliberately. Confine everything to your own models and datasets, and write the responsible-disclosure framing into the report.


### CYB-03: Adversarial Robustness: What Actually Survives an Adaptive Attack

**Areas.** AI Security, DL, CV, Evaluation

**Problem.** Implement several defences against adversarial examples, including adversarial training, input transformation and randomised smoothing, and evaluate each against an adaptive attacker who knows the defence. Show which defences are genuinely robust and which merely obscure gradients, and report the clean-accuracy cost of real robustness.

**Why it matters.** Most published defences fall to an attacker who knows the defence, and learning to attack properly is how one learns to defend.

**Data.** CIFAR-10 and a subset of ImageNet for the standard setting; RobustBench for reference numbers and pretrained robust models to compare against.

**Tools.** Python, PyTorch, torchattacks or Foolbox, AutoAttack as the standard-setting evaluation, RobustBench, Colab or Kaggle GPU.

**Where to start.** Gradient masking is the classic trap: a defence shows excellent accuracy under PGD and collapses under AutoAttack, and reproducing that collapse yourself teaches more than any amount of reading. Always report accuracy under AutoAttack at a stated perturbation budget, since it is the community’s agreed evaluation floor. Adversarial training genuinely works and genuinely costs clean accuracy and compute; quantify that trade-off rather than treating robustness as free.


### CYB-04: Model Extraction and the Economics of Stealing a Model

**Areas.** AI Security, ML, FDE

**Problem.** Mount a model extraction attack against a model you have deployed yourself, training a clone from query responses alone, and measure the extraction cost in queries and rupees to reach a given fidelity. Then evaluate defences, including rate limiting, output perturbation, watermarking and confidence truncation, measuring both the increase in extraction cost and the degradation they impose on legitimate users.

**Why it matters.** If a model can be cheaply cloned through its API, the business around it has no moat.

**Data.** Deploy your own victim model on a standard task such as CIFAR-10 or a tabular classifier; the attack queries are generated by you, with and without access to in-distribution data, since that distinction dominates the cost.

**Tools.** Python, PyTorch, an API wrapper with instrumented logging, knockoff-nets-style extraction, a watermarking implementation, FastAPI, matplotlib.

**Where to start.** The decisive variable is whether the attacker has in-distribution data, and quantifying how much cheaper extraction becomes with it is the project’s cleanest result. Measure fidelity, agreement with the victim on its own predictions, rather than only accuracy, because a clone can be accurate without being a copy. Every defence taxes legitimate users, so plot defence strength against legitimate-user degradation and let the curve make the argument.


### CYB-05: Supply Chain Security for Machine Learning Artefacts

**Areas.** AI Security, MLOps, Systems, FDE

**Problem.** Build a scanning and attestation pipeline for machine learning artefacts: detect unsafe serialisation formats, scan model files and dependencies for known vulnerabilities, verify signatures, and produce a signed bill of materials for a model. Demonstrate the risk concretely with a benign payload in a pickle-serialised model that executes on load, inside your own sandbox.

**Why it matters.** A model file is executable code in most formats, and teams download them from the internet without a second thought.

**Data.** Public model repositories as the scanning target population, your own deliberately crafted unsafe artefact for the demonstration, and public vulnerability databases for the dependency scan.

**Tools.** Python, picklescan and ModelScan, Safetensors as the safe alternative, Syft and Grype for software bills of materials, Sigstore or cosign for signing, GitHub Actions, Docker with network isolation.

**Where to start.** The pickle demonstration must run inside a locked-down container with no network access, and the report must say so explicitly. Scan a sample of public models and report what fraction use unsafe formats; the number is usually higher than people expect and it makes the case on its own. The signing and attestation half is less dramatic and more useful, since it is the part an organisation can actually adopt.


## Research projects

### CYB-06: Adversarially Robust Fraud Detection for High Frequency Payment Streams with Concept Drift

**Areas.** Cyber Security, Streaming Machine Learning

**Problem.** Payment fraud detectors face an adversary that observes rejection decisions and adapts, producing a drift that is strategic rather than natural. Detectors that adapt to drift can be deliberately poisoned by an adversary who feeds benign patterns to shift the decision boundary before attacking. The open problem is a streaming detector that distinguishes strategic drift from natural drift and that bounds the damage an adaptive adversary can inflict on the model through its own feedback loop.

**Where to start.** Consider a game theoretic formulation in which the update rule is itself the strategy, with robust aggregation of feedback and delayed label handling since fraud labels arrive weeks late. Evaluate against a simulated adaptive adversary rather than only against replayed historical fraud. Report cost weighted metrics reflecting the asymmetry between false positives and missed fraud.


### CYB-07: Privacy Preserving Vector Search over Clinical Embeddings with Formal Re Identification Bounds

**Areas.** Vector Databases, Privacy

**Problem.** Embedding vectors derived from clinical text and images are frequently treated as de identified, but embedding inversion and membership inference attacks have shown that substantial protected information is recoverable. Hospitals nonetheless need similar patient retrieval for cohort discovery and case based reasoning. The open problem is a vector index that supports accurate approximate nearest neighbour search while providing a quantified bound on re identification risk under a defined attacker model.

**Where to start.** Explore noise calibrated embedding transformations, quantisation as a privacy mechanism, and secure index partitioning, with utility measured as retrieval recall at fixed privacy budget. Implement concrete inversion and membership inference attacks as the empirical validation. Characterise the privacy and recall frontier rather than reporting a single configuration.


### CYB-08: Adversarial Resilience of Agricultural Sensor Networks against Spoofing and Data Poisoning

**Areas.** Cyber Security, Internet of Things

**Problem.** As farm decisions become automated, the sensor network becomes an attack surface. Falsified soil moisture readings can induce over irrigation, and poisoned historical data can degrade a yield model across an entire cooperative. Agricultural sensor deployments have weak physical security, intermittent connectivity and severe power constraints that rule out conventional cryptographic monitoring. The open problem is anomaly detection and trust management that operates within these constraints and distinguishes a spoofed sensor from a genuinely anomalous field condition.

**Where to start.** Explore physical consistency checking across correlated sensors and agronomic plausibility models as the detection substrate, with lightweight reputation propagation. Construct realistic attack scenarios including slow drift attacks designed to evade thresholding. Measure detection latency and the cost of false accusations against honest sensors.


### CYB-09: Privacy Preserving Non Intrusive Load Disaggregation with Formal Inference Bounds on Occupant Behaviour

**Areas.** Machine Learning, Privacy

**Problem.** Disaggregating whole home electricity consumption into appliance level usage enables efficiency services, but the same signal reveals occupancy, sleep schedule, illness and household composition. Utilities and vendors currently rely on policy promises rather than technical guarantees. The open problem is a disaggregation method that retains utility for energy feedback while providing a proven bound on what an adversary observing the released output can infer about sensitive behavioural attributes.

**Where to start.** Investigate representation learning with an explicit adversarial inference channel, combined with differential privacy applied at the level of behavioural attributes rather than individual samples. Implement concrete attribute inference attacks as validation. Characterise the frontier between disaggregation accuracy and attribute inference advantage.


### CYB-10: Intrusion Detection for Consumer Internet of Things under Encrypted Traffic and Severe Class Imbalance

**Areas.** Cyber Security, Network Analytics

**Problem.** Consumer devices are frequently compromised and recruited into botnets, but detection must operate on encrypted traffic without payload inspection, on a gateway with limited compute, and against attacks that appear at a rate of a few events among billions of benign flows. Published detectors report excellent results on balanced benchmarks that bear no relation to this operating point. The open problem is a gateway detector that maintains a usable alert rate at realistic base rates while resisting evasion through traffic shaping.

**Where to start.** Consider side channel features from encrypted flows combined with device behavioural fingerprints and a detection threshold analysed under realistic base rates. Include an adaptive adversary that shapes traffic to mimic benign patterns. Report precision at operationally acceptable alert volumes per household per week.


### CYB-11: Provably Bounded Backdoor Risk in Models Trained on Third Party and Web Scraped Data

**Areas.** Cyber Security, Machine Learning Security

**Problem.** Modern models are trained on data whose provenance cannot be verified, creating an opening for data poisoning that installs a backdoor triggered by an attacker chosen pattern. Existing defences are empirical and are repeatedly broken by adaptive attacks. The open problem is a training procedure that provides a certified bound on the influence any bounded fraction of poisoned samples can exert on the learned function, at accuracy levels competitive with standard training.

**Where to start.** Investigate certified defences based on partitioned ensembles or robust aggregation with formal influence bounds, and quantify the accuracy cost of certification. Evaluate against adaptive attacks designed with full knowledge of the defence. Report the certified radius achieved at each accuracy level rather than only empirical robustness.


### CYB-12: Low Signal Lateral Movement Detection in Enterprise Graphs under Extreme Base Rate Imbalance

**Areas.** Graph Learning, Anomaly Detection

**Problem.** An advanced intruder moves slowly through an enterprise network using credentials and protocols that are individually legitimate. Detection therefore depends on the structure of the sequence of accesses rather than any single event, and the base rate is such that a detector with excellent laboratory precision produces thousands of daily false alerts at enterprise scale. The open problem is a graph based detector whose alert volume is operationally sustainable at realistic base rates while detecting campaigns that unfold over weeks.

**Where to start.** Explore temporal graph representation learning over authentication and process lineage, with detection framed as identifying anomalous subgraph evolution rather than anomalous nodes. Evaluate with realistic red team campaigns embedded in genuine enterprise telemetry. Report detection rate at a fixed analyst budget of alerts per day.


### CYB-13: Adversarially Robust Retrieval Augmented Generation against Indirect Prompt Injection in Autonomous Agents

**Areas.** Retrieval Augmented Generation, Large Language Model Security

**Problem.** An agent that reads documents, web pages or emails and then acts can be hijacked by instructions embedded in the content it retrieves, because the model does not reliably distinguish data from instruction. This is currently the principal security barrier to deploying autonomous agents with real permissions. The open problem is an architecture that enforces a separation between retrieved content and the instruction channel with a guarantee stronger than prompt level mitigation.

**Where to start.** Investigate architectural separation such as constrained decoding over a permitted action grammar, provenance tagging that survives through the model, and privilege scoping in which retrieved content cannot elevate capability. Build a benchmark of adaptive injection attacks including obfuscated and multilingual payloads. Report attack success rate against capability retention.


### CYB-14: Automated Exploitability Assessment of Discovered Vulnerabilities with Calibrated Confidence

**Areas.** Deep Learning, Program Analysis

**Problem.** Vulnerability scanners produce far more findings than any organisation can remediate, and severity scores are generic rather than specific to the deployed configuration. Deciding which findings are actually exploitable in context is the bottleneck. The open problem is an automated assessment that reasons over code, configuration and reachability to produce a calibrated probability of exploitability, with the calibration validated rather than assumed.

**Where to start.** Consider combining static reachability analysis with learned models over code and configuration context, producing probabilities validated against confirmed exploitation outcomes. Evaluate calibration explicitly with reliability diagrams. Measure the reduction in remediation effort at fixed residual risk.


### CYB-15: Reinforcement Learning for Autonomous Cyber Defence with Guaranteed Non Disruption of Business Operations

**Areas.** Reinforcement Learning, Autonomous Response

**Problem.** Automated response agents can isolate hosts and revoke credentials faster than human analysts, but an incorrect containment action during business hours can cost more than the intrusion. Reward functions that penalise disruption in expectation still permit catastrophic individual actions. The open problem is a defence policy with hard constraints on business disruption that hold in every episode, learned in an environment where the attacker also adapts.

**Where to start.** Explore constrained reinforcement learning with shielded action spaces derived from a business criticality model, trained against an adaptive attacker in a co evolutionary setting. Evaluate on a realistic enterprise emulation environment. Report containment effectiveness alongside worst case rather than average disruption.


### CYB-16: Deepfake and Synthetic Media Attribution that Generalises to Unseen Generators

**Areas.** Computer Vision, Media Forensics

**Problem.** Detectors trained on outputs of known generative models collapse when a new generator or a new post processing pipeline appears, and social media compression removes the artefacts most detectors rely upon. Attribution, meaning identification of which generator produced a piece of media, is even less robust. The open problem is a forensic method whose signal derives from properties common to a class of generative processes rather than artefacts of a specific model, and that survives realistic distribution channels.

**Where to start.** Investigate detection based on physical or statistical inconsistencies that any synthesis process must produce, evaluated strictly on generators released after the training data was fixed. Include realistic social media compression and re encoding in the evaluation pipeline. Report performance separately for each unseen generator rather than pooled.


### CYB-17: Secure and Efficient Vector Database Access Control for Multi Tenant Retrieval Systems

**Areas.** Vector Databases, Access Control

**Problem.** Enterprise retrieval systems serve many tenants and many permission levels from a shared vector index, and applying access control as a post filter over nearest neighbour results silently degrades recall for restricted users while leaking information about the existence of inaccessible documents. The open problem is an index design that enforces access control during search with bounded recall loss and no existence leakage across permission boundaries.

**Where to start.** Explore permission aware graph construction and partitioning strategies with formal analysis of information leakage through result set characteristics and query latency. Measure recall degradation as a function of permission selectivity. Include timing side channel analysis in the security evaluation.


### CYB-18: Token Efficient Automated Incident Triage and Reporting for Security Operations Centres

**Areas.** Token Optimisation, Applied Large Language Models

**Problem.** Analysts spend a large fraction of their time reconstructing what happened from telemetry and writing incident narratives. Language model assistance is effective but the cost of feeding full telemetry context for every alert is prohibitive at enterprise alert volumes. The open problem is a triage pipeline that selects the minimal evidential context sufficient for a correct determination, with the sufficiency verified rather than assumed.

**Where to start.** Investigate learned evidence selection guided by an information sufficiency criterion, with hierarchical summarisation of telemetry and caching of recurring infrastructure context. Validate that determinations made on reduced context match those made on full context. Report analyst time saved and cost per alert triaged alongside determination accuracy.


### CYB-19: Data Engineering for Petabyte Scale Security Telemetry with Retroactive Threat Hunting Guarantees

**Areas.** Data Engineering, Large Scale Systems

**Problem.** When a new indicator of compromise is published, an organisation must determine whether it appeared in its environment during the preceding months, which requires querying historical telemetry that is too voluminous to retain in a queryable form and too expensive to rehydrate from archive. The open problem is a storage and indexing architecture that guarantees the ability to answer defined classes of retroactive questions within a bounded time and cost, at a retention cost that organisations can actually afford.

**Where to start.** Explore sketch based and probabilistic summaries with formal false negative guarantees for the supported query classes, combined with tiered storage and query planning across tiers. Characterise which classes of retroactive question can and cannot be answered from summaries. Report cost per terabyte per month against retroactive query coverage.


### CYB-20: Containment Architectures and Evaluation Protocols for Highly Capable Autonomous Cyber Agents

**Areas.** Artificial Superintelligence Safety, Governance

**Problem.** Autonomous agents capable of discovering vulnerabilities and composing exploits are approaching a capability level at which the offence and defence balance is materially affected, and the evaluation of such capability is itself hazardous. The open problem is the design of containment architectures and evaluation protocols that permit rigorous measurement of dangerous capability without creating the capability’s uncontrolled availability, together with a defensible threshold framework for when further scaling should be paused.

**Where to start.** Investigate sandboxed evaluation environments with formally verified isolation, staged capability elicitation with pre committed stopping rules, and information hazard controls over what results are published. Engage with existing frontier evaluation frameworks and propose measurable improvements. This work is primarily architectural and empirical rather than model building, and should be conducted with institutional ethics oversight.


### CYB-21: Security of Vehicle to Everything Communication against Coordinated Sybil and Falsified Message Attacks

**Areas.** Cyber Security, Vehicular Networks

**Problem.** Cooperative perception and coordination depend on messages from other vehicles and infrastructure, which creates an attack surface in which falsified position or hazard messages can induce dangerous manoeuvres across many vehicles simultaneously. Cryptographic authentication establishes identity but not truthfulness. The open problem is plausibility validation of cooperative messages against local sensing under real time constraints, resistant to coordinated attackers holding valid credentials.

**Where to start.** Explore consistency checking between received messages and local perception with a trust model that degrades gracefully when local sensing is limited, and analysis of coordinated attacker strategies. Evaluate the detection latency against the time available to avoid a hazard. Report false rejection of honest messages, which itself creates risk.


### CYB-22: Industrial Control System Intrusion Detection that Distinguishes Attack from Physical Process Fault

**Areas.** Cyber Security, Cyber Physical Systems

**Problem.** An anomaly in a control system may indicate an intrusion or an ordinary equipment fault, and the correct response differs completely between the two. Current detectors flag the anomaly without discriminating, so operators either ignore alerts or halt production unnecessarily. The open problem is discrimination between malicious manipulation and physical fault using the joint evidence of process physics and network behaviour, under the constraint that no traffic may be blocked or delayed.

**Where to start.** Investigate joint modelling of process invariants and network semantics, with the discrimination framed as hypothesis testing between a fault model and an attacker model. Evaluate on a physical or high fidelity control testbed with both injected faults and injected attacks. Report the confusion between the two classes explicitly.


### CYB-23: Cyber Physical Attack Detection in Advanced Metering Infrastructure with Physical Consistency Verification

**Areas.** Cyber Security, Cyber Physical Systems

**Problem.** Coordinated manipulation of metering data can conceal energy theft, distort state estimation and mislead demand response, and because the manipulation is applied at the data layer rather than the physical layer, purely statistical detectors can be evaded by an attacker who preserves the statistical profile. The open problem is detection grounded in physical conservation laws across the distribution network, robust to attackers who understand those laws and craft consistent falsifications.

**Where to start.** Investigate detection based on network wide energy balance and impedance consistency, with formal analysis of the attack space that remains undetectable and its achievable impact. Evaluate against attackers with increasing knowledge of the network topology. Report the residual undetectable impact rather than only the detection rate.
