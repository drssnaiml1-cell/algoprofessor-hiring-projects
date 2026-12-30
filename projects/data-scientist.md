# Data Scientist

Forecasting, causality, risk and honest measurement.

[Back to all roles and how to apply](../README.md)

## Build projects

### DSC-01: Wearable Signal Screening with Calibrated Risk

**Areas.** DL, ML, Time Series, Trustworthy AI

**Problem.** Build a screening model over a physiological time series, such as single-lead ECG for arrhythmia or PPG for atrial fibrillation, that outputs a calibrated probability rather than a label. Evaluate with precision at clinically chosen recall, with calibration curves and with a cost analysis of false positives in a screening population where prevalence is low.

**Why it matters.** A billion phones and watches are already collecting the signal; the missing piece is a screening output a clinician trusts.

**Data.** PhysioNet/CinC 2017 single-lead ECG, PTB-XL 12-lead with rich labels, or MIT-BIH Arrhythmia. Reweight the test distribution to realistic screening prevalence, which changes every conclusion.

**Tools.** Python, PyTorch, 1D CNN and a small transformer, wfdb and neurokit2 for signal processing, scikit-learn calibration tools, imbalanced-learn.

**Where to start.** Prevalence is the trap: a model with 95 per cent sensitivity and 95 per cent specificity generates mostly false positives when the condition affects one person in two hundred, and showing that arithmetic honestly is more valuable than another percentage point of AUC. Calibrate with temperature scaling or isotonic regression on a held-out split and show the before-and-after reliability diagram. Signal quality rejection is a legitimate and necessary output class.


### DSC-02: Tokenizer Economics for Indian Languages

**Areas.** NLP, LLM Optimization, Data Science

**Problem.** Measure tokenizer fertility across 12 or more Indian languages for the major open and hosted tokenizers, convert it into cost and effective context length per language, then train your own SentencePiece tokenizer on Indic corpora and quantify the improvement. Show the downstream consequence: how much more content fits in a fixed context window, and how fertility correlates with task accuracy.

**Why it matters.** Indian users pay several times more per sentence than English users for identical service; the tokenizer is the tax.

**Data.** IndicCorp v2 for monolingual text across 22 languages, FLORES-200 for parallel sentences, which lets you compare fertility on identical meaning across languages.

**Tools.** Python, Hugging Face tokenizers, SentencePiece, tiktoken, IndicNLP library for script normalisation, pandas and seaborn.

**Where to start.** FLORES is the right instrument because the sentences are translations of each other, so differences in token count are differences in tokenizer treatment and not in content. Separate script effects from morphology: Hindi and Marathi share a script but differ in agglutination, and Malayalam will be the worst case. Convert everything into rupees per million characters, which turns a linguistics observation into an argument a product manager understands.


### DSC-03: Offline RL for Inventory Decisions from Historical Logs

**Areas.** RL, ML, Data Science, FDE

**Problem.** Learn an inventory or pricing policy purely from a fixed historical dataset without environment interaction, and address the core difficulty of offline RL, which is that the learned policy wants to take actions the data never contains. Compare behaviour cloning, conservative Q-learning and a simple optimisation baseline, and evaluate with off-policy estimators rather than a simulator you built to flatter your own policy.

**Why it matters.** Most businesses have years of decision logs and no simulator; offline RL is the only honest way to use them.

**Data.** M5 retail sales for demand and price history, Corporación Favorita for a second domain; construct the offline RL dataset by defining state, action and reward over the logs and publishing that construction.

**Tools.** Python, d3rlpy or CORL for offline algorithms, Gymnasium for a sanity-check simulator, pandas, scikit-learn for the behaviour policy estimate, matplotlib.

**Where to start.** Off-policy evaluation is the hard and honest part; use doubly robust and weighted importance sampling estimators and report their confidence intervals, which will be wide, because reporting a wide interval is correct and a point estimate is not. A newsvendor or base-stock optimisation baseline is strong and classical; if your RL policy does not beat it, that is a publishable finding and you should say so plainly. Dataset construction decisions determine the result, so document and ablate them.


### DSC-04: Bandits for Live Decisions Under Delayed Feedback

**Areas.** RL, ML, Data Science, FDE

**Problem.** Build a contextual bandit system for a live-style decision problem where the reward arrives after a delay, and compare epsilon-greedy, UCB, Thompson sampling and an offline-trained supervised policy. Study how performance degrades as delay increases and as the reward becomes sparser, and implement one practical mitigation such as delayed-reward imputation or batched updates.

**Why it matters.** Every recommendation, notification and pricing decision is a bandit problem, and feedback never arrives instantly.

**Data.** Criteo display advertising or the Criteo conversion logs which contain real attribution delays; MovieLens for a recommendation variant with a simulated delay process.

**Tools.** Python, Vowpal Wabbit or a hand-written bandit implementation, river for online learning, numpy, simulation harness with a configurable delay distribution, matplotlib.

**Where to start.** Replay evaluation on logged bandit data is subtle and must be done with a correct estimator; read the rejection-sampling replay method before writing code or your numbers will be optimistic and wrong. Delay changes the ranking of algorithms, and finding the delay at which Thompson sampling loses its advantage is a clean, quantitative result. Report cumulative regret with confidence bands over many simulation seeds, not a single run.


