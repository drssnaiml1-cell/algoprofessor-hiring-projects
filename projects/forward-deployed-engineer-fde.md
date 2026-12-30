# Forward Deployed Engineer (FDE)

Systems that work inside a real organisation.

[Back to all roles and how to apply](../README.md)

## Build projects

### FDE-01: Speech-to-Speech Translation for Indian Classroom Content

**Areas.** Generative AI, NLP, DL, FDE

**Problem.** Build a pipeline that takes a recorded lecture in English and produces the same lecture in an Indian language with natural prosody, preserving technical terminology and speaker timing. Compare a cascaded pipeline (ASR, machine translation, TTS) against a direct speech-to-speech approach on quality, latency and terminology preservation, and handle the terminology problem explicitly with a glossary.

**Why it matters.** India’s education content is overwhelmingly English and its learners are overwhelmingly not.

**Data.** AI4Bharat NPTEL lecture data for in-domain audio; IndicVoices (gated) and Common Voice for speech; IndicTrans2 and Indic Parler-TTS as components.

**Tools.** Python, Whisper or IndicConformer for ASR, IndicTrans2, Indic Parler-TTS or AI4Bharat TTS, pydub and ffmpeg for alignment, BLEU and chrF for translation, UTMOS or a small MOS study for speech quality.

**Where to start.** Technical terms are where cascaded pipelines embarrass themselves: “gradient descent” becomes something unrecognisable. Build a protected glossary and force it through translation, then measure term accuracy separately from BLEU, because BLEU will not notice. Timing matters for classroom use, so measure drift between the original and dubbed track and state whether your output is actually usable over a 40-minute lecture.


### FDE-02: Open-Vocabulary Detection Without Retraining

**Areas.** CV, DL, Generative AI, FDE

**Problem.** Build a detection system that finds novel object categories specified in natural language at inference time, using an open-vocabulary detector, and evaluate honestly against a small supervised detector trained on 50, 200 and 1,000 annotated images of the same classes. Find the annotation budget at which supervised training overtakes zero-shot, which is the number a real deployment needs.

**Why it matters.** Every factory, warehouse and campus wants to detect its own objects and none of them want to annotate 10,000 images.

**Data.** LVIS for long-tail vocabulary evaluation; a self-collected campus or workshop dataset of 300–600 images annotated by you with documented guidelines and an inter-annotator agreement check on a 50-image overlap.

**Tools.** Python, GroundingDINO or OWLv2 or YOLO-World, Ultralytics for the supervised baseline, CVAT or Label Studio for annotation, pycocotools for mAP, OpenCV.

**Where to start.** Prompt sensitivity will dominate your zero-shot results: “a bolt” and “a hex bolt on a workbench” give different detections, so sweep prompt phrasing and report the variance rather than cherry-picking. The annotation crossover point is the headline, and it typically arrives sooner than people expect for narrow industrial classes. Do the inter-annotator check; it sets a ceiling on any mAP you can claim.


### FDE-03: Document Intelligence for Indian Handwritten and Mixed-Script Forms

**Areas.** CV, DL, NLP, FDE

**Problem.** Build an end-to-end extraction pipeline for photographed Indian forms containing printed and handwritten fields in at least two scripts, producing structured output with per-field confidence. Evaluate per-field accuracy, not document accuracy, and report performance separately for printed, handwritten and Devanagari fields.

**Why it matters.** Indian records are handwritten, multi-script and photographed on phones; no global OCR stack handles that well.

**Data.** FUNSD and CORD for layout; IIIT Indic handwriting collections and IAM for handwriting; a self-collected set of 200 filled forms photographed under varied lighting, with the template designed by you to avoid personal data.

**Tools.** Python, PaddleOCR or docTR, LayoutLMv3 or Donut for layout-aware extraction, a vision-language model as a comparison arm, OpenCV for dewarping and perspective correction, Levenshtein-based field metrics.

