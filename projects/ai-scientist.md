# AI Scientist

New deep learning models and careful evaluation.

[Back to all roles and how to apply](../README.md)

## Build projects

### AIS-01: Synthetic Data That Actually Transfers

**Areas.** Generative AI, CV, DL, Data Science

**Problem.** Generate synthetic training images for a narrow classification or detection task with a diffusion model, then measure whether a model trained on synthetic data transfers to real test data. Sweep the real-to-synthetic mixing ratio and find the point where synthetic data starts to hurt. Diagnose the failure mode: is it distribution shift, label noise, or collapse of diversity?

**Why it matters.** Synthetic data is sold as the answer to data scarcity and usually fails to transfer; proving when it does is worth a company.

**Data.** A small real dataset to be augmented: PlantVillage crop disease classes, or an industrial defect set such as MVTec AD. Generate with Stable Diffusion plus LoRA or ControlNet conditioning on real samples.

**Tools.** Python, Diffusers, PEFT for LoRA, ControlNet, timm for the classifier, CLIP and FID or KID for distribution metrics, Colab or Kaggle GPU.

**Where to start.** Measure diversity, not just fidelity. The usual failure is that a LoRA fine-tuned on 50 real images generates 5,000 near-duplicates, so FID looks acceptable while transfer fails; report a nearest-neighbour duplication rate against the real set. The mixing-ratio curve is your headline result, and the interesting part is the downturn, not the peak.


### AIS-02: Controllable Generation for Indian Design Contexts

**Areas.** Generative AI, CV, DL

**Problem.** Fine-tune a diffusion model with LoRA for a specific Indian visual domain, such as regional textile patterns, Devanagari or Modi-script signage, or traditional architectural elements, and build structural control with ControlNet so the output respects layout. Evaluate against the base model with a human preference study and an automated faithfulness metric, and document where the base model fails.

**Why it matters.** Global image models render Indian clothing, scripts, signage and faces badly, and that gap is a product.

**Data.** Curate your own LoRA training set of 200–800 images with documented provenance and licence, drawing from open museum collections, Openverse or Wikimedia Commons. Dataset curation and its licence audit are part of what we review.

**Tools.** Python, Diffusers, Kohya\_ss or PEFT for LoRA training, ControlNet (canny, depth, scribble), CLIP score, a small preference study with at least 20 raters and inter-rater agreement, Gradio.

**Where to start.** Script rendering is the hardest case and the most valuable: diffusion models cannot spell Devanagari, so if you choose signage, evaluate with character-level accuracy by OCR rather than by eye. Keep the licence audit honest, because a model trained on scraped copyrighted art cannot be released, and we will ask to see the audit. Run the preference study blind and report agreement, or it carries no weight.


### AIS-03: Detecting and Attributing AI-Generated Media

**Areas.** Generative AI, CV, AI Security, DL

**Problem.** Build a detector that distinguishes AI-generated from camera-captured images and, where possible, attributes the generator family. Test it honestly: on in-distribution generators, on a generator held out from training, and after realistic post-processing such as JPEG recompression, resizing, screenshotting and social-media re-encoding. Separately, implement an invisible watermark and measure its survival under the same transformations.

**Why it matters.** Provenance is becoming regulation, not a nicety; detection and watermarking are both live markets.

**Data.** CNNDetection data, the FakeImageDataset, or GenImage; add your own generations from two or three model families; hold one family out entirely as the generalisation test.

**Tools.** Python, PyTorch, timm backbones, frequency-domain features (FFT, DCT) as a second view, Invisible-Watermark or a DWT-DCT implementation, Albumentations for the post-processing pipeline, scikit-learn.

**Where to start.** Report held-out-generator performance as the headline and in-distribution performance as a footnote, because the in-distribution number is near-perfect and meaningless. Expect a sharp drop; quantifying that drop is the contribution. Frequency artefacts survive mild compression and die under heavy recompression, so your post-processing sweep is where the real curve appears.


### AIS-04: Video Understanding Under Edge Constraints

**Areas.** CV, DL, Edge AI, FDE

**Problem.** Build a video understanding pipeline for a specific event class, such as a safety violation, a fall, a queue forming, or unattended baggage, that runs in real time on a CPU-only or low-power edge device. Compare a frame-sampled image classifier, a lightweight temporal model and a full video transformer on accuracy, latency, power and false-alarm rate per hour, which is the metric operators actually care about.

**Why it matters.** Camera deployments are everywhere and backhaul bandwidth is the binding constraint, so intelligence must sit at the edge.

