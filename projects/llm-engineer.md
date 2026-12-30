# LLM Engineer

Fine-tuning, retrieval and serving of language models.

[Back to all roles and how to apply](../README.md)

## Build projects

### LLM-01: Quantization Cliff Mapping for Indic Language Models

**Areas.** LLM Optimization, DL, NLP, Evaluation

**Problem.** Systematically quantize an open multilingual model at FP16, INT8, 4-bit NF4, GPTQ and AWQ, then measure quality degradation separately for English and at least four Indian languages across scripts. Find the point at which each language’s quality collapses, and test whether tokenizer fertility predicts which languages break first.

**Why it matters.** Serving costs decide whether a vernacular AI product is viable; nobody has mapped where Indic quality actually breaks under compression.

**Data.** IndicGLUE and the IndicXTREME task suite for evaluation; FLORES-200 for translation quality; AI4Bharat models (IndicBERT-v3, Airavata) and a multilingual base such as Gemma or Qwen as subjects.

**Tools.** Python, Hugging Face Transformers, bitsandbytes, AutoGPTQ, AutoAWQ, llama.cpp for GGUF variants, Kaggle or Colab free-tier T4 GPUs, matplotlib.

**Where to start.** Measure per-language token fertility first; it costs an hour and it will frame your whole result. Use task metrics, not perplexity, because perplexity moves smoothly while downstream accuracy falls off a cliff. Run each configuration three times with different evaluation sample draws and report spread. The expected finding, that low-resource and non-Latin-script languages degrade earlier and harder, is worth proving carefully on your own numbers rather than asserting.


### LLM-02: Speculative Decoding on Commodity Hardware

**Areas.** LLM Optimization, DL, Systems

**Problem.** Implement speculative decoding with a small draft model and a large target model, and characterise the actual speed-up as a function of draft model size, acceptance threshold, draft length and domain. Show where speculation loses: the configurations where verification overhead exceeds the tokens saved.

**Why it matters.** Latency is the product; speculative decoding is the cheapest known way to buy it back.

**Data.** No data collection needed for the mechanism. Evaluate throughput and output equivalence on Alpaca instructions, HumanEval for code, and a long-form summarisation set, so that acceptance rate is measured across genuinely different token distributions.

**Tools.** Python, PyTorch, Hugging Face assisted\_generation as the reference, then a hand-written implementation, vLLM for a production comparison, NVIDIA Nsight or simple CUDA event timers, a single T4 or L4 GPU.

**Where to start.** Write the naive version yourself before using the library one, because the acceptance-rejection step is where the subtlety lives and reading it in a library teaches you less. Verify output distribution equivalence, not just speed; a fast implementation that changes the output distribution is a bug, and the standard test is to compare greedy outputs exactly. Acceptance rate varies enormously by domain; code accepts far better than open prose, and explaining why is the interesting part of your report.


### LLM-03: KV-Cache Budgeting for Long-Context Serving

**Areas.** LLM Optimization, DL, Systems

**Problem.** Compare KV-cache compression strategies under a fixed memory budget: sliding window, attention-sink retention, heavy-hitter eviction (H2O-style), and quantized cache. Measure retrieval accuracy in long documents, generation quality and tokens per second per gigabyte as the budget tightens.

**Why it matters.** Context length is sold as a feature and paid for in memory; whoever makes long context cheap wins the serving market.

**Data.** LongBench for long-context tasks; a needle-in-a-haystack probe you construct at several depths and context lengths; Indian legal judgments or NCERT textbooks as a long-document corpus with natural structure.

**Tools.** Python, PyTorch, Transformers with custom attention hooks, vLLM or SGLang for the baseline server, memory profiling with torch.cuda.memory\_stats, seaborn for the budget-quality heatmaps.

**Where to start.** Build the needle probe first; it is a two-day job and it is the only instrument that will show you clearly where each policy fails. Expect eviction policies to look excellent on perplexity and bad on retrieval, which is exactly the discrepancy worth reporting. Watch for the attention-sink effect: dropping the first few tokens degrades quality far more than their count suggests, and discovering that yourself is more valuable than reading it.


### LLM-04: Parameter-Efficient Fine-Tuning Bake-Off Under One GPU-Hour

**Areas.** LLM Optimization, ML, DL, FDE

**Problem.** Under a strict compute budget of one GPU-hour per method, compare full fine-tuning (where feasible), LoRA, QLoRA, DoRA, prompt tuning and plain few-shot prompting on the same domain task. Report quality, trainable parameter count, peak memory, training time and inference overhead, and identify at which dataset size each method becomes the right choice.

