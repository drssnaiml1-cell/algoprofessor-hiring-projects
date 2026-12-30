# AI Architect

Data platforms, retrieval, serving and secure infrastructure.

[Back to all roles and how to apply](../README.md)

## Build projects

### ARC-01: Speculative Decoding on Commodity Hardware

**Areas.** LLM Optimization, DL, Systems

**Problem.** Implement speculative decoding with a small draft model and a large target model, and characterise the actual speed-up as a function of draft model size, acceptance threshold, draft length and domain. Show where speculation loses: the configurations where verification overhead exceeds the tokens saved.

**Why it matters.** Latency is the product; speculative decoding is the cheapest known way to buy it back.

**Data.** No data collection needed for the mechanism. Evaluate throughput and output equivalence on Alpaca instructions, HumanEval for code, and a long-form summarisation set, so that acceptance rate is measured across genuinely different token distributions.

**Tools.** Python, PyTorch, Hugging Face assisted\_generation as the reference, then a hand-written implementation, vLLM for a production comparison, NVIDIA Nsight or simple CUDA event timers, a single T4 or L4 GPU.

**Where to start.** Write the naive version yourself before using the library one, because the acceptance-rejection step is where the subtlety lives and reading it in a library teaches you less. Verify output distribution equivalence, not just speed; a fast implementation that changes the output distribution is a bug, and the standard test is to compare greedy outputs exactly. Acceptance rate varies enormously by domain; code accepts far better than open prose, and explaining why is the interesting part of your report.


### ARC-02: KV-Cache Budgeting for Long-Context Serving

**Areas.** LLM Optimization, DL, Systems

**Problem.** Compare KV-cache compression strategies under a fixed memory budget: sliding window, attention-sink retention, heavy-hitter eviction (H2O-style), and quantized cache. Measure retrieval accuracy in long documents, generation quality and tokens per second per gigabyte as the budget tightens.

**Why it matters.** Context length is sold as a feature and paid for in memory; whoever makes long context cheap wins the serving market.

**Data.** LongBench for long-context tasks; a needle-in-a-haystack probe you construct at several depths and context lengths; Indian legal judgments or NCERT textbooks as a long-document corpus with natural structure.

**Tools.** Python, PyTorch, Transformers with custom attention hooks, vLLM or SGLang for the baseline server, memory profiling with torch.cuda.memory\_stats, seaborn for the budget-quality heatmaps.

**Where to start.** Build the needle probe first; it is a two-day job and it is the only instrument that will show you clearly where each policy fails. Expect eviction policies to look excellent on perplexity and bad on retrieval, which is exactly the discrepancy worth reporting. Watch for the attention-sink effect: dropping the first few tokens degrades quality far more than their count suggests, and discovering that yourself is more valuable than reading it.


### ARC-03: Streaming Lakehouse with Exactly-Once Guarantees

**Areas.** Data Engineering, Systems, FDE

**Problem.** Build a streaming ingestion pipeline from an event source into a lakehouse table, and prove the delivery guarantee you claim. Inject failures deliberately: kill the consumer mid-batch, replay a partition, deliver duplicates and out-of-order events, then show whether the sink ends up correct. Compare at-least-once with deduplication against transactional exactly-once on correctness, latency and cost.

**Why it matters.** Every analytics company eventually rebuilds this layer; understanding its failure modes is a durable skill.

**Data.** A synthetic event generator you write, modelled on a real schema such as ride bookings or payment events, running at a controlled rate; NYC TLC or Olist e-commerce data replayed as a stream to give realistic distributions.

**Tools.** Python, Apache Kafka or Redpanda, Spark Structured Streaming or Flink, Delta Lake or Apache Iceberg, MinIO for object storage, Docker Compose, Prometheus and Grafana.

**Where to start.** The chaos experiments are the project; a pipeline that has never been killed mid-batch has not been tested. Build a correctness oracle first: an independent count of what was produced, so you can prove what arrived. Exactly-once is a property of the whole path including the sink, and discovering where your claimed guarantee actually breaks is the finding worth reporting.


### ARC-04: Data Contracts and Automated Quality Gates

