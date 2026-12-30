# AI Scientist

Models, learning methods and careful evaluation.

[Back to all roles and how to apply](../README.md)

## Build projects

### AIS-01: Quantization Cliff Mapping for Indic Language Models

**Areas.** LLM Optimization, DL, NLP, Evaluation

**Problem.** Systematically quantize an open multilingual model at FP16, INT8, 4-bit NF4, GPTQ and AWQ, then measure quality degradation separately for English and at least four Indian languages across scripts. Find the point at which each language’s quality collapses, and test whether tokenizer fertility predicts which languages break first.

**Why it matters.** Serving costs decide whether a vernacular AI product is viable; nobody has mapped where Indic quality actually breaks under compression.

**Data.** IndicGLUE and the IndicXTREME task suite for evaluation; FLORES-200 for translation quality; AI4Bharat models (IndicBERT-v3, Airavata) and a multilingual base such as Gemma or Qwen as subjects.

**Tools.** Python, Hugging Face Transformers, bitsandbytes, AutoGPTQ, AutoAWQ, llama.cpp for GGUF variants, Kaggle or Colab free-tier T4 GPUs, matplotlib.

**Where to start.** Measure per-language token fertility first; it costs an hour and it will frame your whole result. Use task metrics, not perplexity, because perplexity moves smoothly while downstream accuracy falls off a cliff. Run each configuration three times with different evaluation sample draws and report spread. The expected finding, that low-resource and non-Latin-script languages degrade earlier and harder, is worth proving carefully on your own numbers rather than asserting.


### AIS-02: Parameter-Efficient Fine-Tuning Bake-Off Under One GPU-Hour

**Areas.** LLM Optimization, ML, DL, FDE

**Problem.** Under a strict compute budget of one GPU-hour per method, compare full fine-tuning (where feasible), LoRA, QLoRA, DoRA, prompt tuning and plain few-shot prompting on the same domain task. Report quality, trainable parameter count, peak memory, training time and inference overhead, and identify at which dataset size each method becomes the right choice.

**Why it matters.** Every team that fine-tunes faces this exact choice and almost none of them measure it on their own task.

**Data.** A domain task with real asymmetry: Indian legal clause classification from InLegalNER or the IL-TUR benchmark, or medical question answering from MedMCQA. Subsample to 100, 500, 2,000 and 10,000 examples to get the data-size axis.

**Tools.** Python, PEFT, TRL, bitsandbytes, Unsloth for speed, Weights & Biases or MLflow for experiment tracking, Colab or Kaggle T4.

**Where to start.** The dataset-size axis is the contribution; a single-size comparison has been done many times. Hold the evaluation set absolutely fixed and tune each method’s learning rate with the same small search, otherwise you are comparing your tuning effort rather than the methods. Report the crossover points explicitly, and include the inference-time cost of adapters, which is routinely omitted and matters in production.


### AIS-03: Distilling a Task-Specific Small Model from a Large Teacher

**Areas.** LLM Optimization, DL, Generative AI, FDE

**Problem.** Take one narrow, high-volume task and distil a large teacher into a model under one billion parameters that matches the teacher within a stated tolerance at a fraction of the cost. Compare response distillation, rationale distillation (train on teacher reasoning traces) and direct supervised fine-tuning on human labels, and report the quality-cost frontier.

**Why it matters.** The margin in applied AI comes from replacing a large general model with a small specialised one that is good enough.

**Data.** Choose a task with verifiable answers: support-ticket routing, Indic sentiment from IndicSentiment, or structured extraction from invoices. Generate the teacher’s labelled set yourself and publish it with the teacher version and prompts recorded, because an undocumented synthetic set is not reusable.

**Tools.** Python, Transformers, TRL, a hosted or large open model as teacher, a small base such as Qwen 0.5B or SmolLM, ONNX Runtime or llama.cpp for deployment measurement, FastAPI.

**Where to start.** Rationale distillation usually beats response distillation at small scale, which is counterintuitive and worth demonstrating rather than assuming. Filter the teacher’s outputs before training on them; unfiltered teacher noise is the most common reason distillation underperforms, and a simple self-consistency filter over three teacher samples is cheap and effective. State the tolerance before you train, not after, or the result stops being a result.


### AIS-04: Retrieval Evaluation Before Generation: A Diagnostic Suite

**Areas.** LLM, NLP, Evaluation, Data Science

**Problem.** Build a diagnostic suite that separates retrieval failure from generation failure in a RAG system. For each question, record whether the answer-bearing chunk was retrieved at all, whether it was ranked within the context window, and whether the generator used it. Produce a confusion matrix over these three stages and show which stage dominates the error budget on your corpus.

**Why it matters.** Most RAG failures are retrieval failures wearing a generation costume, and most teams debug the wrong layer.

**Data.** Natural Questions or HotpotQA for questions with gold supporting passages; then repeat the analysis on a domain corpus with hand-written gold spans, such as public service regulations or an open insurance policy set, where chunk boundaries behave differently.

**Tools.** Python, LangChain or LlamaIndex, FAISS or Qdrant, BM25 via rank\_bm25, sentence-transformers, RAGAS for reference metrics, pandas.

**Where to start.** Gold supporting passages are what make this project tractable; choose a dataset that has them. The useful plot is recall@k against k for your retriever compared with BM25, and it will frequently humble a dense-only pipeline on domain text. Then check attribution: ask whether the generated answer is actually entailed by the retrieved chunks, because a correct answer from parametric memory is a retrieval failure that your accuracy metric will hide.


### AIS-05: Chunking Is the Model: A Controlled Study

**Areas.** LLM, NLP, Data Engineering

**Problem.** Hold the embedding model, retriever and generator fixed, and vary only the chunking strategy: fixed token windows at several sizes, sentence windows with overlap, recursive structural splitting, semantic splitting by embedding distance, and layout-aware splitting that respects headings, tables and clauses. Measure end-to-end answer quality and retrieval recall for each, per document type.

**Why it matters.** Chunking is treated as a configuration detail and is often the largest single lever in a RAG system.

**Data.** A deliberately mixed corpus: scanned circulars and tabular annexures from data.gov.in, a textbook in markdown, and a set of legal judgments. Mixed structure is the point, since every strategy wins on some document type.

**Tools.** Python, LlamaIndex or Unstructured.io for parsing, PyMuPDF, Chroma or Qdrant, sentence-transformers, RAGAS, plotly.