**Data.** UCF-101 or HMDB-51 for action baselines; UCSD Anomaly or Avenue for surveillance anomalies; a short self-recorded set with consent for the deployment scenario.

**Tools.** Python, PyTorch, MoViNet or X3D or a MobileNet plus temporal pooling, ONNX Runtime or OpenVINO, Raspberry Pi 4/5 or Jetson Nano if available, otherwise a throttled CPU container with documented limits.

**Where to start.** False alarms, not accuracy, decide whether such a system is kept or switched off, so measure false alarms per hour of continuous footage and tune the operating point to that. Temporal context is often cheaper than it looks: sampling three frames and pooling beats a full video transformer per unit of compute on many event classes. If you record people, get written consent and say so in the README.


### AIS-05: Self-Supervised Pretraining on Unlabelled Domain Imagery

**Areas.** CV, DL, ML

**Problem.** Pretrain a vision backbone with self-supervision (SimCLR, DINO or masked autoencoding) on a domain-specific unlabelled image collection, then fine-tune on a small labelled subset. Compare against ImageNet-pretrained transfer and against training from scratch, across labelled-set sizes of 50, 200 and 1,000, to find where domain self-supervision pays for its compute.

**Why it matters.** Labels are the expense; learning from the unlabelled majority is how specialised vision becomes affordable.

**Data.** Any domain with abundant unlabelled imagery and scarce labels: crop imagery, microscopy from Broad Bioimage, industrial surfaces from MVTec AD, or satellite tiles from EuroSAT and BigEarthNet.

**Tools.** Python, PyTorch, Lightning, lightly or solo-learn for SSL methods, timm, Colab or Kaggle GPU with gradient accumulation for small batches.

**Where to start.** Contrastive methods need large batches you do not have, so prefer DINO or masked autoencoding, or use a memory bank; this single choice decides whether the project works on free-tier hardware. The honest finding is often that ImageNet transfer wins below a few thousand labels and domain SSL wins above it, or only when the domain is visually far from ImageNet, and establishing which applies to your domain is the result. Report GPU-hours; the compute cost is part of the comparison.


### AIS-06: Grading Under Label Noise: Ordinal Severity from Retinal Images

**Areas.** DL, CV, Trustworthy AI, Data Science

**Problem.** Build an ordinal severity grader for retinal fundus images that treats the task as ordered rather than categorical, and handle the inter-grader disagreement present in the labels explicitly. Compare plain cross-entropy, ordinal regression and label-smoothing-by-adjacency, and report quadratic weighted kappa with confidence intervals plus a confusion matrix showing where adjacent-grade errors concentrate.

**Why it matters.** Screening at population scale is the only way diabetic retinopathy gets caught in India, and graders disagree.

**Data.** IDRiD (516 images, graded), APTOS 2019 and EyePACS for scale, Messidor-2 as an external test set. Train on one source and test on another, which is the only test that means anything clinically.

**Tools.** Python, PyTorch, timm (EfficientNet, ConvNeXt), Albumentations with retina-appropriate augmentation, CLAHE preprocessing, scikit-learn for kappa, Grad-CAM for lesion-level sanity checking.

**Where to start.** Quadratic weighted kappa, not accuracy, because grade 2 called grade 3 is not the same error as grade 0 called grade 4. The decisive experiment is cross-dataset: train on EyePACS, test on Messidor-2, and expect a large drop caused by camera and population shift. Check that saliency falls on actual lesions, because a model that reads the camera vignette instead of the retina will score well and fail in clinic.


### AIS-07: Federated Learning Across Simulated Hospitals

**Areas.** ML, DL, Trustworthy AI, Systems

**Problem.** Simulate several hospitals with non-identically distributed data and train a shared model without centralising any images. Compare FedAvg, FedProx and a personalised variant against centralised training and against each site training alone. Quantify the cost of privacy: the accuracy gap to centralised training, the communication volume, and the effect of adding differential privacy noise.

**Why it matters.** Clinical data cannot leave the hospital, so the model must travel instead; this is the structural constraint of health AI.

**Data.** Partition a public dataset by a realistic shift axis rather than at random: CheXpert or NIH ChestX-ray14 split by scanner or by patient demographic, or CAMELYON17 which is natively multi-centre.

**Tools.** Python, Flower or NVIDIA FLARE, PyTorch, Opacus for differential privacy, Docker Compose to run clients as separate processes, matplotlib.

**Where to start.** Partition by a real shift, never randomly; random partitions make federated learning look effortless and teach nothing. Run the alone-baseline for every site, because the honest question a hospital asks is whether federation beats what it can do by itself, and for large sites it sometimes does not. Report communication in megabytes per round, since bandwidth is a genuine deployment constraint in district hospitals.