### DSC-05: Crop Stress Detection from Satellite Time Series

**Areas.** Data Science, CV, Time Series, DL

**Problem.** Detect crop stress at field level from multi-temporal satellite imagery before it is visible in yield, using spectral index time series rather than single-date imagery. Validate against an independent signal such as district yield statistics or reported drought, and quantify how many days earlier the model flags stress compared with a threshold on a single index.

**Why it matters.** Crop insurance, credit and procurement in India all rest on knowing field condition, and nobody has it at field scale.

**Data.** Sentinel-2 imagery via Google Earth Engine or the Microsoft Planetary Computer, district crop yield statistics from data.gov.in, BigEarthNet or EuroSAT for pretraining, and the India Meteorological Department rainfall series as a covariate.

**Tools.** Python, Google Earth Engine API or planetary-computer plus STAC, rasterio and xarray, scikit-learn and a 1D CNN or LSTM for the temporal model, geopandas, folium.

**Where to start.** Cloud masking and gap filling consume most of the project in practice, so budget for them early rather than discovering them late. Validation is the credibility problem: district yield is coarse and lagged, so state exactly what your label is and what it is not. The honest headline is the lead time in days, with uncertainty, and it is far more persuasive than a classification accuracy on a tidy tile dataset.


### DSC-06: Market Price Forecasting with Honest Uncertainty

**Areas.** Time Series, ML, Data Science, FDE

**Problem.** Forecast mandi commodity prices at a horizon useful for a selling decision, producing prediction intervals rather than point forecasts. Benchmark against seasonal naive and ARIMA baselines, evaluate with pinball loss and interval coverage, and analyse which markets and commodities are genuinely predictable and which are not.

**Why it matters.** A farmer’s decision of when and where to sell is worth more than any yield improvement available to them.

**Data.** Agmarknet daily mandi arrivals and prices across commodities and markets, available through data.gov.in APIs; IMD rainfall and the national commodity sowing data as covariates.

**Tools.** Python, statsmodels for ARIMA, Prophet, LightGBM with lag features, NeuralProphet or a small temporal model, conformal prediction via MAPIE, pandas.

**Where to start.** Seasonal naive is the baseline that humbles most forecasting projects, and a model that does not beat it has no result; establish it first. Agmarknet data is missing and irregular in ways that will shape your entire pipeline, so profile the gaps before modelling. Interval coverage is the deliverable: a 90 per cent interval that contains the truth 60 per cent of the time is worse than useless to someone deciding whether to hold their crop.


### DSC-07: Backtest Integrity: Quantifying How Projects Fool Themselves

**Areas.** Data Science, ML, Evaluation, FDE

**Problem.** Take a simple, defensible trading rule and quantify how much its apparent performance changes under each methodological flaw added one at a time: survivorship bias, look-ahead bias, zero transaction costs, no slippage, in-sample parameter selection, and multiple-testing of many rule variants. Produce a table showing the cumulative inflation of the Sharpe ratio from flaws alone.

**Why it matters.** Nearly every published retail trading strategy is an artefact of bad backtesting, and demonstrating that rigorously is more valuable than another strategy.

**Data.** NSE bhavcopy historical equity data including delisted securities, Yahoo Finance via yfinance for convenience, and a documented reconstruction of the index constituent history, which is what makes survivorship correction possible.

**Tools.** Python, pandas, vectorbt or backtrader, numpy, a deflated Sharpe ratio implementation, matplotlib.

**Where to start.** Build the flawed backtest first and the corrected one second, so you can measure each correction’s effect. Multiple testing is the largest and least appreciated effect: searching 500 parameter combinations guarantees an impressive best result from pure noise, and demonstrating this with random data is the most convincing experiment in the project. The deliverable is the inflation table and a reusable, honest backtest harness, not a profitable strategy.


### DSC-08: Volatility Forecasting Across Regimes

**Areas.** Time Series, ML, DL, Data Science

**Problem.** Forecast realised volatility for an Indian index or liquid stock and test whether machine learning beats the classical GARCH family out of sample, with separate evaluation in calm and turbulent regimes. Include an implied-volatility signal where available and measure whether it subsumes the historical models.

**Why it matters.** Volatility is the one financial quantity that is genuinely forecastable, which is why it is the foundation of risk and options pricing.

**Data.** NSE index and stock history for NIFTY and BANKNIFTY, India VIX series, and intraday data where obtainable for realised volatility estimation; Oxford-Man realised library for a cross-market comparison.

**Tools.** Python, arch for GARCH and HAR models, LightGBM, PyTorch for an LSTM, statsmodels, scipy for Diebold-Mariano tests.

**Where to start.** HAR-RV is the baseline to beat and it is deceptively strong; in most honest studies it is not beaten by much, and reporting a small or absent gain is the correct scientific outcome. Split evaluation by regime, since an aggregate error rate conceals that every model fails in exactly the week when forecasting matters. Use a Diebold-Mariano test rather than eyeballing error differences, so your conclusion about significance is defensible.