**Why it matters.** Every team that fine-tunes faces this exact choice and almost none of them measure it on their own task.

**Data.** A domain task with real asymmetry: Indian legal clause classification from InLegalNER or the IL-TUR benchmark, or medical question answering from MedMCQA. Subsample to 100, 500, 2,000 and 10,000 examples to get the data-size axis.

**Tools.** Python, PEFT, TRL, bitsandbytes, Unsloth for speed, Weights & Biases or MLflow for experiment tracking, Colab or Kaggle T4.

**Where to start.** The dataset-size axis is the contribution; a single-size comparison has been done many times. Hold the evaluation set absolutely fixed and tune each method’s learning rate with the same small search, otherwise you are comparing your tuning effort rather than the methods. Report the crossover points explicitly, and include the inference-time cost of adapters, which is routinely omitted and matters in production.


### LLM-05: Distilling a Task-Specific Small Model from a Large Teacher

**Areas.** LLM Optimization, DL, Generative AI, FDE

**Problem.** Take one narrow, high-volume task and distil a large teacher into a model under one billion parameters that matches the teacher within a stated tolerance at a fraction of the cost. Compare response distillation, rationale distillation (train on teacher reasoning traces) and direct supervised fine-tuning on human labels, and report the quality-cost frontier.

**Why it matters.** The margin in applied AI comes from replacing a large general model with a small specialised one that is good enough.

**Data.** Choose a task with verifiable answers: support-ticket routing, Indic sentiment from IndicSentiment, or structured extraction from invoices. Generate the teacher’s labelled set yourself and publish it with the teacher version and prompts recorded, because an undocumented synthetic set is not reusable.

**Tools.** Python, Transformers, TRL, a hosted or large open model as teacher, a small base such as Qwen 0.5B or SmolLM, ONNX Runtime or llama.cpp for deployment measurement, FastAPI.

**Where to start.** Rationale distillation usually beats response distillation at small scale, which is counterintuitive and worth demonstrating rather than assuming. Filter the teacher’s outputs before training on them; unfiltered teacher noise is the most common reason distillation underperforms, and a simple self-consistency filter over three teacher samples is cheap and effective. State the tolerance before you train, not after, or the result stops being a result.


### LLM-06: Retrieval Evaluation Before Generation: A Diagnostic Suite

**Areas.** LLM, NLP, Evaluation, Data Science

**Problem.** Build a diagnostic suite that separates retrieval failure from generation failure in a RAG system. For each question, record whether the answer-bearing chunk was retrieved at all, whether it was ranked within the context window, and whether the generator used it. Produce a confusion matrix over these three stages and show which stage dominates the error budget on your corpus.

**Why it matters.** Most RAG failures are retrieval failures wearing a generation costume, and most teams debug the wrong layer.

**Data.** Natural Questions or HotpotQA for questions with gold supporting passages; then repeat the analysis on a domain corpus with hand-written gold spans, such as public service regulations or an open insurance policy set, where chunk boundaries behave differently.

**Tools.** Python, LangChain or LlamaIndex, FAISS or Qdrant, BM25 via rank\_bm25, sentence-transformers, RAGAS for reference metrics, pandas.

**Where to start.** Gold supporting passages are what make this project tractable; choose a dataset that has them. The useful plot is recall@k against k for your retriever compared with BM25, and it will frequently humble a dense-only pipeline on domain text. Then check attribution: ask whether the generated answer is actually entailed by the retrieved chunks, because a correct answer from parametric memory is a retrieval failure that your accuracy metric will hide.


### LLM-07: Chunking Is the Model: A Controlled Study

**Areas.** LLM, NLP, Data Engineering

**Problem.** Hold the embedding model, retriever and generator fixed, and vary only the chunking strategy: fixed token windows at several sizes, sentence windows with overlap, recursive structural splitting, semantic splitting by embedding distance, and layout-aware splitting that respects headings, tables and clauses. Measure end-to-end answer quality and retrieval recall for each, per document type.

**Why it matters.** Chunking is treated as a configuration detail and is often the largest single lever in a RAG system.

**Data.** A deliberately mixed corpus: scanned circulars and tabular annexures from data.gov.in, a textbook in markdown, and a set of legal judgments. Mixed structure is the point, since every strategy wins on some document type.

**Tools.** Python, LlamaIndex or Unstructured.io for parsing, PyMuPDF, Chroma or Qdrant, sentence-transformers, RAGAS, plotly.