**Where to start.** Preprocessing earns more accuracy here than model choice: perspective correction, shadow removal and binarisation on a phone photograph often matter more than swapping the recogniser, so ablate preprocessing explicitly. Design your own blank form and fill it with synthetic persona data so you never handle real personal information. Report confidence calibration, because downstream human review is routed by confidence and a badly calibrated score makes the whole system useless.


### FDE-04: Clinical Note Structuring with Verifiable Extraction

**Areas.** NLP, LLM, Trustworthy AI, Data Science

**Problem.** Extract structured fields from free-text discharge summaries, such as diagnoses, medications with dose and frequency, procedures and follow-up instructions, where every extracted value must be traceable to a character span in the source. Measure per-field precision and recall, and measure hallucination rate, defined as extracted values with no supporting span.

**Why it matters.** Clinical text is the richest and least usable data in any hospital system.

**Data.** MIMIC-IV-Note (credentialed access, requires CITI training) or the de-identified n2c2 clinical NLP challenge sets. If access is not obtained in time, use synthetic discharge summaries generated from a template plus a public drug vocabulary, and state the substitution clearly.

**Tools.** Python, spaCy and medspaCy, scispaCy or BioClinicalBERT, an LLM with constrained output as a comparison arm, RxNorm or the Indian national formulary for drug normalisation, rapidfuzz.

**Where to start.** Span-grounding is the entire discipline of this project: require the model to return offsets and reject any value whose offset does not contain it. Dose extraction is where errors become dangerous and where rule-based extraction still beats neural models, so include a rule baseline and be prepared for it to win. Report per-field numbers, since an average over fields hides that medications are extracted at 70 per cent while diagnoses reach 95.


### FDE-05: On-Device Plant Disease Diagnosis for Low-End Phones

**Areas.** CV, Edge AI, DL, FDE

**Problem.** Build a plant disease classifier that runs offline on a low-end Android phone within a stated size and latency budget, and confront the field-reality gap: models trained on clean laboratory leaf images collapse on photographs taken in a field. Measure the drop, then close it with domain augmentation, field data collection, or an explicit out-of-distribution rejection path.

**Why it matters.** The farmer who needs this most has a four-thousand-rupee phone and no reliable network.

**Data.** PlantVillage for training, PlantDoc or field imagery for realistic testing; 200–400 field photographs you collect locally with crop and condition recorded.

**Tools.** Python, PyTorch with MobileNetV3 or EfficientNet-Lite, quantization-aware training, TensorFlow Lite or ExecuTorch, Android Studio, a real low-end device for measurement.

**Where to start.** The PlantVillage-to-field drop is the project; report both numbers side by side and resist the temptation to publish only the clean one. An out-of-distribution rejection path, where the app says it does not know rather than guessing, is worth more to a farmer than two points of accuracy, so build and measure it. Report actual on-device latency and model size on a real phone, not desktop estimates.


### FDE-06: Financial Document Intelligence Over Regulatory Filings

**Areas.** NLP, CV, LLM, Data Engineering

**Problem.** Build a system that extracts structured financial facts from Indian regulatory filings and annual reports, including values locked in tables and footnotes, and verifies internal consistency such as whether the extracted statements balance. Report per-field accuracy against a hand-built gold set and measure how often the consistency check catches an extraction error.

**Why it matters.** Every analyst in the country reads the same filings by hand, and the extraction layer underneath is still unsolved.

**Data.** Annual reports and filings from BSE and NSE corporate filings, SEC EDGAR for comparison with a structured XBRL ground truth, and FinQA or TAT-QA for table reasoning benchmarks.

**Tools.** Python, PyMuPDF and Camelot or pdfplumber for table extraction, LayoutLMv3 or a vision-language model, a constrained-output LLM, XBRL parsing for EDGAR comparison, pandas.

**Where to start.** Tables in Indian annual reports are a parsing nightmare of merged cells, footnote markers and multi-year columns, and this is where the project lives or dies, so start there. The internal consistency check is the cleverest part available to you: assets equal liabilities plus equity is a free label that catches extraction errors without any annotation. EDGAR’s XBRL gives you a large automatically labelled set for pretraining and calibration, which no Indian source provides.