### DSC-09: Explainable Credit Scoring with Fairness Constraints

**Areas.** ML, Trustworthy AI, Data Science, FDE

**Problem.** Build a credit default model that is both accurate and explainable at the individual decision level, then measure fairness across available protected or proxy attributes and implement one mitigation. Report the accuracy cost of each fairness constraint and produce reason codes for individual decisions that a loan officer could actually act on.

**Why it matters.** Credit access for thin-file borrowers is India’s largest financial inclusion problem, and the model is also a regulated artefact.

**Data.** UCI default of credit card clients, Home Credit Default Risk which includes thin-file alternative data, and the Give Me Some Credit set.

**Tools.** Python, LightGBM and XGBoost, scikit-learn, SHAP, fairlearn or AIF360, optbinning for interpretable scorecards, statsmodels for the logistic regression benchmark.

**Where to start.** A well-constructed logistic scorecard with binned features remains competitive with gradient boosting on tabular credit data and is natively explainable, so include it and be ready for it to win on the explainability-adjusted comparison. Fairness definitions conflict mathematically, so pick two, show that satisfying one violates the other, and explain the choice rather than claiming the model is fair. SHAP values are not reason codes; converting them into language a borrower can act on is real work and part of the deliverable.


### DSC-10: Fraud Detection Under Extreme Imbalance and Drift

**Areas.** ML, Data Science, MLOps, FDE

**Problem.** Build a fraud detection model for a highly imbalanced transaction stream and evaluate it as a production system would be evaluated: with a temporal split rather than a random one, at a fixed alert budget that reflects the capacity of a review team, and over time as the fraud distribution drifts. Implement and measure one drift detection and retraining policy.

**Why it matters.** Fraud is adversarial, rare and non-stationary, which breaks every assumption behind standard classification.

**Data.** Credit card fraud detection with its natural time ordering, PaySim synthetic mobile money transactions, or the IEEE-CIS fraud dataset which has richer features and genuine drift.

**Tools.** Python, LightGBM, scikit-learn, imbalanced-learn, river for online learning and drift detection (ADWIN, DDM), PyOD for unsupervised baselines, matplotlib.

**Where to start.** Random splits leak the future into the past and make fraud detection look solved; use a temporal split and expect your metrics to fall sharply, which is the true picture. Evaluate at a fixed alert budget, precision in the top N alerts per day, because an analyst team can only review so many cases and AUC does not express that. Resampling techniques often help on a random split and fail on a temporal one, which is a clean experiment worth running and reporting.


### DSC-11: Drift Detection That Alerts Only When It Matters

**Areas.** MLOps, ML, Data Science, FDE

**Problem.** Build a monitoring system that detects data and concept drift in a deployed model and distinguishes harmless input shift from shift that actually degrades performance. Compare statistical detectors (KS, PSI, MMD) against a performance-estimation approach that predicts accuracy without labels, and evaluate both on precision of alerts and on lead time before measurable degradation.

**Why it matters.** Models decay silently, and most drift monitors are switched off because they cry wolf.

**Data.** A dataset with real temporal shift: WILDS distribution-shift benchmarks, IEEE-CIS fraud over time, or air quality and demand data spanning a disruption such as a seasonal or policy change.

**Tools.** Python, Evidently or NannyML, river for streaming detectors, scikit-learn, MLflow for model registry, Grafana for the dashboard, Docker.

**Where to start.** Input drift and performance drift are different things, and conflating them is why monitors get muted; measure the correlation between your detector firing and actual accuracy falling, and report it. Confidence-based performance estimation without labels is the genuinely useful capability here, because labels arrive late or never. Report alert precision and the false alarm rate per month, which is the number that decides whether an operations team keeps the monitor on.


### DSC-12: Do Explanations Agree With Each Other?

**Areas.** Trustworthy AI, ML, Evaluation, Data Science

**Problem.** Apply several explanation methods (SHAP, LIME, integrated gradients, permutation importance, attention and counterfactuals where applicable) to the same model and inputs, and measure their agreement systematically. Then test faithfulness with deletion and insertion curves, so you can say which explanations actually track the model’s behaviour rather than merely looking plausible.

**Why it matters.** Explanations are being written into regulation; if two methods disagree on the same model, at most one of them is informative.

**Data.** A tabular dataset with a known or constructible ground-truth relationship, such as a synthetic set where you control the generating function, paired with a real dataset such as Adult or Home Credit to show the same analysis where truth is unknown.

**Tools.** Python, SHAP, LIME, Captum, scikit-learn, DiCE for counterfactuals, scipy for rank correlation, seaborn.

**Where to start.** Synthetic data with a known generating function is the only setting where you can grade explanations against truth, so build that first and use the real dataset to show how the methods behave when truth is unavailable. Deletion and insertion curves are the standard faithfulness instruments and they frequently rank methods differently from how practitioners rank them. Correlated features break most attribution methods in a specific and demonstrable way, and demonstrating it is the heart of the project.


### DSC-13: Fairness Across Conflicting Definitions

**Areas.** Trustworthy AI, ML, Data Science