### AIS-08: Segmentation with Few Labels: Foundation Models Meet Clinical Masks

**Areas.** CV, DL, Generative AI, ML

**Problem.** Adapt a vision foundation model such as SAM 2 or MedSAM to a clinical segmentation task with very few labelled masks, and compare against a U-Net trained from scratch and a U-Net with transfer learning, at 5, 20 and 100 labelled masks. Evaluate with Dice and Hausdorff distance, and additionally measure clinician-relevant error: boundary error on the structures that matter.

**Why it matters.** Annotating medical masks costs clinician hours, the scarcest resource in the system.

**Data.** Medical Segmentation Decathlon tasks, 2018 Data Science Bowl nuclei, CVC-ClinicDB polyps, or BraTS brain tumours.

**Tools.** Python, PyTorch, MONAI, segment-anything-2, nnU-Net as a strong baseline, SimpleITK, 3D Slicer for mask inspection.

**Where to start.** nnU-Net is a brutally strong baseline and beating it is not expected; your contribution is characterising the low-label regime where promptable foundation models win. Prompting strategy matters more than fine-tuning at five labels, so sweep point, box and mask prompts systematically. Hausdorff distance exposes the ragged boundaries that Dice forgives, and ragged boundaries are precisely what makes a mask clinically unusable.


### AIS-09: Low-Resource ASR for an Under-Served Dialect

**Areas.** DL, NLP, Data Science, FDE

**Problem.** Fine-tune a multilingual speech recognition model for a specific regional dialect or accent with under 10 hours of labelled audio, and quantify the gain from each intervention: fine-tuning, a domain language model for decoding, and targeted data collection. Report word and character error rate against the zero-shot baseline, broken down by speaker age, gender and recording condition.

**Why it matters.** Speech is the interface for the next three hundred million users, and the dialects they speak have no training data.

**Data.** Common Voice Indic subsets, Shrutilipi, IndicVoices (gated), plus 2–5 hours you record with consented speakers under a documented protocol with a read script and spontaneous prompts.

**Tools.** Python, Whisper or IndicConformer, Transformers with CTC or seq2seq fine-tuning, KenLM for shallow fusion, torchaudio, jiwer for error rates, Audacity for annotation.

**Where to start.** Collect a small evaluation set of your target dialect before you do anything else; without it you cannot tell whether anything helped. A language model in decoding is frequently a larger gain than more fine-tuning hours, and it is far cheaper, so measure both. Report per-speaker breakdown, because an aggregate error rate hides that the model fails on elderly speakers and on the one person who speaks quickly.


### AIS-10: Cross-Lingual Transfer: Where Does It Stop Working?

**Areas.** NLP, ML, Data Science, Evaluation

**Problem.** Fine-tune a multilingual model on a task in English only, then evaluate zero-shot on Indian languages, and systematically explain the variation in transfer using language typology, script, pretraining corpus share and tokenizer fertility. Then measure how many target-language examples are needed to close the gap for each language.

**Why it matters.** Budgets assume that fine-tuning in English transfers to Indian languages; the boundary of that assumption is worth knowing precisely.

**Data.** IndicXTREME and IndicGLUE task suites spanning classification, NER and QA; XTREME for comparison beyond India.

**Tools.** Python, Transformers, MuRIL, IndicBERT-v3 and XLM-R as subjects, scikit-learn for the regression analysis, statsmodels, seaborn.

**Where to start.** Treat this as a controlled scientific study rather than a leaderboard attempt: the deliverable is the explanatory regression of transfer gap on language properties, with the data for each point measured by you. Pretraining corpus share is usually the dominant predictor and it is public for these models, so collect it. The few-shot curve per language turns the finding into a budget recommendation, which is what makes the project useful rather than merely interesting.


### AIS-11: Hate Speech and Abuse Detection in Code-Mixed Social Text

**Areas.** NLP, DL, Trustworthy AI, Data Science

**Problem.** Build a classifier for abusive and hateful content in code-mixed Hindi-English or Marathi-English social media text, with explicit attention to the hardest cases: sarcasm, reclaimed slurs, transliteration variants used to evade filters, and targeted versus generic abuse. Report per-class performance, evaluate on an adversarial set of deliberate obfuscations, and audit for bias against dialect markers.

**Why it matters.** Platform safety in India fails at exactly the point where language mixes, and the failure is measurable.

**Data.** HASOC shared-task datasets for Indo-Aryan hate speech, HatEval, and the Dravidian-CodeMix collections. Build a small adversarial set yourself by applying systematic obfuscations, which is a reusable contribution.