**Where to start.** Tables are where every naive chunker fails, and they are usually where the answer lives, so include table-heavy documents on purpose. Semantic chunking is expensive and often loses to a well-tuned recursive splitter, which is a result worth publishing honestly rather than burying. Report cost per thousand documents for each strategy, since ingestion cost is the reason production systems do not use the fanciest method.


### AIS-06: Synthetic Data That Actually Transfers

**Areas.** Generative AI, CV, DL, Data Science

**Problem.** Generate synthetic training images for a narrow classification or detection task with a diffusion model, then measure whether a model trained on synthetic data transfers to real test data. Sweep the real-to-synthetic mixing ratio and find the point where synthetic data starts to hurt. Diagnose the failure mode: is it distribution shift, label noise, or collapse of diversity?

**Why it matters.** Synthetic data is sold as the answer to data scarcity and usually fails to transfer; proving when it does is worth a company.

**Data.** A small real dataset to be augmented: PlantVillage crop disease classes, or an industrial defect set such as MVTec AD. Generate with Stable Diffusion plus LoRA or ControlNet conditioning on real samples.

**Tools.** Python, Diffusers, PEFT for LoRA, ControlNet, timm for the classifier, CLIP and FID or KID for distribution metrics, Colab or Kaggle GPU.

**Where to start.** Measure diversity, not just fidelity. The usual failure is that a LoRA fine-tuned on 50 real images generates 5,000 near-duplicates, so FID looks acceptable while transfer fails; report a nearest-neighbour duplication rate against the real set. The mixing-ratio curve is your headline result, and the interesting part is the downturn, not the peak.


### AIS-07: Controllable Generation for Indian Design Contexts

**Areas.** Generative AI, CV, DL

**Problem.** Fine-tune a diffusion model with LoRA for a specific Indian visual domain, such as regional textile patterns, Devanagari or Modi-script signage, or traditional architectural elements, and build structural control with ControlNet so the output respects layout. Evaluate against the base model with a human preference study and an automated faithfulness metric, and document where the base model fails.

**Why it matters.** Global image models render Indian clothing, scripts, signage and faces badly, and that gap is a product.

**Data.** Curate your own LoRA training set of 200–800 images with documented provenance and licence, drawing from open museum collections, Openverse or Wikimedia Commons. Dataset curation and its licence audit are part of what we review.

**Tools.** Python, Diffusers, Kohya\_ss or PEFT for LoRA training, ControlNet (canny, depth, scribble), CLIP score, a small preference study with at least 20 raters and inter-rater agreement, Gradio.

**Where to start.** Script rendering is the hardest case and the most valuable: diffusion models cannot spell Devanagari, so if you choose signage, evaluate with character-level accuracy by OCR rather than by eye. Keep the licence audit honest, because a model trained on scraped copyrighted art cannot be released, and we will ask to see the audit. Run the preference study blind and report agreement, or it carries no weight.


### AIS-08: Detecting and Attributing AI-Generated Media

**Areas.** Generative AI, CV, AI Security, DL

**Problem.** Build a detector that distinguishes AI-generated from camera-captured images and, where possible, attributes the generator family. Test it honestly: on in-distribution generators, on a generator held out from training, and after realistic post-processing such as JPEG recompression, resizing, screenshotting and social-media re-encoding. Separately, implement an invisible watermark and measure its survival under the same transformations.

**Why it matters.** Provenance is becoming regulation, not a nicety; detection and watermarking are both live markets.

**Data.** CNNDetection data, the FakeImageDataset, or GenImage; add your own generations from two or three model families; hold one family out entirely as the generalisation test.

**Tools.** Python, PyTorch, timm backbones, frequency-domain features (FFT, DCT) as a second view, Invisible-Watermark or a DWT-DCT implementation, Albumentations for the post-processing pipeline, scikit-learn.

**Where to start.** Report held-out-generator performance as the headline and in-distribution performance as a footnote, because the in-distribution number is near-perfect and meaningless. Expect a sharp drop; quantifying that drop is the contribution. Frequency artefacts survive mild compression and die under heavy recompression, so your post-processing sweep is where the real curve appears.


### AIS-09: Video Understanding Under Edge Constraints

**Areas.** CV, DL, Edge AI, FDE

**Problem.** Build a video understanding pipeline for a specific event class, such as a safety violation, a fall, a queue forming, or unattended baggage, that runs in real time on a CPU-only or low-power edge device. Compare a frame-sampled image classifier, a lightweight temporal model and a full video transformer on accuracy, latency, power and false-alarm rate per hour, which is the metric operators actually care about.

**Why it matters.** Camera deployments are everywhere and backhaul bandwidth is the binding constraint, so intelligence must sit at the edge.

**Data.** UCF-101 or HMDB-51 for action baselines; UCSD Anomaly or Avenue for surveillance anomalies; a short self-recorded set with consent for the deployment scenario.

**Tools.** Python, PyTorch, MoViNet or X3D or a MobileNet plus temporal pooling, ONNX Runtime or OpenVINO, Raspberry Pi 4/5 or Jetson Nano if available, otherwise a throttled CPU container with documented limits.

**Where to start.** False alarms, not accuracy, decide whether such a system is kept or switched off, so measure false alarms per hour of continuous footage and tune the operating point to that. Temporal context is often cheaper than it looks: sampling three frames and pooling beats a full video transformer per unit of compute on many event classes. If you record people, get written consent and say so in the README.


### AIS-10: Self-Supervised Pretraining on Unlabelled Domain Imagery

**Areas.** CV, DL, ML

**Problem.** Pretrain a vision backbone with self-supervision (SimCLR, DINO or masked autoencoding) on a domain-specific unlabelled image collection, then fine-tune on a small labelled subset. Compare against ImageNet-pretrained transfer and against training from scratch, across labelled-set sizes of 50, 200 and 1,000, to find where domain self-supervision pays for its compute.

**Why it matters.** Labels are the expense; learning from the unlabelled majority is how specialised vision becomes affordable.

**Data.** Any domain with abundant unlabelled imagery and scarce labels: crop imagery, microscopy from Broad Bioimage, industrial surfaces from MVTec AD, or satellite tiles from EuroSAT and BigEarthNet.

**Tools.** Python, PyTorch, Lightning, lightly or solo-learn for SSL methods, timm, Colab or Kaggle GPU with gradient accumulation for small batches.

**Where to start.** Contrastive methods need large batches you do not have, so prefer DINO or masked autoencoding, or use a memory bank; this single choice decides whether the project works on free-tier hardware. The honest finding is often that ImageNet transfer wins below a few thousand labels and domain SSL wins above it, or only when the domain is visually far from ImageNet, and establishing which applies to your domain is the result. Report GPU-hours; the compute cost is part of the comparison.