**Problem.** Take one consequential decision task and measure it against several formal fairness criteria: demographic parity, equalised odds, predictive parity and calibration within groups. Demonstrate empirically that satisfying some of them simultaneously is impossible when base rates differ, implement two mitigations at different pipeline stages, and report the accuracy and fairness trade-off of each.

**Why it matters.** There is no single definition of fairness, and pretending otherwise is how teams ship unfair systems with a clean conscience.

**Data.** COMPAS recidivism as the canonical conflicting-criteria case, Adult income, and a hiring or lending dataset for a second domain.

**Tools.** Python, fairlearn, AIF360, scikit-learn, matplotlib for the trade-off frontiers, statsmodels.

**Where to start.** The impossibility result is not a theoretical aside, it is the project’s spine: show it numerically on your own data so that the trade-off becomes concrete rather than quoted. Preprocessing, in-processing and post-processing mitigations behave very differently and the post-processing approach often wins on the metric while being hardest to defend ethically, which is worth discussing. State who is harmed by each choice; a fairness report without a named stakeholder is an arithmetic exercise.


### DSC-14: Fraud Rings: Detection on Transaction Graphs

**Areas.** Graph ML, ML, DL, Data Science

**Problem.** Build a fraud detection system over a transaction or account graph that finds coordinated rings rather than isolated anomalous transactions. Compare graph neural networks against feature-engineered tabular models that encode graph statistics, and against classical community detection, measuring precision at a fixed investigation budget and the detection of entire rings rather than single accounts.

**Why it matters.** Organised fraud is invisible per transaction and obvious in the graph, which is why graph methods earn their cost here.

**Data.** AMLSim or the PaySim money-laundering simulators which generate labelled rings, Elliptic bitcoin transaction graph, and DGFraud benchmark graphs.

**Tools.** Python, PyTorch Geometric or DGL, NetworkX for classical community detection, LightGBM with graph-derived features as the baseline, Neo4j for exploration, matplotlib.

**Where to start.** Hand-crafted graph features in a gradient boosting model are a formidable baseline and frequently match graph neural networks on these datasets, so include them or your comparison is unconvincing. Evaluate at ring level: finding one member of a ring and missing eight is not a detection. Temporal leakage is severe in transaction graphs, so split by time and build the graph only from edges existing before the prediction point.


### DSC-15: Knowledge Graph Completion for a Domain Corpus

**Areas.** Graph ML, NLP, LLM, Data Engineering

**Problem.** Build a domain knowledge graph by extracting entities and relations from text, then train link prediction models to infer missing relations. Evaluate with proper filtered ranking metrics, and critically, validate a sample of the top predicted new links by hand to find out how many are genuinely correct rather than merely plausible to the model.

**Why it matters.** Structured knowledge is the asset that outlives any particular model.

**Data.** FB15k-237 and WN18RR as standard benchmarks; then construct your own graph over a domain corpus, such as Indian agricultural practices, academic citations, or company-supplier relations extracted from filings.

**Tools.** Python, PyKEEN or DGL-KE for embedding models (TransE, RotatE, ComplEx), spaCy plus an LLM for extraction, Neo4j, pandas.

**Where to start.** Standard benchmarks have known test leakage issues, which is exactly why RotatE and ComplEx look so strong; use the filtered setting and understand what it corrects for. The manual validation of predicted links is the honest part of this project and almost nobody does it, which is why it is worth doing: hit rate at 10 on a benchmark tells you much less than 50 hand-checked predictions. Extraction errors propagate into the graph and then into the predictions, so audit extraction quality separately.


### DSC-16: Recommendation Beyond Accuracy: Diversity, Novelty and Feedback Loops

**Areas.** Graph ML, ML, Trustworthy AI, Data Science

**Problem.** Build a recommender over an interaction graph and evaluate it on accuracy together with diversity, novelty, catalogue coverage and popularity bias. Then simulate the feedback loop over several retraining rounds, where the model’s own recommendations generate the next round’s training data, and measure how quickly the catalogue collapses toward popular items.

**Why it matters.** Recommenders shape what people see, and optimising only for clicks produces a system that eats its own tail.

**Data.** MovieLens 1M or 25M, Amazon Reviews categories, or H&M transactions which include a genuine temporal dimension.

**Tools.** Python, RecBole or LightFM, PyTorch Geometric for the graph variant, implicit for matrix factorisation baselines, pandas, matplotlib.

**Where to start.** The feedback-loop simulation is the contribution and it is straightforward to build: recommend, sample simulated user responses biased toward what was shown, retrain, repeat, and plot catalogue coverage falling round by round. Popularity-biased baselines score deceptively well on offline accuracy metrics, which is itself the point. Report the Gini coefficient of exposure across items, since it makes the concentration effect legible at a glance.


### DSC-17: Do Foundation Models Beat Classical Forecasting?

**Areas.** Time Series, ML, Generative AI, Evaluation

**Problem.** Evaluate time-series foundation models in zero-shot mode against classical statistical methods and against task-specific trained models, across many series with differing length, seasonality and noise. Determine where the pretrained models win, where they lose, and what their inference cost is relative to a statistical model that takes milliseconds.