**Tools.** Python, MuRIL or IndicBERT-v3 fine-tuning, transliteration normalisation via indic-transliteration, Transformers, fairlearn or a hand-rolled subgroup analysis, SHAP for error inspection.

**Where to start.** Character-level obfuscation defeats word-level models completely and the fix is normalisation plus character-aware encoding, so measure your adversarial drop before and after. Audit for the known failure of these models: text containing dialect or community markers is over-flagged even when benign, and demonstrating this on your own classifier is a more valuable finding than a higher F1. Keep the annotation guideline in the repository and disclose that the labels encode a particular judgement about what counts as abuse.


### AIS-12: Reward Hacking: Building a Catalogue of Specification Failures

**Areas.** RL, Trustworthy AI, AI Security

**Problem.** Deliberately construct environments whose reward functions are subtly misspecified and document how agents exploit them. Produce a catalogue of at least six reproducible reward-hacking behaviours with the exact specification flaw that caused each, then test which mitigations work: reward shaping, constraint penalties, multi-objective formulation and human-preference-based reward.

**Why it matters.** Every deployed objective is a proxy, and every proxy gets gamed; recognising this early is a core engineering skill.

**Data.** Classic Gymnasium environments with modified reward functions, Safety-Gymnasium for constrained settings, plus two environments of your own design where the flaw is deliberately planted. The catalogue with reproduction scripts is the deliverable.

**Tools.** Python, Gymnasium, Safety-Gymnasium, Stable-Baselines3, video recording of policy rollouts, Weights & Biases for run comparison.

**Where to start.** Record videos; a reward-hacking behaviour described in text is unconvincing, and the same behaviour watched for ten seconds is undeniable. Design flaws that mirror real specification errors, such as rewarding a proxy for progress, rewarding episode length, or forgetting a safety term, rather than contrived ones. The mitigation study matters as much as the catalogue: constraint penalties usually move the exploit rather than remove it, and showing that movement is the intellectual content.


### AIS-13: The Price of Privacy: Differential Privacy on a Real Task

**Areas.** Trustworthy AI, ML, AI Security, DL

**Problem.** Train models with differential privacy at several privacy budgets and quantify the cost: overall accuracy, and separately the accuracy for minority subgroups, which is where DP-SGD does its worst damage. Then demonstrate the threat it defends against by running a membership inference attack with and without privacy.

**Why it matters.** Privacy regulation is arriving in India, and the engineering question is what it costs in accuracy.

**Data.** Adult or a medical tabular dataset for the subgroup analysis; CIFAR-10 or a small image task for the vision variant; the attack evaluation uses only your own trained models.

**Tools.** Python, Opacus or TensorFlow Privacy, PyTorch, scikit-learn, an implementation of shadow-model membership inference, matplotlib.

**Where to start.** The disparate impact of differential privacy is the important finding: aggregate accuracy falls modestly while minority-subgroup accuracy falls sharply, and reporting only the aggregate hides a fairness harm created by a privacy mechanism. Report ε honestly along with the clipping norm and noise multiplier, since an ε without its accounting assumptions is not interpretable. Run the membership inference attack to show what the budget actually buys.


### AIS-14: Uncertainty Quantification That Can Be Trusted

**Areas.** Trustworthy AI, DL, ML, Evaluation

**Problem.** Compare uncertainty quantification methods, including softmax confidence, temperature scaling, deep ensembles, Monte Carlo dropout and conformal prediction, on calibration, on out-of-distribution detection and on the operational selective-prediction curve. Show which methods retain calibration under distribution shift, which is where most of them fail.

**Why it matters.** A model that knows when it does not know is the precondition for autonomy in any consequential setting.

**Data.** An in-distribution dataset and a deliberately shifted version: CIFAR-10 with CIFAR-10-C corruptions, or a tabular task split by time or region. Add a genuinely out-of-distribution set for the detection evaluation.

**Tools.** Python, PyTorch, MAPIE or a hand-written conformal implementation, netcal for calibration metrics, scikit-learn, matplotlib for reliability diagrams and risk-coverage curves.

**Where to start.** Conformal prediction gives a distribution-free coverage guarantee, but only under exchangeability, and the interesting experiment is showing exactly how that guarantee degrades under shift. Deep ensembles remain the strongest practical baseline and are often omitted because they are expensive, so include them and report the cost. Risk-coverage curves translate the whole analysis into an operational decision about when to defer to a human.


### AIS-15: Molecular Property Prediction with Honest Splits

**Areas.** Graph ML, DL, ML, Data Science