### AIS-11: Grading Under Label Noise: Ordinal Severity from Retinal Images

**Areas.** DL, CV, Trustworthy AI, Data Science

**Problem.** Build an ordinal severity grader for retinal fundus images that treats the task as ordered rather than categorical, and handle the inter-grader disagreement present in the labels explicitly. Compare plain cross-entropy, ordinal regression and label-smoothing-by-adjacency, and report quadratic weighted kappa with confidence intervals plus a confusion matrix showing where adjacent-grade errors concentrate.

**Why it matters.** Screening at population scale is the only way diabetic retinopathy gets caught in India, and graders disagree.

**Data.** IDRiD (516 images, graded), APTOS 2019 and EyePACS for scale, Messidor-2 as an external test set. Train on one source and test on another, which is the only test that means anything clinically.

**Tools.** Python, PyTorch, timm (EfficientNet, ConvNeXt), Albumentations with retina-appropriate augmentation, CLAHE preprocessing, scikit-learn for kappa, Grad-CAM for lesion-level sanity checking.

**Where to start.** Quadratic weighted kappa, not accuracy, because grade 2 called grade 3 is not the same error as grade 0 called grade 4. The decisive experiment is cross-dataset: train on EyePACS, test on Messidor-2, and expect a large drop caused by camera and population shift. Check that saliency falls on actual lesions, because a model that reads the camera vignette instead of the retina will score well and fail in clinic.


### AIS-12: Federated Learning Across Simulated Hospitals

**Areas.** ML, DL, Trustworthy AI, Systems

**Problem.** Simulate several hospitals with non-identically distributed data and train a shared model without centralising any images. Compare FedAvg, FedProx and a personalised variant against centralised training and against each site training alone. Quantify the cost of privacy: the accuracy gap to centralised training, the communication volume, and the effect of adding differential privacy noise.

**Why it matters.** Clinical data cannot leave the hospital, so the model must travel instead; this is the structural constraint of health AI.

**Data.** Partition a public dataset by a realistic shift axis rather than at random: CheXpert or NIH ChestX-ray14 split by scanner or by patient demographic, or CAMELYON17 which is natively multi-centre.

**Tools.** Python, Flower or NVIDIA FLARE, PyTorch, Opacus for differential privacy, Docker Compose to run clients as separate processes, matplotlib.

**Where to start.** Partition by a real shift, never randomly; random partitions make federated learning look effortless and teach nothing. Run the alone-baseline for every site, because the honest question a hospital asks is whether federation beats what it can do by itself, and for large sites it sometimes does not. Report communication in megabytes per round, since bandwidth is a genuine deployment constraint in district hospitals.


### AIS-13: Segmentation with Few Labels: Foundation Models Meet Clinical Masks

**Areas.** CV, DL, Generative AI, ML

**Problem.** Adapt a vision foundation model such as SAM 2 or MedSAM to a clinical segmentation task with very few labelled masks, and compare against a U-Net trained from scratch and a U-Net with transfer learning, at 5, 20 and 100 labelled masks. Evaluate with Dice and Hausdorff distance, and additionally measure clinician-relevant error: boundary error on the structures that matter.

**Why it matters.** Annotating medical masks costs clinician hours, the scarcest resource in the system.

**Data.** Medical Segmentation Decathlon tasks, 2018 Data Science Bowl nuclei, CVC-ClinicDB polyps, or BraTS brain tumours.

**Tools.** Python, PyTorch, MONAI, segment-anything-2, nnU-Net as a strong baseline, SimpleITK, 3D Slicer for mask inspection.

**Where to start.** nnU-Net is a brutally strong baseline and beating it is not expected; your contribution is characterising the low-label regime where promptable foundation models win. Prompting strategy matters more than fine-tuning at five labels, so sweep point, box and mask prompts systematically. Hausdorff distance exposes the ragged boundaries that Dice forgives, and ragged boundaries are precisely what makes a mask clinically unusable.


### AIS-14: Low-Resource ASR for an Under-Served Dialect

**Areas.** DL, NLP, Data Science, FDE

**Problem.** Fine-tune a multilingual speech recognition model for a specific regional dialect or accent with under 10 hours of labelled audio, and quantify the gain from each intervention: fine-tuning, a domain language model for decoding, and targeted data collection. Report word and character error rate against the zero-shot baseline, broken down by speaker age, gender and recording condition.

**Why it matters.** Speech is the interface for the next three hundred million users, and the dialects they speak have no training data.

**Data.** Common Voice Indic subsets, Shrutilipi, IndicVoices (gated), plus 2–5 hours you record with consented speakers under a documented protocol with a read script and spontaneous prompts.

**Tools.** Python, Whisper or IndicConformer, Transformers with CTC or seq2seq fine-tuning, KenLM for shallow fusion, torchaudio, jiwer for error rates, Audacity for annotation.

**Where to start.** Collect a small evaluation set of your target dialect before you do anything else; without it you cannot tell whether anything helped. A language model in decoding is frequently a larger gain than more fine-tuning hours, and it is far cheaper, so measure both. Report per-speaker breakdown, because an aggregate error rate hides that the model fails on elderly speakers and on the one person who speaks quickly.


### AIS-15: Cross-Lingual Transfer: Where Does It Stop Working?

**Areas.** NLP, ML, Data Science, Evaluation

**Problem.** Fine-tune a multilingual model on a task in English only, then evaluate zero-shot on Indian languages, and systematically explain the variation in transfer using language typology, script, pretraining corpus share and tokenizer fertility. Then measure how many target-language examples are needed to close the gap for each language.

**Why it matters.** Budgets assume that fine-tuning in English transfers to Indian languages; the boundary of that assumption is worth knowing precisely.

**Data.** IndicXTREME and IndicGLUE task suites spanning classification, NER and QA; XTREME for comparison beyond India.

**Tools.** Python, Transformers, MuRIL, IndicBERT-v3 and XLM-R as subjects, scikit-learn for the regression analysis, statsmodels, seaborn.

**Where to start.** Treat this as a controlled scientific study rather than a leaderboard attempt: the deliverable is the explanatory regression of transfer gap on language properties, with the data for each point measured by you. Pretraining corpus share is usually the dominant predictor and it is public for these models, so collect it. The few-shot curve per language turns the finding into a budget recommendation, which is what makes the project useful rather than merely interesting.


### AIS-16: Hate Speech and Abuse Detection in Code-Mixed Social Text