**Why it matters.** Pretrained time-series models are being sold as a replacement for statistical forecasting, and the claim deserves an independent test.

**Data.** Monash Time Series Repository for breadth, M4 and M5 competition data for a calibrated difficulty reference, plus an Indian series such as mandi prices or electricity demand for a domain check.

**Tools.** Python, Chronos or TimesFM or Moirai for foundation models, statsforecast for ETS and ARIMA, LightGBM with lag features, Nixtla’s evaluation utilities, pandas.

**Where to start.** Seasonal naive and auto-ETS are the honest floor, and a surprising share of published comparisons omit them; your result is only credible with them present. Report by series characteristic, since the aggregate masks that foundation models help on short series with little history and lose on long, clean, strongly seasonal ones. Inference cost per series matters when forecasting a hundred thousand products nightly, so measure it.


### DSC-18: Anomaly Detection on Multivariate Telemetry

**Areas.** Time Series, ML, MLOps, Evaluation

**Problem.** Build anomaly detection over multivariate system or industrial telemetry and evaluate it with metrics appropriate to time series, not point classification. Address the standard methodological flaw in this literature, point-adjusted evaluation, which makes trivial detectors look excellent, and report both adjusted and unadjusted scores so the difference is visible.

**Why it matters.** Everything that runs emits telemetry, and almost nobody can tell a real incident from noise automatically.

**Data.** AIOps KPI datasets, SWaT and WADI industrial control datasets (on request), NAB, or server metrics you generate with injected incidents.

**Tools.** Python, PyOD, Merlion or TODS, an LSTM autoencoder and a transformer detector in PyTorch, river for streaming, matplotlib.

**Where to start.** Point-adjusted F1 is the scandal of this subfield: a detector that fires randomly once inside each anomaly window scores near-perfectly under it. Demonstrate that with a random baseline, then report unadjusted range-based metrics as your real results. Alert fatigue is the operational failure mode, so report alerts per day at your chosen threshold and ask whether a human could plausibly triage them.


### DSC-19: Causal Inference from Observational Time Series

**Areas.** Data Science, Time Series, ML, Trustworthy AI

**Problem.** Estimate the causal effect of an intervention using observational time-series data, with methods such as difference-in-differences, synthetic control, interrupted time series or causal impact. Validate on a case where the answer is approximately known, then apply to an open question, and be explicit about the assumptions each method requires and which of them are plausible in your setting.

**Why it matters.** Correlation-based forecasting cannot answer the question every decision-maker actually asks, which is what happens if we change something.

**Data.** A policy intervention with a clear date and comparable control units: air quality around a traffic or fuel policy change using OpenAQ or CPCB data, electricity demand around a tariff change, or mobility and economic indicators around a documented policy event.

**Tools.** Python, CausalImpact or tfcausalimpact, DoWhy, EconML, statsmodels, pandas, matplotlib.

**Where to start.** Parallel trends is the assumption that carries difference-in-differences and it must be checked visually and statistically in the pre-period, not asserted. Run placebo tests, applying the method to a date when nothing happened and to control units that were untreated, because a method that finds effects everywhere has found nothing. State the counterfactual in words before you compute anything; if you cannot state it clearly, the design is not ready.


### DSC-20: Hierarchical Forecasting That Reconciles

**Areas.** Time Series, ML, Data Science, FDE

**Problem.** Forecast a hierarchical series, such as sales by product within store within region, and apply reconciliation methods so that forecasts are coherent across the hierarchy. Compare bottom-up, top-down, middle-out and optimal reconciliation (MinT), and measure accuracy at every level, since methods differ in where they help and where they hurt.

**Why it matters.** Forecasts at every level of a business must add up, and naive bottom-up forecasting produces an incoherent plan.

**Data.** M5 which is natively hierarchical across 12 aggregation levels, Favorita, or an electricity demand hierarchy by state and region from Indian grid data.

**Tools.** Python, hierarchicalforecast and statsforecast from Nixtla, LightGBM for base forecasts, numpy for the reconciliation algebra, pandas.

**Where to start.** Implement the reconciliation projection yourself once in numpy, because the matrix algebra is where the understanding lives and the library hides it. Report accuracy at every level; top-down helps aggregates and destroys bottom-level accuracy, and the aggregate-only report conceals that. Intermittent demand at the lowest level requires appropriate methods and appropriate metrics, since mean absolute percentage error is undefined when sales are zero.


### DSC-21: Short-Term Electricity Load Forecasting for a Campus

**Areas.** Time Series, ML, Sustainability, Data Science

**Problem.** Forecast electricity demand for a campus or feeder at a horizon of 15 minutes to 24 hours, incorporating weather, calendar, holiday and occupancy effects. Quantify how much each exogenous input is actually worth, evaluate separately on anomalous days such as holidays and exam weeks, and produce probabilistic forecasts suitable for a scheduling decision.

**Why it matters.** Grid balancing and demand-side management both start from an accurate short-horizon load forecast.

**Data.** POSOCO and state load dispatch centre demand data, campus or building meter data if a site provides it, ASHRAE Great Energy Predictor for building-level modelling, and IMD or open weather data as covariates.