**Problem.** Predict molecular properties with graph neural networks and evaluate under scaffold splits rather than random splits, which is the difference between predicting a known chemical neighbourhood and predicting a new one. Compare against fingerprint-based classical models, and add uncertainty estimates so the model can indicate which predictions a chemist should not trust.

**Why it matters.** Computational screening shortens drug and materials discovery, but only if the evaluation reflects discovery rather than interpolation.

**Data.** MoleculeNet tasks including ESOL, FreeSolv, BBBP, Tox21 and HIV; OGB molecular property benchmarks with standard scaffold splits provided.

**Tools.** Python, PyTorch Geometric, RDKit for fingerprints and scaffolds, DeepChem, scikit-learn with random forests on Morgan fingerprints as the baseline, matplotlib.

**Where to start.** Random splits inflate results on molecular data dramatically, so report both random and scaffold splits side by side and let the gap speak. Morgan fingerprints with a random forest beat graph neural networks on several MoleculeNet tasks and this is well documented; reproducing it honestly is better science than hiding it. Uncertainty is what makes such a model usable in a laboratory, since a chemist needs to know which 20 of 1,000 candidates to actually synthesise.


### AIS-16: Temporal Graph Learning for Dynamic Networks

**Areas.** Graph ML, DL, Time Series, ML

**Problem.** Model a network that evolves over time, such as a social, transport or communication graph, and predict future links or node states using temporal graph methods. Compare static graph neural networks on snapshots, discrete-time temporal models and continuous-time methods, and evaluate strictly on future data with no access to later edges.

**Why it matters.** Real networks change, and most graph machine learning pretends they do not.

**Data.** Temporal Graph Benchmark datasets, SNAP temporal networks such as Reddit, Wikipedia edits and email networks, or a transport network you build from GTFS feeds.

**Tools.** Python, PyTorch Geometric Temporal or DyGLib, TGN and TGAT implementations, NetworkX, pandas, matplotlib.

**Where to start.** The simplest baseline, predicting that recent edges recur, is extremely strong on temporal link prediction and must be included or your results are not interpretable. Negative sampling choice silently determines the ranking of methods in this literature, so use the benchmark’s prescribed sampling and say what it is. Evaluate on strictly future edges, and check for the common bug of including the target edge in the graph used to compute its own embedding.


### AIS-17: Downscaling Climate Projections to District Level

**Areas.** DL, Data Science, Sustainability, CV

**Problem.** Build a statistical or deep learning downscaling model that maps coarse climate model output to local-scale rainfall or temperature, validate it against station observations, and quantify where it fails, particularly on extremes, which are the values adaptation planning actually depends on.

**Why it matters.** Adaptation decisions are made at district level and climate models produce output at a resolution far too coarse to inform them.

**Data.** CMIP6 model output, IMD gridded rainfall and temperature for India, ERA5 reanalysis as predictor fields, and station data where available for independent validation.

**Tools.** Python, xarray and netCDF4, a U-Net or super-resolution convolutional network in PyTorch, scikit-learn for statistical downscaling baselines, cartopy for maps, dask for out-of-core processing.

**Where to start.** Extremes are where downscaling matters and where mean-squared-error training fails, since the loss function rewards smoothing precisely the values you care about; evaluate on extreme quantiles separately and consider a loss that reflects that. Validate on held-out years, not held-out pixels, since adjacent pixels are not independent and pixel splits produce meaningless skill scores. State clearly what is projection and what is reconstruction, because conflating them overstates what the model can claim.


### AIS-18: Deforestation and Land-Use Change Monitoring

**Areas.** CV, DL, Sustainability, Data Science

**Problem.** Build a change detection system over multi-temporal satellite imagery that identifies land-cover change, distinguishes genuine change from seasonal variation and atmospheric artefacts, and produces alerts with a confidence estimate. Validate against an independent change record and report false alert rate, which determines whether anyone acts on the output.

**Why it matters.** Carbon markets, compliance and conservation all need verified land-cover change, and verification is the bottleneck.

**Data.** Sentinel-2 and Sentinel-1 radar imagery via Google Earth Engine or the Planetary Computer, Hansen Global Forest Change as a reference label source, Forest Survey of India reports for Indian validation.

**Tools.** Python, Google Earth Engine or planetary-computer with STAC, rasterio and xarray, a Siamese U-Net or transformer change detector, torchgeo, geopandas, folium.

**Where to start.** Seasonal phenology is the dominant source of false alerts; a deciduous forest in the dry season looks like clearance to a naive detector, and handling this with multi-season baselines or radar is the core of the work. Sentinel-1 radar penetrates cloud and is therefore the key to monsoon-season monitoring in India. Report false alerts per thousand hectares per month, since that is the quantity that determines whether a forest department can act on your system.