**Areas.** NLP, DL, Trustworthy AI, Data Science

**Problem.** Build a classifier for abusive and hateful content in code-mixed Hindi-English or Marathi-English social media text, with explicit attention to the hardest cases: sarcasm, reclaimed slurs, transliteration variants used to evade filters, and targeted versus generic abuse. Report per-class performance, evaluate on an adversarial set of deliberate obfuscations, and audit for bias against dialect markers.

**Why it matters.** Platform safety in India fails at exactly the point where language mixes, and the failure is measurable.

**Data.** HASOC shared-task datasets for Indo-Aryan hate speech, HatEval, and the Dravidian-CodeMix collections. Build a small adversarial set yourself by applying systematic obfuscations, which is a reusable contribution.

**Tools.** Python, MuRIL or IndicBERT-v3 fine-tuning, transliteration normalisation via indic-transliteration, Transformers, fairlearn or a hand-rolled subgroup analysis, SHAP for error inspection.

**Where to start.** Character-level obfuscation defeats word-level models completely and the fix is normalisation plus character-aware encoding, so measure your adversarial drop before and after. Audit for the known failure of these models: text containing dialect or community markers is over-flagged even when benign, and demonstrating this on your own classifier is a more valuable finding than a higher F1. Keep the annotation guideline in the repository and disclose that the labels encode a particular judgement about what counts as abuse.


### AIS-17: Machine Translation Quality Estimation Without References

**Areas.** NLP, ML, Evaluation, FDE

**Problem.** Build a reference-free quality estimation model that predicts the quality of a machine translation into an Indian language, so that low-confidence outputs can be routed to human review. Evaluate correlation with human judgement, and demonstrate the operational payoff: the fraction of errors caught for a given review budget.

**Why it matters.** Nobody can post-edit a million translated pages; the system must say which ones to check.

**Data.** WMT quality estimation shared-task data including Indic pairs, FLORES-200 for parallel evaluation, plus your own small human-annotated set of 300 translations scored by two bilingual raters with agreement reported.

**Tools.** Python, COMET and COMET-Kiwi for reference-free estimation, LaBSE embeddings for a cheap baseline, Transformers for a fine-tuned estimator, scipy for correlation, matplotlib.

**Where to start.** The cheap baseline, cosine similarity between source and translation in a multilingual embedding space, is surprisingly hard to beat and must be included or your result has no floor. Report Spearman correlation with human scores, and then convert it into the review-budget curve, since that is the form in which the finding is actionable. Collect your own human annotations even if small; shared-task scores for Indic pairs are sparse and your own set grounds the whole project.


### AIS-18: Reward Hacking: Building a Catalogue of Specification Failures

**Areas.** RL, Trustworthy AI, AI Security

**Problem.** Deliberately construct environments whose reward functions are subtly misspecified and document how agents exploit them. Produce a catalogue of at least six reproducible reward-hacking behaviours with the exact specification flaw that caused each, then test which mitigations work: reward shaping, constraint penalties, multi-objective formulation and human-preference-based reward.

**Why it matters.** Every deployed objective is a proxy, and every proxy gets gamed; recognising this early is a core engineering skill.

**Data.** Classic Gymnasium environments with modified reward functions, Safety-Gymnasium for constrained settings, plus two environments of your own design where the flaw is deliberately planted. The catalogue with reproduction scripts is the deliverable.

**Tools.** Python, Gymnasium, Safety-Gymnasium, Stable-Baselines3, video recording of policy rollouts, Weights & Biases for run comparison.

**Where to start.** Record videos; a reward-hacking behaviour described in text is unconvincing, and the same behaviour watched for ten seconds is undeniable. Design flaws that mirror real specification errors, such as rewarding a proxy for progress, rewarding episode length, or forgetting a safety term, rather than contrived ones. The mitigation study matters as much as the catalogue: constraint penalties usually move the exploit rather than remove it, and showing that movement is the intellectual content.


### AIS-19: Preference Optimisation for a Narrow Assistant

**Areas.** RL, LLM, Generative AI, Evaluation

**Problem.** Collect your own preference data for a narrow assistant task, train a reward model, then align a small language model using DPO and compare against supervised fine-tuning alone and against the base model. Measure win rate with a blind human evaluation and with an automated judge, and report how the two disagree, which is itself the most interesting result.

**Why it matters.** Alignment from preferences is now standard practice, and doing it end to end at small scale teaches more than reading about it.

**Data.** Generate response pairs from a base model for 500–1,000 prompts in your chosen narrow domain, then collect preferences from volunteers under a documented annotation guideline with an agreement check. HH-RLHF and UltraFeedback serve as comparison data.

**Tools.** Python, TRL for DPO and reward modelling, PEFT with LoRA, a 1B–3B base model, Gradio for the annotation interface, scipy for agreement statistics.

**Where to start.** Annotation quality is the ceiling on everything downstream, so write the guideline first and measure inter-annotator agreement before training; agreement below about 0.6 means your preference signal is mostly noise. Automated judges have a documented bias toward longer answers, so control for response length in your comparison or your win rate is measuring verbosity. Check for the standard DPO failure of degenerate lengthening and report length statistics alongside win rate.


### AIS-20: The Price of Privacy: Differential Privacy on a Real Task

**Areas.** Trustworthy AI, ML, AI Security, DL

**Problem.** Train models with differential privacy at several privacy budgets and quantify the cost: overall accuracy, and separately the accuracy for minority subgroups, which is where DP-SGD does its worst damage. Then demonstrate the threat it defends against by running a membership inference attack with and without privacy.

**Why it matters.** Privacy regulation is arriving in India, and the engineering question is what it costs in accuracy.

**Data.** Adult or a medical tabular dataset for the subgroup analysis; CIFAR-10 or a small image task for the vision variant; the attack evaluation uses only your own trained models.

**Tools.** Python, Opacus or TensorFlow Privacy, PyTorch, scikit-learn, an implementation of shadow-model membership inference, matplotlib.

**Where to start.** The disparate impact of differential privacy is the important finding: aggregate accuracy falls modestly while minority-subgroup accuracy falls sharply, and reporting only the aggregate hides a fairness harm created by a privacy mechanism. Report ε honestly along with the clipping norm and noise multiplier, since an ε without its accounting assumptions is not interpretable. Run the membership inference attack to show what the budget actually buys.


### AIS-21: Uncertainty Quantification That Can Be Trusted

**Areas.** Trustworthy AI, DL, ML, Evaluation