**Areas.** Data Engineering, MLOps, Data Science

**Problem.** Implement data contracts between a producer and a consumer, enforced automatically in continuous integration and at runtime, covering schema, semantics, distribution and freshness. Build a fault catalogue of at least ten realistic data defects, and measure what fraction each layer of checking catches and how long each check costs.

**Why it matters.** Bad data reaches production far more often than bad models, and it is cheaper to stop at the boundary.

**Data.** Any multi-source open dataset with genuine messiness: data.gov.in municipal datasets, OpenAQ air quality feeds, or GTFS transit feeds, with a fault injector you write to create each defect class.

**Tools.** Python, Great Expectations or Soda or Pandera, dbt for transformation tests, Apache Airflow or Dagster, DuckDB, Pydantic, GitHub Actions.

**Where to start.** Distributional checks are where the interesting engineering lives: a column that is still a valid float but whose mean has moved three standard deviations is the defect that silently corrupts a model. Measure false alarms too, since a quality gate that fires every day is switched off within a fortnight. Report the catch rate per defect class rather than a single aggregate, because schema checks catch everything easy and nothing important.


### ARC-05: Change Data Capture Without Downtime

**Areas.** Data Engineering, Systems

**Problem.** Implement change data capture from a transactional database into an analytical store, and measure replication lag, correctness after schema evolution, and behaviour during a primary failover. Compare log-based capture against query-based polling on lag, database load and completeness, especially for deletes, which polling misses entirely.

**Why it matters.** Keeping an analytical store in step with a live transactional database is the plumbing beneath every real-time dashboard.

**Data.** A transactional workload you generate against PostgreSQL or MySQL, seeded from an open order or booking dataset, with a load generator producing inserts, updates, deletes and periodic schema changes.

**Tools.** PostgreSQL with logical replication, Debezium, Kafka, ClickHouse or DuckDB as the analytical sink, Docker Compose, Python for the load generator, Grafana.

**Where to start.** Deletes and updates are where query-based polling fails, and demonstrating that failure with a concrete data divergence is more convincing than any architecture diagram. Schema evolution mid-stream is the second failure, so plan an ALTER TABLE into your experiment. Report lag percentiles under load, not the mean, because the tail is what breaks a dashboard’s credibility.


### ARC-06: Vector Database Benchmarking for Real Workloads

**Areas.** Data Engineering, Systems, LLM

**Problem.** Benchmark several vector databases on a workload that resembles production: mixed insert and query traffic, metadata filtering, deletions, and index rebuilds, at a scale of several million vectors. Measure recall against exact search, query latency percentiles, index build time, memory footprint and behaviour under concurrent writes, which is where published benchmarks go quiet.

**Why it matters.** Every AI product now carries a vector store, and the choice is usually made from a blog post rather than a measurement.

**Data.** Big-ANN benchmark datasets such as SIFT1M, GIST1M and Deep1B subsets; or embeddings you generate from a text corpus, which gives realistic clustering that random vectors do not.

**Tools.** Python, Qdrant, Milvus, Weaviate and pgvector, FAISS as the in-process reference, Docker Compose, locust or a custom async load generator, Grafana.

**Where to start.** Recall must be measured against exact nearest neighbours that you compute yourself, otherwise you are comparing speeds of systems returning different answers. Filtered search is the realistic case and the one where implementations diverge dramatically, so make it a first-class part of the benchmark. Concurrent write and query load is where most systems degrade, and it is the scenario most published comparisons omit.


### ARC-07: Feature Store with Point-in-Time Correctness

**Areas.** Data Engineering, MLOps, ML, FDE

**Problem.** Build a feature store supporting offline training and online serving from the same definitions, and demonstrate point-in-time correctness: that a training example built for time t contains only information available before t. Then deliberately break it and quantify how much apparent accuracy the leakage creates, which is the number that justifies the whole architecture.

**Why it matters.** Training-serving skew is the most expensive silent bug in applied machine learning, and the feature store exists to prevent it.

**Data.** A temporal prediction task over an open dataset with timestamps: Favorita demand, credit card fraud, or a churn task constructed from MovieLens activity.