**Tools.** Python, LightGBM, statsforecast, a temporal convolutional network or N-BEATS in PyTorch, MAPIE or quantile regression for intervals, pandas, matplotlib.

**Where to start.** Weather is less useful than people assume at short horizons and more useful at 24 hours, so measure its contribution by horizon with an ablation. Holidays and the academic calendar dominate campus load, and a model that misses them will be accurate on average and badly wrong exactly when it matters. Probabilistic forecasts should be evaluated with pinball loss and coverage, because a scheduling decision needs the interval, not the mean.


### DSC-22: Water Resource Intelligence from Satellite and Ground Data

**Areas.** Data Science, Time Series, CV, Sustainability

**Problem.** Build a monitoring and forecasting system for a water resource: surface water extent for reservoirs and tanks from satellite imagery, or groundwater level from well observations combined with rainfall and extraction proxies. Produce a forecast with uncertainty at a horizon useful for allocation decisions, and validate against withheld observations.

**Why it matters.** Groundwater depletion is India’s slowest-moving and most serious resource crisis, and the measurement is sparse.

**Data.** India-WRIS reservoir and groundwater data, Central Ground Water Board well level observations, JRC Global Surface Water and Sentinel-2 for surface extent, IMD rainfall as the driving covariate.

**Tools.** Python, Google Earth Engine for water indices (NDWI, MNDWI), xarray, LightGBM and a temporal model in PyTorch, geopandas, statsmodels, folium.

**Where to start.** Well observation records are irregular, sparse and contain transcription errors, so a careful data-cleaning and gap-handling protocol is a real part of the contribution and should be documented, not hidden. Rainfall-to-groundwater response has a lag that varies by aquifer, and estimating that lag per location is more informative than a single national model. Report uncertainty, because an allocation decision made on a confident wrong forecast causes real harm.


## Research projects

### DSC-23: Causal Graph Discovery for Cross Market Contagion under Latent Confounding

**Areas.** Data Science, Causal Inference, Graph Learning

**Problem.** Correlation based contagion measures cannot distinguish a genuine transmission channel between markets from a common exogenous driver, which leads risk systems to hedge the wrong exposures during stress episodes. Causal discovery methods that assume no latent confounders are inapplicable because macroeconomic drivers are systematically unobserved. The open problem is the recovery of a time varying causal graph over asset classes and geographies that remains identifiable in the presence of latent common causes and that updates fast enough to be operationally useful during a crisis.

**Where to start.** Investigate constraint based discovery admitting latent variables, extended to a regime switching temporal setting, with stability selection to control false discoveries. Validate against known historical transmission episodes and against synthetic data with a planted ground truth graph. Quantify the hedging benefit of the recovered graph relative to a correlation baseline.


### DSC-24: Adversarially Robust Fraud Detection for High Frequency Payment Streams with Concept Drift

**Areas.** Cyber Security, Streaming Machine Learning

**Problem.** Payment fraud detectors face an adversary that observes rejection decisions and adapts, producing a drift that is strategic rather than natural. Detectors that adapt to drift can be deliberately poisoned by an adversary who feeds benign patterns to shift the decision boundary before attacking. The open problem is a streaming detector that distinguishes strategic drift from natural drift and that bounds the damage an adaptive adversary can inflict on the model through its own feedback loop.

**Where to start.** Consider a game theoretic formulation in which the update rule is itself the strategy, with robust aggregation of feedback and delayed label handling since fraud labels arrive weeks late. Evaluate against a simulated adaptive adversary rather than only against replayed historical fraud. Report cost weighted metrics reflecting the asymmetry between false positives and missed fraud.


### DSC-25: Explainable Portfolio Construction with Counterfactual Guarantees for Regulatory Audit

**Areas.** Explainable AI, Optimisation

**Problem.** Regulators increasingly require that an automated investment decision be explainable to a client and defensible in an audit. Post hoc attribution methods applied to portfolio optimisers produce explanations that are unstable, meaning small input perturbations change the explanation while leaving the decision unchanged, which is fatal in a legal setting. The open problem is a portfolio construction method whose explanations are provably stable and counterfactually valid, in the sense that the stated reason, if reversed, would actually change the decision.

**Where to start.** Investigate optimisation formulations with built in sparsity and monotonicity structure so that explanation is intrinsic rather than post hoc. Define and measure explanation stability under bounded input perturbation. Test whether intrinsic explainability costs measurable risk adjusted return, and quantify that cost honestly.


### DSC-26: Counterfactual Fair Risk Prediction under Differential Measurement Error across Demographic Groups

**Areas.** Data Science, Fairness, Causal Inference

**Problem.** Clinical risk models exhibit disparities that are frequently attributed to biased data, but a major and under modelled cause is differential measurement error, where a variable such as a diagnostic label or a physiological measurement is recorded with different reliability across demographic groups. Standard fairness constraints applied to such data can worsen real world outcomes because they equalise a mismeasured quantity. The open problem is a risk model that corrects for group dependent measurement error and defines fairness on the corrected latent quantity.