**Problem.** Compare uncertainty quantification methods, including softmax confidence, temperature scaling, deep ensembles, Monte Carlo dropout and conformal prediction, on calibration, on out-of-distribution detection and on the operational selective-prediction curve. Show which methods retain calibration under distribution shift, which is where most of them fail.

**Why it matters.** A model that knows when it does not know is the precondition for autonomy in any consequential setting.

**Data.** An in-distribution dataset and a deliberately shifted version: CIFAR-10 with CIFAR-10-C corruptions, or a tabular task split by time or region. Add a genuinely out-of-distribution set for the detection evaluation.

**Tools.** Python, PyTorch, MAPIE or a hand-written conformal implementation, netcal for calibration metrics, scikit-learn, matplotlib for reliability diagrams and risk-coverage curves.

**Where to start.** Conformal prediction gives a distribution-free coverage guarantee, but only under exchangeability, and the interesting experiment is showing exactly how that guarantee degrades under shift. Deep ensembles remain the strongest practical baseline and are often omitted because they are expensive, so include them and report the cost. Risk-coverage curves translate the whole analysis into an operational decision about when to defer to a human.


### AIS-22: Auditing a Language Model for Social Bias in the Indian Context

**Areas.** Trustworthy AI, NLP, LLM, Evaluation

**Problem.** Construct an evaluation instrument for social bias along axes relevant to India, such as region, language, gender and occupation stereotypes, and audit several open models with it. Measure bias in generation and in downstream task behaviour, report uncertainty, and then test whether a mitigation such as instruction prefixing or fine-tuning actually reduces it or merely hides it.

**Why it matters.** Western bias benchmarks do not measure the axes that matter in India, and the measurement instruments themselves have to be built.

**Data.** Build a templated probe set in the style of StereoSet and CrowS-Pairs but with Indian context, validated by at least three annotators; IndicSentiment and occupation-association templates for downstream measurement.

**Tools.** Python, Transformers, open models of several sizes and families, scipy for significance testing, fairlearn, Gradio for the annotation interface.

**Where to start.** Instrument construction is most of the work and the most valuable part; a careless template set measures its own artefacts rather than the model. Validate items with multiple annotators and discard those without agreement. Report confidence intervals and compare against a shuffled-label control, because bias scores are noisy and small differences between models are routinely over-interpreted. Handle the material carefully and document the ethical considerations of constructing stereotype probes.


### AIS-23: Data Poisoning and Backdoors in the Training Supply Chain

**Areas.** AI Security, DL, Trustworthy AI

**Problem.** Demonstrate a backdoor attack on a model you train, where a small fraction of poisoned training examples causes a targeted misclassification on inputs carrying a trigger while leaving clean accuracy intact. Then evaluate defences: activation clustering, spectral signatures, fine-pruning and data provenance checks, measuring detection rate against poisoning fraction and trigger subtlety.

**Why it matters.** Models are trained on scraped data and downloaded weights, and almost nobody verifies either.

**Data.** CIFAR-10 or GTSRB traffic signs for the vision backdoor, or a text classification set for the NLP variant; you create the poisoned subsets, and the poisoning recipe is part of the deliverable.

**Tools.** Python, PyTorch, the Adversarial Robustness Toolbox or BackdoorBox, timm, scikit-learn for the defence analysis, matplotlib.

**Where to start.** The alarming result is how small the poisoning fraction can be while remaining effective, often well under one per cent, and establishing that curve on your own data is the core experiment. Defences work well against the obvious triggers used in papers and much worse against subtle blended ones, so vary trigger subtlety deliberately. Confine everything to your own models and datasets, and write the responsible-disclosure framing into the report.


### AIS-24: Adversarial Robustness: What Actually Survives an Adaptive Attack

**Areas.** AI Security, DL, CV, Evaluation

**Problem.** Implement several defences against adversarial examples, including adversarial training, input transformation and randomised smoothing, and evaluate each against an adaptive attacker who knows the defence. Show which defences are genuinely robust and which merely obscure gradients, and report the clean-accuracy cost of real robustness.

**Why it matters.** Most published defences fall to an attacker who knows the defence, and learning to attack properly is how one learns to defend.

**Data.** CIFAR-10 and a subset of ImageNet for the standard setting; RobustBench for reference numbers and pretrained robust models to compare against.

**Tools.** Python, PyTorch, torchattacks or Foolbox, AutoAttack as the standard-setting evaluation, RobustBench, Colab or Kaggle GPU.

**Where to start.** Gradient masking is the classic trap: a defence shows excellent accuracy under PGD and collapses under AutoAttack, and reproducing that collapse yourself teaches more than any amount of reading. Always report accuracy under AutoAttack at a stated perturbation budget, since it is the community’s agreed evaluation floor. Adversarial training genuinely works and genuinely costs clean accuracy and compute; quantify that trade-off rather than treating robustness as free.


### AIS-25: Model Extraction and the Economics of Stealing a Model

**Areas.** AI Security, ML, FDE

**Problem.** Mount a model extraction attack against a model you have deployed yourself, training a clone from query responses alone, and measure the extraction cost in queries and rupees to reach a given fidelity. Then evaluate defences, including rate limiting, output perturbation, watermarking and confidence truncation, measuring both the increase in extraction cost and the degradation they impose on legitimate users.

**Why it matters.** If a model can be cheaply cloned through its API, the business around it has no moat.

**Data.** Deploy your own victim model on a standard task such as CIFAR-10 or a tabular classifier; the attack queries are generated by you, with and without access to in-distribution data, since that distinction dominates the cost.

**Tools.** Python, PyTorch, an API wrapper with instrumented logging, knockoff-nets-style extraction, a watermarking implementation, FastAPI, matplotlib.

**Where to start.** The decisive variable is whether the attacker has in-distribution data, and quantifying how much cheaper extraction becomes with it is the project’s cleanest result. Measure fidelity, agreement with the victim on its own predictions, rather than only accuracy, because a clone can be accurate without being a copy. Every defence taxes legitimate users, so plot defence strength against legitimate-user degradation and let the curve make the argument.


### AIS-26: Molecular Property Prediction with Honest Splits

**Areas.** Graph ML, DL, ML, Data Science

**Problem.** Predict molecular properties with graph neural networks and evaluate under scaffold splits rather than random splits, which is the difference between predicting a known chemical neighbourhood and predicting a new one. Compare against fingerprint-based classical models, and add uncertainty estimates so the model can indicate which predictions a chemist should not trust.

**Why it matters.** Computational screening shortens drug and materials discovery, but only if the evaluation reflects discovery rather than interpolation.