**Tools.** Python, Feast or a hand-built implementation, DuckDB or Postgres for the offline store, Redis for the online store, pandas with as-of joins, pytest for the correctness tests.

**Where to start.** Build the leakage demonstration first; it is the motivation for everything else and it is dramatic. The as-of join is the technical core, so implement it yourself at least once before reaching for a framework. Write a test that compares a feature vector computed offline with the same vector computed online for the same entity and time, and run it in continuous integration, because that test is the entire value of a feature store.


### ARC-08: Reproducibility Audit of Published Results

**Areas.** MLOps, Evaluation, ML

**Problem.** Select three published papers with released code in one narrow area and attempt to reproduce their headline numbers exactly. Document every discrepancy, every undocumented dependency, every missing hyperparameter and every environment assumption, then produce a reproducibility scorecard and a containerised, pinned, working version of whichever one you get closest to.

**Why it matters.** Irreproducible results waste more research effort than any other single factor, and auditing them teaches rigour faster than producing them.

**Data.** Whatever datasets the chosen papers use. Choose papers from venues with artefact badges and recent code, in an area where the compute fits a free-tier GPU; this choice determines whether the project is feasible, so make it early.

**Tools.** Docker, conda or uv for pinned environments, Git, the authors’ repositories, MLflow or Weights & Biases for tracking, a written scorecard rubric.

**Where to start.** Timebox each paper to two weeks and record the attempt either way, because a documented failure to reproduce is a legitimate and useful result when the diagnosis is specific. Fix the random seed and report variance across seeds; many reported gains sit inside seed noise, and showing that is the most valuable thing this project can produce. Contact the authors politely if you hit a wall, and record the correspondence.


### ARC-09: Serving Benchmark: Throughput, Latency and the Cost per Thousand Requests

**Areas.** LLM Optimization, Systems, MLOps, FDE

**Problem.** Benchmark language model serving stacks under realistic load patterns and produce a cost model in rupees per thousand requests. Measure how continuous batching, tensor parallelism, quantization and prefix caching each change the throughput-latency frontier, and identify where each one stops paying.

**Why it matters.** Serving configuration, not model choice, determines whether an AI feature is profitable.

**Data.** Request traces you construct with realistic input and output length distributions, derived from a public conversation dataset such as LMSYS-Chat-1M, plus a bursty arrival process rather than uniform load.

**Tools.** Python, vLLM, SGLang, TGI or llama.cpp server, locust or vegeta for load generation, NVIDIA SMI for utilisation, a single cloud GPU instance with a known hourly price, matplotlib.

**Where to start.** Report the whole latency-throughput frontier, since a single throughput number is meaningless without the latency it was achieved at. Time-to-first-token and inter-token latency are perceived very differently by users and must be reported separately. Bursty arrivals expose queueing behaviour that uniform load hides, and the queueing behaviour is what causes production incidents.


### ARC-10: Carbon and Cost Accounting for the Model Lifecycle

**Areas.** MLOps, Sustainability, Data Science

**Problem.** Instrument a full model lifecycle, from data preparation through hyperparameter search, training, evaluation and serving, and account for the energy, emissions and rupee cost of each stage. Then find the reductions that do not cost accuracy: early stopping, smarter search, mixed precision, a smaller model, region selection, and report the savings.

**Why it matters.** Compute budgets and emissions budgets are both tightening, and almost nobody measures either at project level.

**Data.** Any training workload you run; use published grid-region carbon intensity factors from Electricity Maps or the Central Electricity Authority for India, and measured power draw from your own hardware.

**Tools.** Python, CodeCarbon or experiment-impact-tracker, NVIDIA SMI power sampling, MLflow, pandas, matplotlib.

**Where to start.** Hyperparameter search usually dwarfs the final training run in total cost, and quantifying that ratio on your own project is the most surprising and most actionable number you will produce. Serving overtakes training for anything with real traffic, so project it over a plausible request volume rather than stopping at training. Be careful with emissions factors and state your assumptions, because the uncertainty is large and overstated precision undermines the work.


### ARC-11: Supply Chain Security for Machine Learning Artefacts