**Where to start.** Tables are where every naive chunker fails, and they are usually where the answer lives, so include table-heavy documents on purpose. Semantic chunking is expensive and often loses to a well-tuned recursive splitter, which is a result worth publishing honestly rather than burying. Report cost per thousand documents for each strategy, since ingestion cost is the reason production systems do not use the fanciest method.


### LLM-08: Multilingual RAG Over Code-Mixed Indian Queries

**Areas.** LLM, NLP, Data Science, FDE

**Problem.** Build a retrieval system whose corpus is in English or Hindi but whose queries arrive code-mixed and transliterated, as real Indian users type them. Compare three strategies: translate the query, use a multilingual embedding space directly, and index multilingual translations of the corpus. Measure retrieval quality per language and per transliteration style, and measure the cost of each strategy.

**Why it matters.** Three hundred million Indians will ask their first question to an AI system in Hinglish or Marathi, not in English.

**Data.** IndicCorp v2 and IndicQA for Indic question answering; FLORES-200 for parallel evaluation; a code-mixed query set you collect from volunteers with a documented protocol and consent, which is a legitimate dataset contribution.

**Tools.** Python, LaBSE or multilingual-e5 embeddings, IndicTrans2 for translation, Qdrant, IndicNLP library for transliteration normalisation, Streamlit.

**Where to start.** Transliteration variance is the real adversary: the same Marathi word arrives in five Roman spellings and exact-match retrieval dies instantly. Normalise aggressively and report retrieval quality before and after normalisation, which is usually the biggest single gain in the project. Collect real queries rather than generating them; synthetic code-mixing is too clean and will flatter your system.


### LLM-09: Structured Output Generation with Guaranteed Validity

**Areas.** Generative AI, LLM, LLM Optimization, FDE

**Problem.** Compare approaches to constrained generation that guarantee schema-valid output: prompt-and-retry, function calling, grammar-constrained decoding (GBNF), and finite-state constrained decoding. Measure validity rate, semantic accuracy, tokens consumed, latency and the degradation in answer quality that constraints impose, on a schema complex enough to be realistic.

**Why it matters.** Every enterprise integration needs the model’s output to be valid JSON against a schema, every time, not usually.

**Data.** Build an extraction task over real documents: invoices from CORD or FUNSD, or clinical report extraction from open discharge summaries, with a nested JSON schema containing arrays, enums, optional fields and numeric constraints.

**Tools.** Python, Outlines or Guidance or LM Format Enforcer, llama.cpp GBNF grammars, Pydantic for schema and validation, vLLM structured output, jsonschema.

**Where to start.** Constrained decoding does not improve correctness, it only guarantees form, and distinguishing those two is the point of the project. Measure the quality tax: on some schemas, forcing a rigid field order measurably degrades extraction accuracy, and quantifying that is a genuinely useful finding. Include retry cost in the comparison, because prompt-and-retry looks competitive until you count the tokens of the third attempt.


### LLM-10: Tokenizer Economics for Indian Languages

**Areas.** NLP, LLM Optimization, Data Science

**Problem.** Measure tokenizer fertility across 12 or more Indian languages for the major open and hosted tokenizers, convert it into cost and effective context length per language, then train your own SentencePiece tokenizer on Indic corpora and quantify the improvement. Show the downstream consequence: how much more content fits in a fixed context window, and how fertility correlates with task accuracy.

**Why it matters.** Indian users pay several times more per sentence than English users for identical service; the tokenizer is the tax.

**Data.** IndicCorp v2 for monolingual text across 22 languages, FLORES-200 for parallel sentences, which lets you compare fertility on identical meaning across languages.

**Tools.** Python, Hugging Face tokenizers, SentencePiece, tiktoken, IndicNLP library for script normalisation, pandas and seaborn.

**Where to start.** FLORES is the right instrument because the sentences are translations of each other, so differences in token count are differences in tokenizer treatment and not in content. Separate script effects from morphology: Hindi and Marathi share a script but differ in agglutination, and Malayalam will be the worst case. Convert everything into rupees per million characters, which turns a linguistics observation into an argument a product manager understands.


### LLM-11: Machine Translation Quality Estimation Without References

**Areas.** NLP, ML, Evaluation, FDE

**Problem.** Build a reference-free quality estimation model that predicts the quality of a machine translation into an Indian language, so that low-confidence outputs can be routed to human review. Evaluate correlation with human judgement, and demonstrate the operational payoff: the fraction of errors caught for a given review budget.