**Data.** MoleculeNet tasks including ESOL, FreeSolv, BBBP, Tox21 and HIV; OGB molecular property benchmarks with standard scaffold splits provided.

**Tools.** Python, PyTorch Geometric, RDKit for fingerprints and scaffolds, DeepChem, scikit-learn with random forests on Morgan fingerprints as the baseline, matplotlib.

**Where to start.** Random splits inflate results on molecular data dramatically, so report both random and scaffold splits side by side and let the gap speak. Morgan fingerprints with a random forest beat graph neural networks on several MoleculeNet tasks and this is well documented; reproducing it honestly is better science than hiding it. Uncertainty is what makes such a model usable in a laboratory, since a chemist needs to know which 20 of 1,000 candidates to actually synthesise.


### AIS-27: Temporal Graph Learning for Dynamic Networks

**Areas.** Graph ML, DL, Time Series, ML

**Problem.** Model a network that evolves over time, such as a social, transport or communication graph, and predict future links or node states using temporal graph methods. Compare static graph neural networks on snapshots, discrete-time temporal models and continuous-time methods, and evaluate strictly on future data with no access to later edges.

**Why it matters.** Real networks change, and most graph machine learning pretends they do not.

**Data.** Temporal Graph Benchmark datasets, SNAP temporal networks such as Reddit, Wikipedia edits and email networks, or a transport network you build from GTFS feeds.

**Tools.** Python, PyTorch Geometric Temporal or DyGLib, TGN and TGAT implementations, NetworkX, pandas, matplotlib.

**Where to start.** The simplest baseline, predicting that recent edges recur, is extremely strong on temporal link prediction and must be included or your results are not interpretable. Negative sampling choice silently determines the ranking of methods in this literature, so use the benchmark’s prescribed sampling and say what it is. Evaluate on strictly future edges, and check for the common bug of including the target edge in the graph used to compute its own embedding.


## Research projects

### AIS-28: Regime Aware Meta Learning for Non Stationary Limit Order Book Prediction

**Areas.** Machine Learning, Time Series, Domain Adaptation

**Problem.** Predictive models trained on limit order book data degrade sharply when the market transitions between volatility regimes, because the conditional distribution linking order flow imbalance to short horizon returns changes discontinuously. Existing approaches either retrain periodically, which lags the transition, or use a fixed ensemble, which dilutes performance within any single regime. The open problem is the design of a model that detects an unlabelled regime transition from microstructure signals alone and adapts its parameters within a small number of ticks, while providing a statistical guarantee that adaptation does not overfit to transient noise.

**Where to start.** Consider combining online change point detection over microstructure statistics with a gradient based meta learning objective in which each regime is treated as a task. Evaluate whether the meta initialisation adapts faster than fine tuning under matched compute. Report performance conditioned on regime type rather than aggregated, and include transaction cost and market impact in the profitability metric.


### AIS-29: Risk Constrained Deep Reinforcement Learning for Multi Asset Execution under Market Impact

**Areas.** Reinforcement Learning, Constrained Optimisation

**Problem.** Reinforcement learning agents for order execution typically optimise expected implementation shortfall, but institutional mandates impose hard constraints on drawdown, leverage and position concentration that must hold with high probability rather than in expectation. Standard penalty based formulations satisfy constraints only on average and violate them precisely in the tail scenarios that matter. The open problem is a training procedure that yields policies with probabilistic constraint satisfaction guarantees under a market impact model whose parameters are themselves estimated with uncertainty.

**Where to start.** Explore constrained policy optimisation with conditional value at risk objectives, combined with a distributionally robust formulation over the impact model parameters. Test whether the resulting policy sacrifices less expected return than a naively conservative policy at equal tail risk. Backtest with a realistic simulator that includes queue position and partial fills, not a frictionless replay.


### AIS-30: Generative Market Simulation with Verifiable Stylised Fact Preservation for Strategy Stress Testing

**Areas.** Deep Learning, Generative Models

**Problem.** Backtests on historical data cover a single realised path and therefore systematically understate tail risk. Generative market simulators promise counterfactual paths, but current models reproduce first and second moments while failing to preserve higher order stylised facts such as volatility clustering, leverage effects, fat tails and the intraday activity signature. Strategies tuned on such simulators fail in live trading. The open problem is a generative model with explicit, testable preservation of a specified set of stylised facts and a calibrated measure of how far a synthetic path may be trusted.

**Where to start.** Explore generative architectures with stylised facts encoded as differentiable constraint terms or as discriminator features, combined with a formal battery of statistical tests as the evaluation protocol rather than visual inspection. Demonstrate transfer by tuning a strategy on synthetic data and evaluating on held out real periods.


### AIS-31: Federated Continual Learning across Hospitals with Non Identical Label Spaces and Vendor Shift

**Areas.** Machine Learning, Federated Learning

**Problem.** Hospitals cannot share patient data, yet a model trained at one institution degrades at another because of scanner vendor differences, population differences and differing diagnostic coding practices. Federated averaging assumes a shared label space and a stationary task, both of which fail in practice as new conditions are added over time at different sites. The open problem is a federated protocol that supports heterogeneous and evolving label spaces, resists catastrophic forgetting of earlier conditions, and provides a per site guarantee that participation does not degrade local performance.

**Where to start.** Investigate personalised federated architectures with a shared representation and site specific heads, combined with rehearsal free continual learning through parameter isolation or gradient projection. Evaluate with a genuinely multi site dataset with vendor metadata, and report the worst case site rather than only the average. Include a formal privacy accounting statement.


### AIS-32: Uncertainty Calibrated Segmentation of Small and Ambiguous Lesions with Clinically Meaningful Rejection

**Areas.** Computer Vision, Deep Learning

**Problem.** Segmentation networks report confident predictions on lesions that expert radiologists themselves annotate inconsistently, and confidence is poorly calibrated exactly where lesions are small, low contrast or near a boundary. A clinical system must know when to abstain and escalate to a human, but current abstention thresholds are tuned on aggregate calibration and therefore fail on the rare, difficult cases where escalation matters. The open problem is a segmentation model whose uncertainty is calibrated conditionally on lesion size and difficulty, with a rejection policy validated against inter observer variability rather than a single ground truth.

**Where to start.** Explore models trained against multiple annotator masks that predict the distribution of plausible segmentations rather than a single consensus, coupled with conformal prediction to obtain finite sample coverage guarantees on the region of interest. Report calibration stratified by lesion size decile. Measure the reduction in radiologist workload at fixed sensitivity.