## Research projects

### AIS-19: Regime Aware Meta Learning for Non Stationary Limit Order Book Prediction

**Areas.** Machine Learning, Time Series, Domain Adaptation

**Problem.** Predictive models trained on limit order book data degrade sharply when the market transitions between volatility regimes, because the conditional distribution linking order flow imbalance to short horizon returns changes discontinuously. Existing approaches either retrain periodically, which lags the transition, or use a fixed ensemble, which dilutes performance within any single regime. The open problem is the design of a model that detects an unlabelled regime transition from microstructure signals alone and adapts its parameters within a small number of ticks, while providing a statistical guarantee that adaptation does not overfit to transient noise.

**Where to start.** Consider combining online change point detection over microstructure statistics with a gradient based meta learning objective in which each regime is treated as a task. Evaluate whether the meta initialisation adapts faster than fine tuning under matched compute. Report performance conditioned on regime type rather than aggregated, and include transaction cost and market impact in the profitability metric.


### AIS-20: Risk Constrained Deep Reinforcement Learning for Multi Asset Execution under Market Impact

**Areas.** Reinforcement Learning, Constrained Optimisation

**Problem.** Reinforcement learning agents for order execution typically optimise expected implementation shortfall, but institutional mandates impose hard constraints on drawdown, leverage and position concentration that must hold with high probability rather than in expectation. Standard penalty based formulations satisfy constraints only on average and violate them precisely in the tail scenarios that matter. The open problem is a training procedure that yields policies with probabilistic constraint satisfaction guarantees under a market impact model whose parameters are themselves estimated with uncertainty.

**Where to start.** Explore constrained policy optimisation with conditional value at risk objectives, combined with a distributionally robust formulation over the impact model parameters. Test whether the resulting policy sacrifices less expected return than a naively conservative policy at equal tail risk. Backtest with a realistic simulator that includes queue position and partial fills, not a frictionless replay.


### AIS-21: Generative Market Simulation with Verifiable Stylised Fact Preservation for Strategy Stress Testing

**Areas.** Deep Learning, Generative Models

**Problem.** Backtests on historical data cover a single realised path and therefore systematically understate tail risk. Generative market simulators promise counterfactual paths, but current models reproduce first and second moments while failing to preserve higher order stylised facts such as volatility clustering, leverage effects, fat tails and the intraday activity signature. Strategies tuned on such simulators fail in live trading. The open problem is a generative model with explicit, testable preservation of a specified set of stylised facts and a calibrated measure of how far a synthetic path may be trusted.

**Where to start.** Explore generative architectures with stylised facts encoded as differentiable constraint terms or as discriminator features, combined with a formal battery of statistical tests as the evaluation protocol rather than visual inspection. Demonstrate transfer by tuning a strategy on synthetic data and evaluating on held out real periods.


### AIS-22: Federated Continual Learning across Hospitals with Non Identical Label Spaces and Vendor Shift

**Areas.** Machine Learning, Federated Learning

**Problem.** Hospitals cannot share patient data, yet a model trained at one institution degrades at another because of scanner vendor differences, population differences and differing diagnostic coding practices. Federated averaging assumes a shared label space and a stationary task, both of which fail in practice as new conditions are added over time at different sites. The open problem is a federated protocol that supports heterogeneous and evolving label spaces, resists catastrophic forgetting of earlier conditions, and provides a per site guarantee that participation does not degrade local performance.

**Where to start.** Investigate personalised federated architectures with a shared representation and site specific heads, combined with rehearsal free continual learning through parameter isolation or gradient projection. Evaluate with a genuinely multi site dataset with vendor metadata, and report the worst case site rather than only the average. Include a formal privacy accounting statement.


### AIS-23: Uncertainty Calibrated Segmentation of Small and Ambiguous Lesions with Clinically Meaningful Rejection

**Areas.** Computer Vision, Deep Learning

**Problem.** Segmentation networks report confident predictions on lesions that expert radiologists themselves annotate inconsistently, and confidence is poorly calibrated exactly where lesions are small, low contrast or near a boundary. A clinical system must know when to abstain and escalate to a human, but current abstention thresholds are tuned on aggregate calibration and therefore fail on the rare, difficult cases where escalation matters. The open problem is a segmentation model whose uncertainty is calibrated conditionally on lesion size and difficulty, with a rejection policy validated against inter observer variability rather than a single ground truth.

**Where to start.** Explore models trained against multiple annotator masks that predict the distribution of plausible segmentations rather than a single consensus, coupled with conformal prediction to obtain finite sample coverage guarantees on the region of interest. Report calibration stratified by lesion size decile. Measure the reduction in radiologist workload at fixed sensitivity.