### FDE-07: From Vague Request to Measurable Specification

**Areas.** FDE, Data Science, Systems

**Problem.** Take a deliberately vague stakeholder request, elicit requirements through structured interviews with a real stakeholder, and convert it into a measurable specification with success metrics, explicit non-goals, a data inventory and a risk register. Then build the smallest system that satisfies the specification, and show, with the stakeholder’s feedback, how the specification changed as evidence arrived.

**Why it matters.** The first and most valuable skill of a forward deployed engineer is converting what a client says into something that can be measured.

**Data.** The data belongs to the problem you choose. Pick a genuine stakeholder: a public office, a local business or a non-profit, with their written consent to participate and to be named or anonymised as they prefer.

**Tools.** Whatever the problem demands; the methodological tooling is structured interviews, a requirements document, a risk register, a measurement plan, and a lightweight prototype in Streamlit or FastAPI.

**Where to start.** The interview is the deliverable’s foundation, so prepare questions that elicit the decision being made rather than the feature being requested; stakeholders ask for dashboards when they need a decision rule. Record the specification’s version history, since the change log between v1 and v3 is the real evidence of learning. Deliver something that the stakeholder uses at least once, because an unused prototype has not tested the specification.


### FDE-08: Deploying Into a System You Do Not Control

**Areas.** FDE, Systems, Data Engineering, Agentic AI

**Problem.** Build an AI capability that integrates with a system you cannot modify, such as an ERP, a shared spreadsheet workflow, an email inbox or a web portal, and solve the integration constraints: authentication, rate limits, data egress rules, audit logging and graceful failure. Document the architecture decisions forced by constraints rather than chosen freely.

**Why it matters.** Enterprise reality is a legacy system with no API, an administrator who will not grant access, and a security review.

**Data.** Use a realistic stand-in you set up: an open-source ERP such as ERPNext, a Moodle instance, or an IMAP mailbox, populated with synthetic data. Treat it as an immovable third-party system and do not modify it.

**Tools.** Python, FastAPI, the target system’s APIs or Playwright where none exists, Celery or a task queue for retries and rate limiting, structured logging, Docker, Postgres.

**Where to start.** Design for the failure path first: what happens when the legacy system is down, slow, or returns something unexpected, since in enterprise deployment this is most of the engineering. Idempotency is essential because you will retry, and retrying a non-idempotent write creates duplicate records that someone has to clean up by hand. Keep an audit log of every action the system took on the external system, as this is the first thing a security review asks for.


### FDE-09: Human-in-the-Loop Workflow with a Measured Handover

**Areas.** FDE, Trustworthy AI, ML, Systems

**Problem.** Build a workflow where an AI system drafts and a human reviews, then measure the whole system rather than the model: throughput, end-to-end accuracy, reviewer time per item, and the automation rate achievable at a target quality. Design the confidence threshold that routes items to review, and measure the harm of over-trust, where reviewers approve wrong outputs because the machine looked confident.

**Why it matters.** Most valuable enterprise AI is not autonomy; it is a human doing twice the work with the machine’s help.

**Data.** A task with real review burden: document classification, invoice coding, support ticket triage or content moderation, using an open dataset plus a review interface you build and test with volunteers acting as reviewers under timed conditions.

**Tools.** Python, FastAPI with a React or Streamlit review interface, a calibrated model with confidence output, Postgres for the audit trail, pandas for the time-and-motion analysis.

**Where to start.** Automation rate at a target quality is the business metric and it is what justifies the project, so make it the headline. Automation bias is real and measurable: seed a small number of deliberately wrong high-confidence outputs and count how many reviewers approve them, which is both an excellent experiment and a sobering one. Measure reviewer time directly, since the entire value proposition is time saved and it is routinely assumed rather than measured.


### FDE-10: Total Cost of Ownership for an AI Feature