### AIS-33: Clinically Grounded Retrieval Augmented Generation with Verifiable Citation and Contradiction Detection

**Areas.** Retrieval Augmented Generation, Large Language Models

**Problem.** Language models used for clinical decision support generate fluent answers that cite guidelines which either do not contain the claim or have since been superseded. Retrieval augmentation reduces but does not eliminate the problem, because the generator can still produce an assertion not entailed by any retrieved passage. The open problem is a generation architecture in which every clinical assertion is mechanically linked to supporting evidence, contradictions among retrieved sources are surfaced rather than silently resolved, and guideline recency is enforced.

**Where to start.** Investigate sentence level attribution with a natural language inference verifier in the decoding loop, plus explicit modelling of guideline versioning in the retrieval index. Construct an evaluation set containing deliberately contradictory and outdated sources. Report unsupported assertion rate as the primary metric rather than only answer accuracy, and validate with practising clinicians.


### AIS-34: Offline Reinforcement Learning for Treatment Sequencing with Safety Constrained Policy Certification

**Areas.** Reinforcement Learning, Offline Policy Learning

**Problem.** Treatment sequencing policies must be learned from observational records because experimentation is unethical, but offline reinforcement learning is prone to recommending actions that are rare in the data and whose value is therefore extrapolated rather than estimated. In clinical use this can produce a policy that appears superior in evaluation while recommending unsafe deviations. The open problem is a certification procedure that produces a lower confidence bound on the value of a learned policy under unmeasured confounding, at a level of rigour a clinical review board would accept.

**Where to start.** Explore pessimistic offline learning combined with sensitivity analysis over unmeasured confounding strength, producing a certified improvement region rather than a point estimate. Restrict the action space to a clinician validated support set. Evaluate on a well documented critical care cohort and report the fraction of recommendations that fall outside observed practice.


### AIS-35: Multimodal Fusion of Imaging, Longitudinal Notes and Genomics under Systematically Missing Modalities

**Areas.** Deep Learning, Multimodal Learning

**Problem.** Real patient records are missing modalities in a manner that is informative rather than random, because the decision to order a scan or a genomic panel depends on clinical suspicion. Fusion models trained on complete cases therefore learn a biased relationship and degrade on the majority of patients who have partial data. The open problem is a fusion architecture that performs well under informative missingness, does not require imputation that fabricates clinical evidence, and quantifies how much the prediction depends on the modalities that are absent.

**Where to start.** Investigate modality dropout training combined with explicit modelling of the missingness mechanism, and prediction intervals that widen as informative modalities are absent. Evaluate on realistic missingness patterns extracted from the source records, not on artificially masked complete cases. Report performance as a function of available modality subset.


### AIS-36: Token Efficient Clinical Summarisation with Guaranteed Preservation of Safety Critical Content

**Areas.** Token Optimisation, Large Language Models

**Problem.** Summarising a long patient record for a handover reduces cognitive load, but an omission of an allergy, an anticoagulant or a recent adverse event can be fatal. Aggressive token reduction improves cost and latency while increasing omission risk, and current summarisation metrics do not measure safety critical omission at all. The open problem is a compression method with a guarantee that a defined class of safety critical facts is preserved, together with a metric that makes omission of such facts visible.

**Where to start.** Investigate a two stage design in which a deterministic extractor guarantees inclusion of a safety critical fact set while a generative model compresses the remainder, with verification that every extracted fact appears in the output. Define a clinician validated safety critical ontology. Report token reduction against safety critical recall, which should be reported at one hundred percent or the method is inadmissible.


### AIS-37: Few Shot Cross Region Transfer for Crop Disease Recognition under Extreme Long Tail Distributions

**Areas.** Computer Vision, Transfer Learning

**Problem.** Disease recognition models trained on curated leaf image collections collapse in the field because of background clutter, illumination variation, co occurring stresses and a long tail in which the economically damaging diseases are the rarest in the training data. Collecting labelled data for every disease in every region is infeasible. The open problem is a recognition system that transfers to an unseen agroclimatic region with a handful of local examples while maintaining sensitivity on the rare tail classes that drive economic loss.

**Where to start.** Investigate representation learning on unlabelled field imagery combined with tail aware few shot adaptation and explicit modelling of co occurring stress, since a nutrient deficiency and a fungal infection can present similarly. Construct a genuinely cross region evaluation with no overlap in fields. Report per class recall on the tail, weighted by economic loss per disease.


### AIS-38: Physics Informed Hybrid Crop Modelling for Yield Prediction under Unprecedented Climate Conditions

**Areas.** Machine Learning, Physics Informed Learning

**Problem.** Statistical yield models extrapolate poorly into climate conditions outside the historical record, which is precisely the regime that now matters. Mechanistic crop growth models extrapolate more safely but are inaccurate at the field scale because their parameters are calibrated regionally. The open problem is a hybrid formulation in which the learned component is constrained to remain physically admissible, so that predictions under unprecedented heat, water stress or carbon dioxide concentration remain bounded by plant physiology.

**Where to start.** Explore embedding the mechanistic model as a differentiable structural prior with learned residuals that are constrained by physiological limits, and evaluate specifically on withheld extreme seasons rather than random splits. Quantify extrapolation error growth as a function of distance from the training climate envelope.


### AIS-39: Multi Objective Reinforcement Learning for Irrigation and Fertilisation under Stochastic Water Availability

**Areas.** Reinforcement Learning, Sequential Decision Making

**Problem.** Irrigation scheduling must balance yield, water consumption, nutrient runoff and energy cost, under weather that is forecast with degrading accuracy beyond a few days and water availability that is administratively rationed and stochastic. Single objective agents produce policies that are agronomically valid but economically or environmentally unacceptable. The open problem is a policy that presents a farmer with an interpretable choice along the objective frontier and remains robust when the forecast is wrong.

**Where to start.** Investigate multi objective reinforcement learning producing a policy set rather than a single policy, trained in a calibrated crop simulator with forecast error injected at realistic magnitudes. Validate the transfer from simulator to a field trial or a held out season. Report water productivity and runoff alongside yield.


### AIS-40: Provably Bounded Backdoor Risk in Models Trained on Third Party and Web Scraped Data

**Areas.** Cyber Security, Machine Learning Security

**Problem.** Modern models are trained on data whose provenance cannot be verified, creating an opening for data poisoning that installs a backdoor triggered by an attacker chosen pattern. Existing defences are empirical and are repeatedly broken by adaptive attacks. The open problem is a training procedure that provides a certified bound on the influence any bounded fraction of poisoned samples can exert on the learned function, at accuracy levels competitive with standard training.