**Why it matters.** Nobody can post-edit a million translated pages; the system must say which ones to check.

**Data.** WMT quality estimation shared-task data including Indic pairs, FLORES-200 for parallel evaluation, plus your own small human-annotated set of 300 translations scored by two bilingual raters with agreement reported.

**Tools.** Python, COMET and COMET-Kiwi for reference-free estimation, LaBSE embeddings for a cheap baseline, Transformers for a fine-tuned estimator, scipy for correlation, matplotlib.

**Where to start.** The cheap baseline, cosine similarity between source and translation in a multilingual embedding space, is surprisingly hard to beat and must be included or your result has no floor. Report Spearman correlation with human scores, and then convert it into the review-budget curve, since that is the form in which the finding is actionable. Collect your own human annotations even if small; shared-task scores for Indic pairs are sparse and your own set grounds the whole project.


### LLM-12: Preference Optimisation for a Narrow Assistant

**Areas.** RL, LLM, Generative AI, Evaluation

**Problem.** Collect your own preference data for a narrow assistant task, train a reward model, then align a small language model using DPO and compare against supervised fine-tuning alone and against the base model. Measure win rate with a blind human evaluation and with an automated judge, and report how the two disagree, which is itself the most interesting result.

**Why it matters.** Alignment from preferences is now standard practice, and doing it end to end at small scale teaches more than reading about it.

**Data.** Generate response pairs from a base model for 500–1,000 prompts in your chosen narrow domain, then collect preferences from volunteers under a documented annotation guideline with an agreement check. HH-RLHF and UltraFeedback serve as comparison data.

**Tools.** Python, TRL for DPO and reward modelling, PEFT with LoRA, a 1B–3B base model, Gradio for the annotation interface, scipy for agreement statistics.

**Where to start.** Annotation quality is the ceiling on everything downstream, so write the guideline first and measure inter-annotator agreement before training; agreement below about 0.6 means your preference signal is mostly noise. Automated judges have a documented bias toward longer answers, so control for response length in your comparison or your win rate is measuring verbosity. Check for the standard DPO failure of degenerate lengthening and report length statistics alongside win rate.


### LLM-13: LLMOps: Prompt Versioning, Regression Testing and Rollback

**Areas.** MLOps, LLM, Evaluation, FDE

**Problem.** Build the operational layer around a language model application: versioned prompts, a regression test suite with golden outputs, an evaluation gate in continuous integration, canary deployment and one-command rollback. Demonstrate it by shipping a prompt change that silently breaks a behaviour and showing that the gate catches it before release.

**Why it matters.** Prompt changes ship to production with less testing than a CSS change, and they break more.

**Data.** A task suite you build for your chosen application, with 150–300 cases covering normal inputs, edge cases, adversarial inputs and known past failures. The regression suite is the deliverable artefact.

**Tools.** Python, Promptfoo or DeepEval or LangSmith, Git for prompt versioning, GitHub Actions, an LLM judge with a human-labelled calibration set, FastAPI, Docker.

**Where to start.** Non-determinism makes golden-output testing hard, so test properties and judged quality rather than exact strings, and pin temperature to zero where the model allows it. Calibrate your LLM judge against 100 human labels and report agreement, otherwise the gate is measuring a model’s opinion of a model. The induced-regression demonstration is what proves the system works, so design that experiment early.


### LLM-14: Serving Benchmark: Throughput, Latency and the Cost per Thousand Requests

**Areas.** LLM Optimization, Systems, MLOps, FDE

**Problem.** Benchmark language model serving stacks under realistic load patterns and produce a cost model in rupees per thousand requests. Measure how continuous batching, tensor parallelism, quantization and prefix caching each change the throughput-latency frontier, and identify where each one stops paying.

**Why it matters.** Serving configuration, not model choice, determines whether an AI feature is profitable.

**Data.** Request traces you construct with realistic input and output length distributions, derived from a public conversation dataset such as LMSYS-Chat-1M, plus a bursty arrival process rather than uniform load.

**Tools.** Python, vLLM, SGLang, TGI or llama.cpp server, locust or vegeta for load generation, NVIDIA SMI for utilisation, a single cloud GPU instance with a known hourly price, matplotlib.

**Where to start.** Report the whole latency-throughput frontier, since a single throughput number is meaningless without the latency it was achieved at. Time-to-first-token and inter-token latency are perceived very differently by users and must be reported separately. Bursty arrivals expose queueing behaviour that uniform load hides, and the queueing behaviour is what causes production incidents.