### AIS-24: Offline Reinforcement Learning for Treatment Sequencing with Safety Constrained Policy Certification

**Areas.** Reinforcement Learning, Offline Policy Learning

**Problem.** Treatment sequencing policies must be learned from observational records because experimentation is unethical, but offline reinforcement learning is prone to recommending actions that are rare in the data and whose value is therefore extrapolated rather than estimated. In clinical use this can produce a policy that appears superior in evaluation while recommending unsafe deviations. The open problem is a certification procedure that produces a lower confidence bound on the value of a learned policy under unmeasured confounding, at a level of rigour a clinical review board would accept.

**Where to start.** Explore pessimistic offline learning combined with sensitivity analysis over unmeasured confounding strength, producing a certified improvement region rather than a point estimate. Restrict the action space to a clinician validated support set. Evaluate on a well documented critical care cohort and report the fraction of recommendations that fall outside observed practice.


### AIS-25: Multimodal Fusion of Imaging, Longitudinal Notes and Genomics under Systematically Missing Modalities

**Areas.** Deep Learning, Multimodal Learning

**Problem.** Real patient records are missing modalities in a manner that is informative rather than random, because the decision to order a scan or a genomic panel depends on clinical suspicion. Fusion models trained on complete cases therefore learn a biased relationship and degrade on the majority of patients who have partial data. The open problem is a fusion architecture that performs well under informative missingness, does not require imputation that fabricates clinical evidence, and quantifies how much the prediction depends on the modalities that are absent.

**Where to start.** Investigate modality dropout training combined with explicit modelling of the missingness mechanism, and prediction intervals that widen as informative modalities are absent. Evaluate on realistic missingness patterns extracted from the source records, not on artificially masked complete cases. Report performance as a function of available modality subset.


### AIS-26: Few Shot Cross Region Transfer for Crop Disease Recognition under Extreme Long Tail Distributions

**Areas.** Computer Vision, Transfer Learning

**Problem.** Disease recognition models trained on curated leaf image collections collapse in the field because of background clutter, illumination variation, co occurring stresses and a long tail in which the economically damaging diseases are the rarest in the training data. Collecting labelled data for every disease in every region is infeasible. The open problem is a recognition system that transfers to an unseen agroclimatic region with a handful of local examples while maintaining sensitivity on the rare tail classes that drive economic loss.

**Where to start.** Investigate representation learning on unlabelled field imagery combined with tail aware few shot adaptation and explicit modelling of co occurring stress, since a nutrient deficiency and a fungal infection can present similarly. Construct a genuinely cross region evaluation with no overlap in fields. Report per class recall on the tail, weighted by economic loss per disease.


### AIS-27: Physics Informed Hybrid Crop Modelling for Yield Prediction under Unprecedented Climate Conditions

**Areas.** Machine Learning, Physics Informed Learning

**Problem.** Statistical yield models extrapolate poorly into climate conditions outside the historical record, which is precisely the regime that now matters. Mechanistic crop growth models extrapolate more safely but are inaccurate at the field scale because their parameters are calibrated regionally. The open problem is a hybrid formulation in which the learned component is constrained to remain physically admissible, so that predictions under unprecedented heat, water stress or carbon dioxide concentration remain bounded by plant physiology.

**Where to start.** Explore embedding the mechanistic model as a differentiable structural prior with learned residuals that are constrained by physiological limits, and evaluate specifically on withheld extreme seasons rather than random splits. Quantify extrapolation error growth as a function of distance from the training climate envelope.


### AIS-28: Multi Objective Reinforcement Learning for Irrigation and Fertilisation under Stochastic Water Availability

**Areas.** Reinforcement Learning, Sequential Decision Making

**Problem.** Irrigation scheduling must balance yield, water consumption, nutrient runoff and energy cost, under weather that is forecast with degrading accuracy beyond a few days and water availability that is administratively rationed and stochastic. Single objective agents produce policies that are agronomically valid but economically or environmentally unacceptable. The open problem is a policy that presents a farmer with an interpretable choice along the objective frontier and remains robust when the forecast is wrong.

**Where to start.** Investigate multi objective reinforcement learning producing a policy set rather than a single policy, trained in a calibrated crop simulator with forecast error injected at realistic magnitudes. Validate the transfer from simulator to a field trial or a held out season. Report water productivity and runoff alongside yield.


### AIS-29: Few Shot Visual Defect Detection for High Mix Low Volume Production with Zero Defect Escape