**Where to start.** Investigate certified defences based on partitioned ensembles or robust aggregation with formal influence bounds, and quantify the accuracy cost of certification. Evaluate against adaptive attacks designed with full knowledge of the defence. Report the certified radius achieved at each accuracy level rather than only empirical robustness.


### AIS-41: Automated Exploitability Assessment of Discovered Vulnerabilities with Calibrated Confidence

**Areas.** Deep Learning, Program Analysis

**Problem.** Vulnerability scanners produce far more findings than any organisation can remediate, and severity scores are generic rather than specific to the deployed configuration. Deciding which findings are actually exploitable in context is the bottleneck. The open problem is an automated assessment that reasons over code, configuration and reachability to produce a calibrated probability of exploitability, with the calibration validated rather than assumed.

**Where to start.** Consider combining static reachability analysis with learned models over code and configuration context, producing probabilities validated against confirmed exploitation outcomes. Evaluate calibration explicitly with reliability diagrams. Measure the reduction in remediation effort at fixed residual risk.


### AIS-42: Deepfake and Synthetic Media Attribution that Generalises to Unseen Generators

**Areas.** Computer Vision, Media Forensics

**Problem.** Detectors trained on outputs of known generative models collapse when a new generator or a new post processing pipeline appears, and social media compression removes the artefacts most detectors rely upon. Attribution, meaning identification of which generator produced a piece of media, is even less robust. The open problem is a forensic method whose signal derives from properties common to a class of generative processes rather than artefacts of a specific model, and that survives realistic distribution channels.

**Where to start.** Investigate detection based on physical or statistical inconsistencies that any synthesis process must produce, evaluated strictly on generators released after the training data was fixed. Include realistic social media compression and re encoding in the evaluation pipeline. Report performance separately for each unseen generator rather than pooled.


### AIS-43: Few Shot Visual Defect Detection for High Mix Low Volume Production with Zero Defect Escape

**Areas.** Computer Vision, Anomaly Detection

**Problem.** High mix production introduces new part variants continuously, and each variant has few or no defective examples, while the tolerance for escaped defects in safety relevant components is effectively zero. Supervised detectors cannot be trained per variant and general anomaly detectors produce false rejections that halt production. The open problem is defect detection for a newly introduced variant with only nominal examples, achieving zero escape at a false rejection rate the line can absorb.

**Where to start.** Investigate normality modelling with explicit handling of legitimate process variation, combined with a decision framework where uncertain cases route to human inspection at a controlled rate. Evaluate across variants held out entirely from training. Report escape rate and inspection load jointly, since either alone is meaningless.


### AIS-44: Physics Constrained Deep Learning Surrogates for Power Flow with Feasibility Guarantees

**Areas.** Deep Learning, Scientific Machine Learning

**Problem.** Learned surrogates accelerate power flow computation by orders of magnitude, which enables real time security assessment, but a surrogate that returns a physically infeasible solution is worse than useless because the operator cannot distinguish it from a valid one. The open problem is a surrogate that guarantees satisfaction of physical and operational constraints by construction, or that certifies infeasibility of its own output, at speeds that support real time contingency screening.

**Where to start.** Investigate architectures with constraint satisfaction embedded through projection layers or implicit solution structure, with formal analysis of the guarantee. Evaluate on realistically sized transmission networks under contingency conditions. Report the speedup achieved against exact solvers at equal feasibility.


### AIS-45: Reinforcement Learning for Multi Echelon Inventory Control with Non Stationary Lead Times and Disruption

**Areas.** Reinforcement Learning, Operations Research

**Problem.** Classical inventory policies assume stable lead time distributions, an assumption invalidated by port congestion, geopolitical disruption and supplier failure. Learned policies adapt but are trained on historical disruption patterns that will not repeat in the same form. The open problem is a multi echelon policy that is robust to disruption structures absent from the training distribution, with a service level guarantee that survives distribution shift.

**Where to start.** Investigate distributionally robust reinforcement learning over lead time distributions, with an adversarial disruption generator during training. Evaluate on held out historical disruptions and on synthetic disruptions of novel structure. Report worst case service level rather than average, since the tail is the operational concern.


### AIS-46: Computer Vision for Autonomous Store Operations with Robustness to Occlusion and Adversarial Customers

**Areas.** Computer Vision, Retail Systems

**Problem.** Checkout free store systems must attribute every item to the correct customer under dense occlusion, similar looking products and customers who deliberately attempt to defeat the system. Errors are financially direct and generate customer disputes that require evidence. The open problem is robust multi view tracking and item attribution with a confidence measure sufficient to support or withdraw a charge, under deliberate adversarial behaviour.

**Where to start.** Investigate multi view association with explicit uncertainty in attribution and a dispute resolution pathway triggered by low confidence, evaluated with staged adversarial behaviour by instructed participants. Report attribution error rate and the fraction of transactions requiring human review. Address the privacy implications of persistent in store tracking substantively.


### AIS-47: Detection of Machine Generated Academic Work with Controlled False Accusation Rates

**Areas.** Deep Learning, Forensic Analysis

**Problem.** Institutions require some means of upholding assessment integrity, but text detectors produce false accusations at rates that are unacceptable when the consequence is a disciplinary process, and they are documented to be biased against writers whose first language is not English. The open problem is either a detection method with a controlled and demonstrably fair false accusation rate, or a rigorous demonstration that such a method is infeasible together with an assessment redesign that does not depend on detection.

**Where to start.** Investigate detection with formal false positive control and explicit fairness evaluation across first language groups, alongside evaluation of process based assessment alternatives. A negative result showing infeasibility is publishable and valuable. Report performance stratified by learner demographic rather than pooled, since pooled results conceal the harm.


### AIS-48: Reinforcement Learning for Adaptive Curriculum Sequencing with Learner Wellbeing Constraints

**Areas.** Reinforcement Learning, Educational Technology

**Problem.** Adaptive learning systems that optimise short horizon performance measures tend toward strategies that maximise engagement or immediate correctness while increasing anxiety, extrinsic dependence and disengagement over a term. Learning is a long horizon outcome and wellbeing is a constraint rather than a reward term. The open problem is a sequencing policy that improves long horizon learning subject to hard constraints on learner wellbeing indicators.

**Where to start.** Investigate constrained reinforcement learning with wellbeing measured through validated instruments rather than proxy engagement signals, evaluated over a full academic term. Compare against teacher designed sequences. Report both learning gain and wellbeing measures, and be prepared to report that the constraint binds.