**Areas.** AI Security, MLOps, Systems, FDE

**Problem.** Build a scanning and attestation pipeline for machine learning artefacts: detect unsafe serialisation formats, scan model files and dependencies for known vulnerabilities, verify signatures, and produce a signed bill of materials for a model. Demonstrate the risk concretely with a benign payload in a pickle-serialised model that executes on load, inside your own sandbox.

**Why it matters.** A model file is executable code in most formats, and teams download them from the internet without a second thought.

**Data.** Public model repositories as the scanning target population, your own deliberately crafted unsafe artefact for the demonstration, and public vulnerability databases for the dependency scan.

**Tools.** Python, picklescan and ModelScan, Safetensors as the safe alternative, Syft and Grype for software bills of materials, Sigstore or cosign for signing, GitHub Actions, Docker with network isolation.

**Where to start.** The pickle demonstration must run inside a locked-down container with no network access, and the report must say so explicitly. Scan a sample of public models and report what fraction use unsafe formats; the number is usually higher than people expect and it makes the case on its own. The signing and attestation half is less dramatic and more useful, since it is the part an organisation can actually adopt.


## Research projects

### ARC-12: Hierarchical Vector Retrieval over Heterogeneous Financial Corpora with Temporal Validity Constraints

**Areas.** Retrieval Augmented Generation, Vector Databases

**Problem.** Financial retrieval systems must respect the fact that a document that was true in one quarter may be false in the next, and that using post event information produces look ahead bias that silently invalidates a backtest. Standard vector indexes have no notion of temporal validity, so a nearest neighbour search retrieves the semantically closest chunk regardless of whether it was knowable at the decision time. The open problem is an index structure and query semantics that enforce point in time correctness without discarding the efficiency of approximate nearest neighbour search.

**Where to start.** Explore time partitioned graph indexes with validity interval metadata pushed into the traversal predicate rather than applied as a post filter, since post filtering destroys recall. Analyse the recall and latency cost of predicate pushdown at varying selectivity. Demonstrate the elimination of look ahead bias by comparing backtest results with and without the constraint.


### ARC-13: Low Latency Feature Store Architecture with Guaranteed Training and Serving Consistency

**Areas.** Data Engineering, Systems

**Problem.** Training and serving skew, where a feature is computed one way in a batch pipeline and another way in a real time path, is among the most common causes of silent model degradation in production trading and risk systems. Current feature stores mitigate the problem by convention and discipline rather than by construction. The open problem is an architecture in which a single feature definition is compiled to both batch and streaming execution with a formal equivalence guarantee, under microsecond serving latency budgets.

**Where to start.** Consider a declarative feature specification language with a verified compilation path to both execution engines, and property based differential testing of the two artefacts. Measure the residual skew empirically at high percentiles, not at the mean. Quantify the downstream effect of eliminated skew on model performance in production conditions.


### ARC-14: Privacy Preserving Vector Search over Clinical Embeddings with Formal Re Identification Bounds

**Areas.** Vector Databases, Privacy

**Problem.** Embedding vectors derived from clinical text and images are frequently treated as de identified, but embedding inversion and membership inference attacks have shown that substantial protected information is recoverable. Hospitals nonetheless need similar patient retrieval for cohort discovery and case based reasoning. The open problem is a vector index that supports accurate approximate nearest neighbour search while providing a quantified bound on re identification risk under a defined attacker model.

**Where to start.** Explore noise calibrated embedding transformations, quantisation as a privacy mechanism, and secure index partitioning, with utility measured as retrieval recall at fixed privacy budget. Implement concrete inversion and membership inference attacks as the empirical validation. Characterise the privacy and recall frontier rather than reporting a single configuration.


### ARC-15: Real Time Streaming Data Engineering for Continuous Physiological Monitoring with Late and Out of Order Events

**Areas.** Data Engineering, Streaming Systems

**Problem.** Bedside monitoring produces high rate physiological streams that arrive late, out of order and with device specific clock drift, while alarm models require windowed features computed correctly. Current pipelines either wait for completeness, which delays alarms, or emit early results that later prove wrong, which produces alarm fatigue. The open problem is a stream processing design that emits early alarm estimates with a stated revision probability and provides bounded consistency guarantees under clock skew.