### LLM-15: Auditing a Language Model for Social Bias in the Indian Context

**Areas.** Trustworthy AI, NLP, LLM, Evaluation

**Problem.** Construct an evaluation instrument for social bias along axes relevant to India, such as region, language, gender and occupation stereotypes, and audit several open models with it. Measure bias in generation and in downstream task behaviour, report uncertainty, and then test whether a mitigation such as instruction prefixing or fine-tuning actually reduces it or merely hides it.

**Why it matters.** Western bias benchmarks do not measure the axes that matter in India, and the measurement instruments themselves have to be built.

**Data.** Build a templated probe set in the style of StereoSet and CrowS-Pairs but with Indian context, validated by at least three annotators; IndicSentiment and occupation-association templates for downstream measurement.

**Tools.** Python, Transformers, open models of several sizes and families, scipy for significance testing, fairlearn, Gradio for the annotation interface.

**Where to start.** Instrument construction is most of the work and the most valuable part; a careless template set measures its own artefacts rather than the model. Validate items with multiple annotators and discard those without agreement. Report confidence intervals and compare against a shuffled-label control, because bias scores are noisy and small differences between models are routinely over-interpreted. Handle the material carefully and document the ethical considerations of constructing stereotype probes.


### LLM-16: Running a Language Model Entirely on a Phone

**Areas.** Edge AI, LLM Optimization, LLM, FDE

**Problem.** Deploy a small language model fully on-device for a useful narrow task, and characterise the experience honestly: tokens per second, time to first token, memory headroom, thermal behaviour during sustained generation, and battery cost per interaction. Compare quantization levels and model sizes to find what is actually usable on a mid-range Indian phone.

**Why it matters.** Private, offline language intelligence on a handset changes what is possible where networks are poor.

**Data.** No training data needed for the deployment study; evaluate task quality on a small domain task suite you build, with an on-device versus hosted comparison on the same prompts.

**Tools.** llama.cpp with Android NDK, MLC-LLM or ExecuTorch, GGUF quantized models from 0.5B to 3B, Android Studio, a mid-range test phone, battery historian.

**Where to start.** Thermal throttling is the defining constraint: the first thirty seconds of generation are fast and the next five minutes are not, so measure sustained throughput, not a burst. Memory headroom decides whether the operating system kills your app, and a model that fits on paper often does not survive alongside the rest of the phone. State the quality gap against a hosted model plainly instead of implying parity.


## Research projects

### LLM-17: Hierarchical Vector Retrieval over Heterogeneous Financial Corpora with Temporal Validity Constraints

**Areas.** Retrieval Augmented Generation, Vector Databases

**Problem.** Financial retrieval systems must respect the fact that a document that was true in one quarter may be false in the next, and that using post event information produces look ahead bias that silently invalidates a backtest. Standard vector indexes have no notion of temporal validity, so a nearest neighbour search retrieves the semantically closest chunk regardless of whether it was knowable at the decision time. The open problem is an index structure and query semantics that enforce point in time correctness without discarding the efficiency of approximate nearest neighbour search.

**Where to start.** Explore time partitioned graph indexes with validity interval metadata pushed into the traversal predicate rather than applied as a post filter, since post filtering destroys recall. Analyse the recall and latency cost of predicate pushdown at varying selectivity. Demonstrate the elimination of look ahead bias by comparing backtest results with and without the constraint.


### LLM-18: Clinically Grounded Retrieval Augmented Generation with Verifiable Citation and Contradiction Detection

**Areas.** Retrieval Augmented Generation, Large Language Models

**Problem.** Language models used for clinical decision support generate fluent answers that cite guidelines which either do not contain the claim or have since been superseded. Retrieval augmentation reduces but does not eliminate the problem, because the generator can still produce an assertion not entailed by any retrieved passage. The open problem is a generation architecture in which every clinical assertion is mechanically linked to supporting evidence, contradictions among retrieved sources are surfaced rather than silently resolved, and guideline recency is enforced.

**Where to start.** Investigate sentence level attribution with a natural language inference verifier in the decoding loop, plus explicit modelling of guideline versioning in the retrieval index. Construct an evaluation set containing deliberately contradictory and outdated sources. Report unsupported assertion rate as the primary metric rather than only answer accuracy, and validate with practising clinicians.


### LLM-19: Token Efficient Clinical Summarisation with Guaranteed Preservation of Safety Critical Content

**Areas.** Token Optimisation, Large Language Models