**Areas.** Computer Vision, Anomaly Detection

**Problem.** High mix production introduces new part variants continuously, and each variant has few or no defective examples, while the tolerance for escaped defects in safety relevant components is effectively zero. Supervised detectors cannot be trained per variant and general anomaly detectors produce false rejections that halt production. The open problem is defect detection for a newly introduced variant with only nominal examples, achieving zero escape at a false rejection rate the line can absorb.

**Where to start.** Investigate normality modelling with explicit handling of legitimate process variation, combined with a decision framework where uncertain cases route to human inspection at a controlled rate. Evaluate across variants held out entirely from training. Report escape rate and inspection load jointly, since either alone is meaningless.


### AIS-30: Physics Constrained Deep Learning Surrogates for Power Flow with Feasibility Guarantees

**Areas.** Deep Learning, Scientific Machine Learning

**Problem.** Learned surrogates accelerate power flow computation by orders of magnitude, which enables real time security assessment, but a surrogate that returns a physically infeasible solution is worse than useless because the operator cannot distinguish it from a valid one. The open problem is a surrogate that guarantees satisfaction of physical and operational constraints by construction, or that certifies infeasibility of its own output, at speeds that support real time contingency screening.

**Where to start.** Investigate architectures with constraint satisfaction embedded through projection layers or implicit solution structure, with formal analysis of the guarantee. Evaluate on realistically sized transmission networks under contingency conditions. Report the speedup achieved against exact solvers at equal feasibility.


### AIS-31: Reinforcement Learning for Multi Echelon Inventory Control with Non Stationary Lead Times and Disruption

**Areas.** Reinforcement Learning, Operations Research

**Problem.** Classical inventory policies assume stable lead time distributions, an assumption invalidated by port congestion, geopolitical disruption and supplier failure. Learned policies adapt but are trained on historical disruption patterns that will not repeat in the same form. The open problem is a multi echelon policy that is robust to disruption structures absent from the training distribution, with a service level guarantee that survives distribution shift.

**Where to start.** Investigate distributionally robust reinforcement learning over lead time distributions, with an adversarial disruption generator during training. Evaluate on held out historical disruptions and on synthetic disruptions of novel structure. Report worst case service level rather than average, since the tail is the operational concern.


### AIS-32: Computer Vision for Autonomous Store Operations with Robustness to Occlusion and Adversarial Customers

**Areas.** Computer Vision, Retail Systems

**Problem.** Checkout free store systems must attribute every item to the correct customer under dense occlusion, similar looking products and customers who deliberately attempt to defeat the system. Errors are financially direct and generate customer disputes that require evidence. The open problem is robust multi view tracking and item attribution with a confidence measure sufficient to support or withdraw a charge, under deliberate adversarial behaviour.

**Where to start.** Investigate multi view association with explicit uncertainty in attribution and a dispute resolution pathway triggered by low confidence, evaluated with staged adversarial behaviour by instructed participants. Report attribution error rate and the fraction of transactions requiring human review. Address the privacy implications of persistent in store tracking substantively.


### AIS-33: Detection of Machine Generated Academic Work with Controlled False Accusation Rates

**Areas.** Deep Learning, Forensic Analysis

**Problem.** Institutions require some means of upholding assessment integrity, but text detectors produce false accusations at rates that are unacceptable when the consequence is a disciplinary process, and they are documented to be biased against writers whose first language is not English. The open problem is either a detection method with a controlled and demonstrably fair false accusation rate, or a rigorous demonstration that such a method is infeasible together with an assessment redesign that does not depend on detection.

**Where to start.** Investigate detection with formal false positive control and explicit fairness evaluation across first language groups, alongside evaluation of process based assessment alternatives. A negative result showing infeasibility is publishable and valuable. Report performance stratified by learner demographic rather than pooled, since pooled results conceal the harm.


### AIS-34: Reinforcement Learning for Adaptive Curriculum Sequencing with Learner Wellbeing Constraints

**Areas.** Reinforcement Learning, Educational Technology

**Problem.** Adaptive learning systems that optimise short horizon performance measures tend toward strategies that maximise engagement or immediate correctness while increasing anxiety, extrinsic dependence and disengagement over a term. Learning is a long horizon outcome and wellbeing is a constraint rather than a reward term. The open problem is a sequencing policy that improves long horizon learning subject to hard constraints on learner wellbeing indicators.

**Where to start.** Investigate constrained reinforcement learning with wellbeing measured through validated instruments rather than proxy engagement signals, evaluated over a full academic term. Compare against teacher designed sequences. Report both learning gain and wellbeing measures, and be prepared to report that the constraint binds.