**Where to start.** Consider watermark based processing with speculative emission and formally characterised revision semantics, plus device clock reconciliation from signal content rather than timestamps alone. Evaluate on real intensive care waveform data. Measure alarm latency, false alarm rate and revision frequency jointly.


### ARC-16: Spatiotemporal Vector Indexing for Continental Scale Satellite Embedding Retrieval

**Areas.** Vector Databases, Remote Sensing

**Problem.** Continuous satellite observation produces embedding collections at a scale where every field on a continent is represented at weekly cadence, and analysts wish to query for fields resembling a known stress signature. Standard vector indexes ignore spatial and temporal structure, producing results dominated by geographic near duplicates and losing the temporal trajectory that carries the agronomic meaning. The open problem is an index and query semantics over embedding trajectories rather than points, with controlled spatial diversity in results.

**Where to start.** Investigate trajectory level representations with indexes that support similarity over sequences, plus diversity aware result selection so that returned fields are geographically dispersed. Analyse index build cost and update cost under continuous ingestion. Validate that retrieved fields share the ground truth agronomic condition.


### ARC-17: Data Engineering for Heterogeneous Agricultural Data Fusion with Provenance and Uncertainty Propagation

**Areas.** Data Engineering, Data Fusion

**Problem.** A working farm generates data from satellites, drones, ground sensors, machinery telemetry and manual records, each with different spatial resolution, temporal cadence, coordinate reference and reliability. Current pipelines resample everything to a common grid, which discards uncertainty and makes downstream errors untraceable. The open problem is a fusion architecture that carries provenance and uncertainty through every transformation so that a decision can be traced to its evidential support and its confidence.

**Where to start.** Consider a typed transformation framework where uncertainty propagation is a property of each operator, with lineage recorded at field granularity. Demonstrate that downstream decisions change materially when uncertainty is preserved rather than discarded. Evaluate the storage and computational overhead of provenance carrying pipelines.


### ARC-18: Cross Vendor Interoperability Reasoning through Retrieval over Device Capability Knowledge Graphs

**Areas.** Retrieval Augmented Generation, Knowledge Representation

**Problem.** A household accumulates devices from many vendors with inconsistent capability models, so an assistant asked to perform a composite action must reason about what the installed devices can actually do, which is not expressible in a fixed schema. Hard coded integrations do not scale and break with firmware updates. The open problem is a retrieval grounded reasoning system over a live device capability graph that plans composite actions and fails safely when a capability is absent or a firmware change has invalidated it.

**Where to start.** Investigate automatic construction of a capability graph from device advertisements and documentation, with retrieval over that graph constraining an executable plan, plus verification before actuation. Evaluate on a physically heterogeneous testbed including deliberately incompatible devices. Report unsafe actuation rate, which must be zero for the method to be deployable.


### ARC-19: Federated Data Engineering for Household Telemetry with Schema Evolution and Bounded Uplink

**Areas.** Data Engineering, Federated Systems

**Problem.** Vendors need aggregate telemetry to improve products, but uplink bandwidth is metered, device schemas evolve with firmware, and privacy regulation restricts what can be collected. Current designs either send too much or lose the ability to answer new analytical questions retroactively. The open problem is a federated telemetry architecture supporting schema evolution and retroactive query capability under a strict uplink budget and a formal privacy accounting.

**Where to start.** Explore on device sufficient statistic computation with query planning that pushes aggregation to the edge, plus versioned schema negotiation. Quantify how much analytical capability is lost relative to full collection. Report privacy budget consumption per analytical question answered.


### ARC-20: Secure and Efficient Vector Database Access Control for Multi Tenant Retrieval Systems

**Areas.** Vector Databases, Access Control

**Problem.** Enterprise retrieval systems serve many tenants and many permission levels from a shared vector index, and applying access control as a post filter over nearest neighbour results silently degrades recall for restricted users while leaking information about the existence of inaccessible documents. The open problem is an index design that enforces access control during search with bounded recall loss and no existence leakage across permission boundaries.