**Problem.** Summarising a long patient record for a handover reduces cognitive load, but an omission of an allergy, an anticoagulant or a recent adverse event can be fatal. Aggressive token reduction improves cost and latency while increasing omission risk, and current summarisation metrics do not measure safety critical omission at all. The open problem is a compression method with a guarantee that a defined class of safety critical facts is preserved, together with a metric that makes omission of such facts visible.

**Where to start.** Investigate a two stage design in which a deterministic extractor guarantees inclusion of a safety critical fact set while a generative model compresses the remainder, with verification that every extracted fact appears in the output. Define a clinician validated safety critical ontology. Report token reduction against safety critical recall, which should be reported at one hundred percent or the method is inadmissible.


### LLM-20: Token Optimised Edge Deployment of Language Model Advisory Agents under Intermittent Connectivity

**Areas.** Token Optimisation, Edge Computing

**Problem.** Advisory agents must operate where connectivity is intermittent and data cost is a real constraint for the user. Sending full context to a remote model on every query is unaffordable, while a purely local small model lacks the required knowledge. The open problem is a partitioning strategy that decides which queries can be resolved locally, what minimal context must be transmitted when escalation is required, and how to maintain conversational coherence across an intermittent link.

**Where to start.** Investigate learned routing between a local model and a remote model with context compression on the uplink, and cached semantic state that survives disconnection. Evaluate under measured rural network traces. Report advisory quality against total bytes and tokens transmitted per resolved query.


### LLM-21: Token Optimised On Vehicle Language Reasoning for Human Machine Interaction at Bounded Latency

**Areas.** Token Optimisation, Embedded Language Models

**Problem.** Natural language interaction with a vehicle must respond within a driver’s attention window and continue to function without connectivity, on automotive grade compute that is far weaker than a data centre accelerator and thermally constrained. The open problem is achieving useful conversational and command capability within a hard token and energy budget, including the case where the request requires reasoning about the current driving context.

**Where to start.** Investigate context aware compression of the driving scene into a compact token representation, hierarchical caching of stable context, and early exit decoding under a latency deadline. Measure latency at high percentiles under thermal throttling on real automotive hardware. Report task completion against energy and token cost.


### LLM-22: Token Efficient Multimodal Quality Reporting from Line Sensors and Inspection Imagery

**Areas.** Token Optimisation, Multimodal Systems

**Problem.** Automated shift reports that combine sensor trends and inspection imagery are valuable, but generating them for every line and every shift with full multimodal context is expensive enough that plants abandon the practice. The open problem is producing reports of unchanged decision usefulness at a small fraction of the token and image processing cost, with the reduction validated against the decisions engineers actually take from the report.

**Where to start.** Investigate change driven reporting in which only deviations from the established process state consume generation budget, with visual evidence selected by informativeness rather than recency. Validate by measuring whether engineers reach the same decisions from compressed and full reports. Report cost per shift against decision agreement.


### LLM-23: Token Efficient Personalisation at Web Scale under Per Session Cost Constraints

**Areas.** Token Optimisation, Recommender Systems

**Problem.** Language model driven personalisation improves engagement but multiplies serving cost by orders of magnitude relative to conventional recommenders, and at retail traffic volumes the cost per session determines whether the system can exist at all. The open problem is achieving the quality benefit of generative personalisation for the small fraction of sessions where it changes the outcome, identified before the expensive computation is performed.

**Where to start.** Investigate uplift estimation to predict which sessions benefit from generative treatment, combined with aggressive caching of user state representations and reuse across sessions. Evaluate with an online experiment measuring incremental revenue against incremental serving cost. Report the cost quality frontier and the break even operating point.


### LLM-24: Retrieval Augmented Tutoring in Multilingual and Low Resource Educational Contexts with Curriculum Fidelity

**Areas.** Retrieval Augmented Generation, Educational Technology

**Problem.** Tutoring systems built on language models must remain aligned to a specific curriculum, examination board and language of instruction, since content that is correct but outside the syllabus wastes limited learner time and undermines teacher trust. Retrieval quality in regional languages is weak and curriculum documents are unstructured. The open problem is tutoring generation with verified curriculum alignment across languages with scarce resources, and pedagogically appropriate rather than merely correct responses.

**Where to start.** Investigate curriculum structured retrieval with alignment verification before response generation, and pedagogical strategies such as withholding the answer, encoded as generation constraints. Evaluate with practising teachers and with learning outcome measures in a field trial. Report curriculum alignment and pedagogical appropriateness separately from factual correctness.