**Areas.** FDE, LLM Optimization, MLOps, Data Science

**Problem.** Build the same capability three ways, as a hosted API integration, as a self-hosted open model, and as a small fine-tuned task-specific model, then construct a complete cost model: inference, infrastructure, engineering effort, monitoring and the cost of errors. Find the request volume at which each option becomes cheapest, and state the assumptions that could overturn the conclusion.

**Why it matters.** The decision to build or buy is made on cost over three years, and engineers are rarely able to produce the number.

**Data.** A single well-defined task with measurable quality, such as classification, extraction or summarisation over an open dataset, so that the three implementations can be compared on identical quality terms.

**Tools.** Python, a hosted API, vLLM or Ollama for self-hosting, PEFT for the fine-tuned variant, cloud pricing calculators, a spreadsheet or notebook model of costs, matplotlib.

**Where to start.** Quality must be held approximately equal across the three options or the comparison is meaningless; state the quality band you are comparing within. Engineering and maintenance effort dominates at low volume and is the cost that spreadsheets always omit, so estimate it from your own measured hours. Present the break-even volume as a curve with a sensitivity analysis, because the decision is a function of volume, not an opinion about technology.


### FDE-11: Shipping to Real Users: A Measured Pilot

**Areas.** FDE, Systems, Data Science, MLOps

**Problem.** Take any system you have built and run a genuine pilot with real users over at least three weeks. Instrument it, define success before launch, collect usage and outcome data, run a structured feedback cycle, and report what the users actually did as opposed to what the team expected. Include the failures, the support burden and the features nobody used.

**Why it matters.** Every AI system is theory until someone who did not build it depends on it.

**Data.** Usage telemetry you collect with informed consent, task outcome data, and structured user feedback. The pilot design, consent process and analysis plan must be written before launch and committed to the repository.

**Tools.** Whatever the system requires, plus PostHog or a simple event logging table, a feedback mechanism in the product, a status page or support channel, and pandas for the analysis.

**Where to start.** Define success before launch and commit it to the repository with a timestamp, or the analysis will drift toward whatever the data happens to show. Instrument the funnel, since the most common finding is that users abandon at a step the team never considered difficult. Report the support burden in hours, because an AI feature that generates two hours of support per day is a net loss however impressive the model is, and that insight is the most professionally valuable lesson this project offers.


## Research projects

### FDE-12: Retrieval Augmented Driving Scene Understanding with Verified Grounding for Incident Analysis

**Areas.** Retrieval Augmented Generation, Vision Language Models

**Problem.** Post incident analysis and regulatory reporting require a defensible narrative of what a vehicle perceived and why it acted, but vision language models produce plausible narratives that are not grounded in the actual internal state of the system. The open problem is a narrative generation architecture in which every statement is verifiably grounded in recorded sensor evidence and internal decision variables, suitable for use in a legal or regulatory proceeding.

**Where to start.** Explore grounding through retrieval over a structured record of perception outputs and planner state, with mechanical verification that each generated claim corresponds to a retrievable record. Construct an evaluation with deliberately misleading scenes. Report ungrounded assertion rate as the primary metric.


### FDE-13: Computer Vision for Public Infrastructure Assessment with Municipal Budget Aware Prioritisation

**Areas.** Computer Vision, Civic Systems

**Problem.** Municipalities need to know the condition of roads, drains and public assets, and vehicle mounted or crowd sourced imagery makes assessment feasible, but current systems output defect detections rather than a prioritised programme constrained by an actual budget and by equity across neighbourhoods. The open problem is a pipeline connecting condition assessment to a defensible prioritisation that accounts for deterioration dynamics, cost and distributional equity across communities.

**Where to start.** Investigate condition assessment with uncertainty feeding a constrained prioritisation model that includes an explicit equity term, evaluated against expert engineer prioritisation and against realised deterioration. Analyse whose neighbourhoods gain and lose under each objective. Deploy in partnership with a municipal body if possible.