**Where to start.** Explore permission aware graph construction and partitioning strategies with formal analysis of information leakage through result set characteristics and query latency. Measure recall degradation as a function of permission selectivity. Include timing side channel analysis in the security evaluation.


### ARC-21: Data Engineering for Petabyte Scale Security Telemetry with Retroactive Threat Hunting Guarantees

**Areas.** Data Engineering, Large Scale Systems

**Problem.** When a new indicator of compromise is published, an organisation must determine whether it appeared in its environment during the preceding months, which requires querying historical telemetry that is too voluminous to retain in a queryable form and too expensive to rehydrate from archive. The open problem is a storage and indexing architecture that guarantees the ability to answer defined classes of retroactive questions within a bounded time and cost, at a retention cost that organisations can actually afford.

**Where to start.** Explore sketch based and probabilistic summaries with formal false negative guarantees for the supported query classes, combined with tiered storage and query planning across tiers. Characterise which classes of retroactive question can and cannot be answered from summaries. Report cost per terabyte per month against retroactive query coverage.


### ARC-22: Vector Retrieval over Trajectory Embeddings for Scenario Mining at Fleet Scale

**Areas.** Vector Databases, Spatiotemporal Data

**Problem.** Fleet operators record enormous volumes of driving data and need to retrieve all instances resembling a scenario of interest, such as a specific type of near miss, in order to validate a software change. Text queries are imprecise and manual tagging does not scale. The open problem is an index over scenario embeddings that supports similarity retrieval at fleet scale with semantics that align with engineering notions of scenario equivalence rather than raw geometric similarity.

**Where to start.** Investigate learned scenario representations supervised by engineer provided equivalence judgements, indexed for approximate retrieval with support for compositional constraints such as actor type and manoeuvre. Evaluate retrieval quality against engineer labelled scenario sets. Report query latency and index maintenance cost under continuous fleet ingestion.


### ARC-23: Data Engineering for Continuous Fleet Learning under Bandwidth, Cost and Regulatory Constraints

**Areas.** Data Engineering, Distributed Systems

**Problem.** A fleet generates far more data than can be uploaded, so the selection of what to retain determines what the system can learn, and this selection is currently governed by heuristics that systematically discard the rare events most valuable for improvement. The open problem is a principled on vehicle data selection policy that maximises expected model improvement per uploaded byte while satisfying jurisdictional data residency and privacy rules.

**Where to start.** Consider on vehicle estimation of sample informativeness through disagreement or uncertainty, coupled with budget allocation across the fleet to avoid redundant uploads of the same scenario. Evaluate downstream model improvement per byte against random and heuristic selection. Include the residency constraint as an explicit part of the optimisation.


### ARC-24: Streaming Data Engineering for Multi Plant Manufacturing with Semantic Interoperability across Vendors

**Areas.** Data Engineering, Semantic Systems

**Problem.** A manufacturer operating many plants with equipment from many vendors cannot compare performance across plants because the same physical quantity is named, scaled and sampled differently everywhere, and manual mapping does not survive equipment change. The open problem is largely automated semantic alignment of industrial signals across plants and vendors with a confidence measure on each mapping and detection of mappings that have silently become invalid.

**Where to start.** Explore signal behaviour based alignment supplemented by documentation and tag name evidence, with continuous validation that a mapping remains consistent. Evaluate on real multi plant data with a ground truth mapping established by engineers. Report mapping precision and the detection latency for invalidated mappings.


### ARC-25: Data Engineering for Synchrophasor Streams with Ordering, Loss and Time Synchronisation Faults

**Areas.** Data Engineering, Real Time Systems

**Problem.** Wide area monitoring depends on synchronised measurements arriving at high rates from geographically dispersed units, and in practice packets are lost, arrive out of order and carry timestamps corrupted by satellite timing faults or spoofing. Downstream algorithms silently produce wrong system states. The open problem is a stream processing architecture that detects timing faults, reconstructs a consistent system view under loss, and communicates the resulting uncertainty to downstream applications.

**Where to start.** Explore timing fault detection from measurement physics rather than from the timestamps themselves, combined with reconstruction that carries explicit uncertainty. Evaluate under injected loss, reordering and timing attack scenarios at realistic rates. Report the accuracy of downstream state estimation with and without the proposed handling.