**Where to start.** Consider latent variable models with group specific measurement models identified through validation subsamples or instrumental structure, with sensitivity analysis over unidentified parameters. Demonstrate on a condition with documented diagnostic disparity. Report how conclusions about fairness change once measurement error is modelled explicitly.


### DSC-27: Causal Discovery of Occupant Behaviour and Building Response for Actionable Energy Recommendation

**Areas.** Data Science, Causal Inference

**Problem.** Energy recommendation systems tell occupants what is correlated with high consumption, but occupants act on recommendations, so a correlational recommendation frequently produces no saving and destroys trust. Identifying the causal effect of a behavioural change from observational home data is confounded by weather, occupancy and season. The open problem is estimating individualised causal effects of specific behavioural interventions in a single household with limited data and strong temporal confounding.

**Where to start.** Investigate single subject causal designs with time series confounding adjustment, augmented by opportunistic randomisation embedded in the recommendation delivery itself. Validate against deliberately randomised interventions in a subset of homes. Report the gap between correlational and causal recommendation effectiveness.


### DSC-28: Low Signal Lateral Movement Detection in Enterprise Graphs under Extreme Base Rate Imbalance

**Areas.** Graph Learning, Anomaly Detection

**Problem.** An advanced intruder moves slowly through an enterprise network using credentials and protocols that are individually legitimate. Detection therefore depends on the structure of the sequence of accesses rather than any single event, and the base rate is such that a detector with excellent laboratory precision produces thousands of daily false alerts at enterprise scale. The open problem is a graph based detector whose alert volume is operationally sustainable at realistic base rates while detecting campaigns that unfold over weeks.

**Where to start.** Explore temporal graph representation learning over authentication and process lineage, with detection framed as identifying anomalous subgraph evolution rather than anomalous nodes. Evaluate with realistic red team campaigns embedded in genuine enterprise telemetry. Report detection rate at a fixed analyst budget of alerts per day.


### DSC-29: Statistical Validation of Autonomous Driving Safety with Feasible Sample Size Requirements

**Areas.** Data Science, Statistical Inference

**Problem.** Demonstrating that an automated driving system is safer than a human driver by naive road testing requires billions of kilometres, which is economically impossible for every software release. Existing accelerated evaluation methods rely on assumptions about scenario distributions that are difficult to justify to a regulator. The open problem is a validation framework producing a defensible safety claim with feasible sample sizes and explicitly stated, testable assumptions.

**Where to start.** Explore importance sampling over a calibrated scenario distribution combined with simulation and real world evidence in a formal evidence combination framework, with sensitivity analysis over the distributional assumptions. Quantify how much the claim weakens as assumptions are relaxed. Engage with regulatory frameworks in the discussion.


### DSC-30: Transferable Remaining Useful Life Prediction across Machines with Few Observed Failures

**Areas.** Machine Learning, Prognostics

**Problem.** Predictive maintenance models require examples of failure, but a well maintained plant produces few, and each machine differs in configuration, duty cycle and environment so that pooling data across machines injects bias. The open problem is remaining useful life estimation for a machine with almost no failure history, transferring degradation knowledge from related machines while quantifying how much of the prediction is transferred rather than observed.

**Where to start.** Explore physics guided degradation representations that are more transferable than raw signal features, with hierarchical models sharing structure across machines while permitting machine specific deviation. Evaluate with strict machine wise holdout, never random splits over sensor windows. Report prediction intervals and their empirical coverage on unseen machines.


### DSC-31: Digital Twin Synchronisation under Model Drift with Quantified Fidelity Guarantees

**Areas.** Data Science, Simulation

**Problem.** Digital twins diverge from the physical asset as equipment wears, is repaired and is reconfigured, and there is no accepted method for stating how much a twin can currently be trusted for a given decision. Decisions continue to be made on stale twins because the divergence is invisible. The open problem is continuous estimation of twin fidelity with a decision specific validity statement, such that a twin can declare itself unfit for a particular class of question.

**Where to start.** Explore residual analysis between twin predictions and observed behaviour, mapped to a decision specific fidelity metric, with automated recalibration triggering. Evaluate on an asset undergoing genuine wear and maintenance over an extended period. Demonstrate that decisions gated on fidelity outperform decisions made regardless of it.


### DSC-32: Human Centric Scheduling with Learned Operator Capability and Fatigue Models

**Areas.** Machine Learning, Operations Research

**Problem.** Industry 5.0 places the human at the centre of the production system, but scheduling algorithms still treat operators as interchangeable resources with fixed processing rates. Real operators differ in skill by task, learn over time and fatigue within a shift, and ignoring this produces schedules that are optimal on paper and infeasible on the floor. The open problem is joint learning of operator capability and fatigue from production records, integrated into a scheduler, without creating a surveillance instrument that harms workers.

**Where to start.** Explore learned individual capability models integrated into a scheduling formulation with fairness and workload equity constraints, and explicit governance on how individual level inferences may be used. Evaluate against realised throughput and against operator acceptance. Treat the ethical analysis as a substantive section, not a disclaimer.


### DSC-33: Probabilistic Renewable Generation Forecasting with Calibrated Extreme Ramp Events

**Areas.** Machine Learning, Probabilistic Forecasting

**Problem.** Grid operators reserve capacity based on forecast uncertainty, and the reserves that matter are sized by extreme ramp events in which generation changes sharply over a short interval. Forecasting models are trained and evaluated on average error, so their tails are poorly calibrated exactly where the operational cost lies. The open problem is a forecasting method whose predictive distribution is calibrated in the extreme quantiles for ramp magnitude, validated on the rare events themselves.

**Where to start.** Explore extreme value informed distributional forecasting with spatial correlation across sites, since simultaneous ramps across a region drive system risk. Evaluate with tail specific proper scoring rules and event based verification. Quantify the reserve capacity reduction achievable at unchanged reliability.


### DSC-34: Causal Evaluation of Demand Response Programmes with Endogenous Participation

**Areas.** Data Science, Causal Inference

**Problem.** Reported savings from demand response programmes are systematically overstated because participants self select and because baseline consumption is estimated from the participants’ own history, which is affected by the same factors that prompted participation. The open problem is unbiased estimation of programme effect under endogenous participation and endogenous baseline, using the observational data that utilities actually hold.

**Where to start.** Explore instrumental variable and regression discontinuity designs arising from programme eligibility rules, with sensitivity analysis over unmeasured confounding. Compare estimates against any randomised subset available. Quantify how much reported savings change when selection is properly handled.


### DSC-35: Demand Forecasting under Censored Observation and Endogenous Pricing Decisions

**Areas.** Machine Learning, Econometrics

**Problem.** Sales data censors demand whenever an item is out of stock, and the prices at which sales were observed were themselves set by an algorithm responding to forecast demand, creating a feedback loop that biases every subsequent forecast. Models trained naively on sales therefore learn the behaviour of the pricing system rather than of customers. The open problem is demand estimation that corrects for both censoring and endogenous pricing using only the historical operational record.

**Where to start.** Explore joint modelling of the demand process and the historical decision policy, with identification supported by exploration naturally present in the record such as pricing errors and stockout timing. Validate on a period containing deliberate randomised pricing. Quantify the profit consequence of ignoring the feedback loop.


### DSC-36: Detection of Coordinated Fraudulent Sellers and Synthetic Reviews in Evolving Marketplace Graphs

**Areas.** Cyber Security, Graph Analytics

**Problem.** Marketplace fraud is committed by coordinated groups that create accounts, generate synthetic reviews and rotate identities faster than the detection model can be retrained, and language model generated reviews have removed the textual signals earlier detectors relied upon. The open problem is detection based on coordination structure and behavioural timing that remains effective when the content itself is indistinguishable from genuine reviews.

**Where to start.** Explore temporal graph analysis of co occurrence and timing patterns across accounts, with detection of coordination rather than of individual fraudulence, evaluated against adaptive adversaries that randomise timing. Use confirmed enforcement outcomes as ground truth. Report detection latency from campaign initiation, which determines the harm prevented.


### DSC-37: Causal Estimation of Assortment and Placement Effects under Interference between Products

**Areas.** Data Science, Causal Inference

**Problem.** Changing the assortment or the placement of one product affects the sales of others through substitution and complementarity, which violates the non interference assumption underlying standard experimental analysis and causes retailers to attribute cannibalised sales as incremental gains. The open problem is estimating assortment effects under product level interference with a manageable number of experiments across a large catalogue.

**Where to start.** Explore experimental designs with cluster randomisation over substitution communities inferred from purchase data, with estimators that model interference explicitly. Validate against holdout store experiments. Quantify the extent to which naive analyses overstate incrementality.


### DSC-38: Learner Knowledge Tracing with Causal Validity for Intervention Rather than Prediction

**Areas.** Machine Learning, Educational Data Mining

**Problem.** Knowledge tracing models predict whether a learner will answer the next item correctly, and are then used to select the next item, which is a causal decision made with a predictive model. Predictive accuracy does not imply that the recommended item causes learning, and improvements in prediction have not translated into learning gains in controlled trials. The open problem is a knowledge model whose parameters support valid intervention decisions, validated by learning outcomes rather than next item accuracy.

**Where to start.** Explore models with an explicit causal structure over practice and mastery, identified through the randomisation naturally present in item scheduling or through embedded experimentation. Validate with a randomised trial measuring learning gain, not held out prediction. Report the divergence between predictive ranking and intervention value.


### DSC-39: Fair and Auditable Algorithmic Allocation of Public Resources with Contestability by Affected Individuals

**Areas.** Data Science, Algorithmic Governance

**Problem.** Algorithms increasingly allocate scarce public goods such as school places, housing and benefit eligibility, and affected individuals have a legal and moral right to understand and contest the decision. Current systems provide neither an explanation an ordinary citizen can act upon nor a mechanism to challenge an input. The open problem is an allocation mechanism that is simultaneously efficient, demonstrably fair under a stated fairness criterion, explainable to a non specialist and contestable through a defined procedure.

**Where to start.** Explore mechanism designs where the fairness criterion is a public and debated input rather than a technical choice, with explanations expressed as actionable recourse and a formal contestation pathway. Evaluate with affected community participation, not only simulation. Report the efficiency cost of contestability honestly.