### ARC-26: Energy and Token Aware Scheduling of Artificial Intelligence Workloads as Flexible Grid Demand

**Areas.** Token Optimisation, Sustainable Computing

**Problem.** Data centres running large model training and inference constitute a rapidly growing and unusually flexible electrical load, yet scheduling of these workloads is driven by cost and latency without reference to grid carbon intensity or congestion. The open problem is a joint scheduling formulation that treats token throughput, latency service levels, electricity price and marginal carbon intensity as a single optimisation, with guarantees on user visible service quality.

**Where to start.** Investigate workload shifting across time and geography with carbon intensity forecasts, combined with model selection and token budgeting as additional control variables. Evaluate with real grid carbon data and real workload traces. Report carbon reduction against service level attainment, and be explicit about marginal versus average emissions accounting.


### ARC-27: Vector Retrieval for Multimodal Product Search with Fairness across Sellers and Long Tail Coverage

**Areas.** Vector Databases, Information Retrieval

**Problem.** Embedding based product search concentrates traffic on a small set of items whose representations happen to sit centrally in the embedding space, which starves long tail sellers and reduces catalogue diversity over time as the ranking system trains on its own output. The open problem is a retrieval system that maintains relevance while providing measurable exposure guarantees to long tail inventory and resisting the self reinforcing concentration dynamic.

**Where to start.** Investigate exposure aware index construction and retrieval with amortised fairness constraints over sessions rather than per query, and simulate the multi period feedback dynamic. Evaluate relevance and exposure concentration jointly over a simulated horizon. Report the relevance cost of each level of exposure guarantee.


### ARC-28: Data Engineering for Real Time Inventory Truth across Fragmented Retail Systems

**Areas.** Data Engineering, Distributed Consistency

**Problem.** Available to promise inventory is computed from many systems with independent latencies and reconciliation cycles, so the number shown to a customer is frequently wrong, producing either lost sales or cancelled orders. Strong consistency across these systems is impractical. The open problem is a reconciliation architecture that produces a probabilistic inventory position with calibrated confidence, and an order acceptance policy that optimises against that distribution rather than a point estimate.

**Where to start.** Explore probabilistic state reconciliation with sources of differing latency and reliability, feeding an acceptance policy that trades lost sales against cancellations at explicit cost weights. Evaluate against realised cancellation and stockout rates. Report the improvement over point estimate acceptance under equal inventory.


### ARC-29: Privacy Preserving Analytics on Population Scale Administrative Data with Formal Utility Guarantees

**Areas.** Data Engineering, Privacy

**Problem.** Governments hold administrative records whose analysis would improve policy substantially, but releasing statistics from them risks re identification, and the privacy mechanisms currently applied destroy utility for the small subgroup analyses that equity focused policy requires. The open problem is a release mechanism providing formal privacy guarantees while preserving accuracy for defined small subgroup queries that policy makers actually need.

**Where to start.** Explore privacy budget allocation optimised against a declared query workload, with synthetic data generation evaluated on downstream policy conclusions rather than on distributional similarity. Demonstrate that policy conclusions drawn from the release match those from the protected data. Report the smallest subgroup size at which conclusions remain reliable.


### ARC-30: Vector Retrieval over Legislative and Regulatory Corpora with Temporal and Jurisdictional Correctness

**Areas.** Vector Databases, Legal Informatics

**Problem.** Legal and regulatory retrieval must return the provision that was in force at a specified date in a specified jurisdiction, and semantic similarity retrieval returns superseded or foreign provisions that read identically to the correct one. In compliance and legal aid settings this produces confidently wrong advice. The open problem is index and query semantics that enforce temporal and jurisdictional validity as hard constraints while preserving retrieval quality across the amendment history of a provision.

**Where to start.** Investigate representations that link amended versions of a provision into a temporal chain, with validity constraints enforced during traversal rather than by post filtering. Evaluate with queries whose correct answer differs by date and jurisdiction. Report the error rate of unconstrained retrieval as motivation.
