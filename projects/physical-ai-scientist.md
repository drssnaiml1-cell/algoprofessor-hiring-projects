# Physical AI Scientist

Robotics, edge devices, vehicles and control.

[Back to all roles and how to apply](../README.md)

## Build projects

### PHY-01: 3D Scene Reconstruction from a Phone Walkthrough

**Areas.** CV, DL, Physical AI

**Problem.** Reconstruct a navigable 3D representation of an indoor space from a single handheld phone video using neural radiance fields or 3D Gaussian splatting, then extract a measurable artefact such as room dimensions, floor area or object inventory. Evaluate reconstruction quality against tape-measure ground truth, and characterise how capture protocol (speed, loop closure, lighting, texture) affects error.

**Why it matters.** Spatial capture from consumer phones is becoming the input layer for construction, insurance and retail.

**Data.** Self-captured video of three or four rooms with manually measured ground-truth dimensions; ScanNet or Matterport3D for pretraining comparison and for sanity-checking your pipeline.

**Tools.** Python, COLMAP for structure from motion, Nerfstudio or gsplat for 3D Gaussian splatting, Open3D for mesh and measurement extraction, a phone camera, Colab GPU.

**Where to start.** Capture protocol dominates everything; a badly captured scene cannot be rescued by any method, so your controlled capture experiments are the real science here. Measure metric accuracy, in centimetres against tape, rather than reporting PSNR, because PSNR tells a client nothing. Textureless walls break structure from motion, which is exactly the common indoor case, so document that failure rather than avoiding it.


### PHY-02: Traffic Signal Control That Survives a Reality Check

**Areas.** RL, DL, Systems, Physical AI

**Problem.** Train a reinforcement learning controller for a network of traffic signals in a microsimulator and then stress it: sensor noise, a failed detector, an unseen demand pattern, and a mismatch between the simulator’s assumptions and reality. Compare against fixed-time and actuated control, and report whether the learned advantage survives each perturbation.

**Why it matters.** Urban congestion is a trillion-rupee problem and signal timing is the cheapest lever available to a city.

**Data.** SUMO with the sumo-rl environment; real network geometry from OpenStreetMap for an Indian junction cluster; demand profiles calibrated against any available city traffic study.

**Tools.** Python, SUMO and TraCI, sumo-rl, Stable-Baselines3 or CleanRL, PettingZoo for the multi-agent setting, pandas, matplotlib.

**Where to start.** Everyone trains a controller that beats fixed-time in the simulator it was trained in; almost nobody tests the perturbations, which is why this project is worth doing. Mixed traffic with two-wheelers and lane indiscipline breaks the standard car-following assumptions of the simulator, and acknowledging that limitation honestly is part of the work. Report queue length and worst-case waiting time, not only average delay, because a policy that starves a side road looks excellent on the average.


### PHY-03: Livestock and Yield Monitoring from Low-Cost Sensors

**Areas.** Edge AI, CV, Data Engineering, Physical AI

**Problem.** Build a monitoring system from inexpensive sensors, such as a camera for livestock counting and body condition, or environmental sensors for a storage or dairy chain, that produces a verifiable record. Evaluate counting or estimation accuracy against manual ground truth, quantify sensor failure and drift, and handle the realistic case of intermittent connectivity.

**Why it matters.** Rural asset financing needs verification, and verification needs cheap sensing rather than expensive surveys.

**Data.** Self-collected imagery or sensor logs with manual ground truth, plus LILA BC camera-trap collections or open livestock datasets for pretraining. The collection protocol and the ground-truth process are part of what we review.

**Tools.** Python, YOLO or a counting-by-density model, ESP32 or Raspberry Pi with DHT and MQ sensors, MQTT, SQLite with a store-and-forward sync layer, Grafana.

**Where to start.** Intermittent connectivity is a design requirement, not an inconvenience: build store-and-forward from the start and test it by physically disconnecting the device. Sensor drift over weeks is real and will show up in your logs if you run long enough, so run long enough. Ground truth is laborious and non-negotiable; count by hand, record who counted, and report the agreement between two human counts as your accuracy ceiling.


### PHY-04: Crossing the Simulation-to-Reality Gap

**Areas.** Physical AI, RL, Systems, DL

**Problem.** Train a control policy in simulation and transfer it to a physical system, measuring the performance gap and then closing it with domain randomisation, system identification or a small amount of real-world fine-tuning. Quantify how much each technique contributes, and characterise what specifically differs between your simulator and your hardware.

**Why it matters.** Robotics learning is cheap in simulation and expensive in reality, and the gap between them is where the field actually lives.

**Data.** Simulation in MuJoCo, PyBullet or Isaac Gym; physical target a low-cost robot arm, a differential-drive rover or an inverted pendulum built from a servo kit. If no hardware is available, substitute a second simulator with different physics parameters as the reality proxy and state the substitution.

**Tools.** Python, Gymnasium, MuJoCo or PyBullet, Stable-Baselines3, ROS 2 for the hardware interface, an Arduino or ESP32 for low-level control, a camera for state estimation.

**Where to start.** Measure the gap before attempting to close it, with the same policy and the same metric in both settings; most projects skip this and lose their own result. Domain randomisation over the wrong parameters achieves nothing, so identify which physical parameters your policy is actually sensitive to by ablation, then randomise those. Latency between the control loop and the hardware is an underestimated source of the gap and is worth measuring directly.


### PHY-05: Visual Language Navigation in an Indoor Environment

**Areas.** Physical AI, CV, LLM, RL

**Problem.** Build an agent that follows a natural language instruction to navigate an indoor environment using visual observation, and evaluate it on instructions of increasing complexity, from single landmarks to multi-step routes with spatial relations. Analyse failure modes by instruction type rather than reporting a single success rate.

**Why it matters.** Instructing a machine in words to go somewhere is the natural interface for every service robot.

**Data.** R2R and RxR in the Matterport3D simulator, or Habitat with HM3D scenes; optionally a small real deployment on a wheeled robot in a building corridor with hand-written instructions.

**Tools.** Python, Habitat-Sim or Matterport3D simulator, a vision-language model for grounding, PyTorch, ROS 2 if deploying physically, matplotlib for trajectory plots.

**Where to start.** Break results down by instruction type: landmark reference, ordinal instruction, spatial relation and negation, because the aggregate success rate hides that the agent handles one class well and another not at all. Success weighted by path length matters more than raw success, since an agent that wanders into the right room is not navigating. Plot failed trajectories; the pattern in them is where your analysis comes from.


### PHY-06: Predictive Maintenance from Vibration and Acoustic Signatures

**Areas.** Physical AI, Time Series, ML, Edge AI

**Problem.** Build a fault detection and remaining-useful-life model from vibration or acoustic signals on rotating machinery, and confront the realistic difficulty that failures are rare and most available data is healthy. Compare supervised, semi-supervised and purely unsupervised anomaly detection, and evaluate with a lead-time metric that reflects whether maintenance could actually have been scheduled.

**Why it matters.** Unplanned downtime is the largest controllable cost in manufacturing, and the sensors needed are cheap.

**Data.** NASA bearing and turbofan degradation datasets, AI4I 2020, MIMII machine sound, or your own recordings from a motor or fan with induced imbalance.

**Tools.** Python, scipy and librosa for spectral features, PyOD, scikit-learn, a 1D CNN or autoencoder in PyTorch, an accelerometer or microphone with an ESP32 for the self-collected variant.

**Where to start.** Spectral feature engineering, envelope analysis and order tracking still outperform deep models on small bearing datasets, so build the classical pipeline as your baseline and be ready to report that it wins. Remaining-useful-life is only meaningful with a stated maintenance lead time; evaluate against that threshold rather than against regression error. Inducing a fault yourself, by adding mass to a fan blade, produces a tiny but genuinely real dataset that is worth more than another public benchmark.


### PHY-07: Multi-Robot Coordination Under Communication Limits

**Areas.** Physical AI, RL, Systems, Agentic AI

**Problem.** Build a coordination system for several agents performing a shared task, such as area coverage, search or transport, and study how performance degrades as communication is restricted by range, bandwidth, latency and packet loss. Compare centralised planning, decentralised auction-based allocation and a learned multi-agent policy.

**Why it matters.** Warehouses, farms and inspection fleets all need many cheap machines to cooperate without a perfect network.

**Data.** Simulation in PettingZoo or ROS 2 with Gazebo; optionally two or three small differential-drive robots or ESP32 rovers for a physical demonstration of the same protocol.

**Tools.** Python, PettingZoo, ROS 2 with multi-robot namespaces, Gazebo, Stable-Baselines3 or a MARL library, a network emulator such as tc netem for degraded links.

**Where to start.** Communication degradation is the independent variable and must be swept rather than assumed ideal; a centralised planner is optimal with a perfect network and worthless without one, and finding the crossover is the result. Auction-based allocation is a strong, interpretable classical baseline that learned methods often fail to beat at this scale. Measure fairness of workload across agents as well as total task time, since a fast but unbalanced plan drains one robot’s battery first.


### PHY-08: Assistive Perception for Independent Mobility

**Areas.** CV, Edge AI, DL, FDE

**Problem.** Build a wearable or phone-based assistive perception system for a specific task faced by a visually impaired user, such as detecting obstacles at head height, identifying a bus number, reading a signboard, or finding a doorway. Evaluate under Indian street conditions, and design the feedback channel, audio or haptic, as carefully as the perception, since that is where such systems usually fail their users.

**Why it matters.** Accessibility technology is a genuine market and a genuine good, and Indian streetscapes are nothing like the data these systems are trained on.

**Data.** Self-collected street imagery and video with documented conditions, Mapillary Vistas for street-level pretraining, Open Images for object classes, and an Indian signage set you collect for the text variant.

**Tools.** Python, a lightweight detector such as YOLO-nano or MobileNet-SSD, PaddleOCR for signage, TensorFlow Lite or ExecuTorch on Android, text-to-speech, a vibration motor with ESP32 for the haptic variant.

**Where to start.** Latency and false negatives are the safety-critical quantities; a missed obstacle is a fall, so set your operating point accordingly and justify it. Design the feedback channel with input from someone who would use it, because continuous audio narration is overwhelming and useless in practice while a sparse, well-timed cue is valuable. Measure on real streets with the lighting, crowding and surface irregularity actually present, and treat consent and privacy of bystanders seriously in the README.


### PHY-09: Keyword Spotting Under a Hundred Kilobytes

**Areas.** Edge AI, DL, LLM Optimization, Physical AI

**Problem.** Build an always-on keyword spotter for a custom wake word in an Indian language that runs on a microcontroller within a hard budget of roughly 100 KB of flash and 50 KB of RAM. Report accuracy, false accepts per hour of continuous background audio, latency and measured current draw, and show the full compression path from the floating-point model to the deployed one.

**Why it matters.** Always-on voice triggers must run on a microcontroller at milliwatts, which is a different engineering discipline from cloud AI.

**Data.** Google Speech Commands for the method, plus 500–1,000 utterances of your custom wake word recorded by at least 15 consented speakers, with background noise recorded in the actual deployment environment.

**Tools.** Python, TensorFlow Lite for Microcontrollers or Edge Impulse, a depthwise-separable CNN, quantization-aware training to INT8, Arduino Nano 33 BLE Sense or ESP32-S3, a multimeter or power profiler for current measurement.

**Where to start.** False accepts per hour on real background audio, not accuracy on a test set, is the metric that determines whether the device is tolerable to live with; collect hours of genuine ambient recording to measure it. Negative data, speech that is not the wake word, matters more than positive data beyond a few hundred samples. Measure current draw on the real board; estimated figures are routinely wrong by a factor of several.


### PHY-10: Neural Architecture Search Under Hardware Constraints

**Areas.** Edge AI, DL, LLM Optimization, ML

**Problem.** Search for a model architecture that maximises accuracy subject to measured hardware constraints on latency, memory and energy, using hardware-in-the-loop measurement rather than proxy metrics such as parameter count or FLOPs. Show how the resulting Pareto front differs from the one a proxy metric would have produced, which is the point of the project.

**Why it matters.** The right model for a device is not a scaled-down version of the cloud model; it is a different architecture.

**Data.** Any compact vision or audio task: CIFAR-10, Speech Commands, or MLPerf Tiny benchmark tasks which come with reference hardware targets.

**Tools.** Python, PyTorch, a simple evolutionary or random search over a constrained space, ONNX and TFLite export, a target device (Raspberry Pi, ESP32 or an Android phone), automated measurement harness.

**Where to start.** FLOPs correlate poorly with latency on real hardware because memory movement and operator support dominate, and demonstrating that divergence on your own device is the cleanest result available. Keep the search space small and the measurement loop automated; a hundred honestly measured candidates beat ten thousand estimated ones. Report the search’s own compute cost, since a search that costs more than hand-designing three models is not a contribution.


### PHY-11: Federated Learning on Actual Phones

**Areas.** Edge AI, ML, Trustworthy AI, Systems

**Problem.** Implement on-device training or fine-tuning on real mobile phones for a personalisation task, such as adapting a keyboard model or a gesture classifier to an individual user. Measure the practical constraints that simulations ignore: battery drain, thermal throttling, training time on a mid-range device, and the accuracy gain personalisation actually delivers per user.

**Why it matters.** On-device personalisation is how consumer AI improves without harvesting personal data.

**Data.** A task with genuine per-user variation: typing or swipe patterns collected from volunteers with consent, accelerometer gesture data, or a personalised keyword set. Per-user data heterogeneity is the point.

**Tools.** Python and Kotlin, TensorFlow Lite on-device training or ExecuTorch, Flower for the federated layer, Android Studio, battery and thermal profiling via Android’s own tooling.

**Where to start.** On-device training is dominated by constraints that never appear in a simulator: the phone throttles, the user closes the app, the battery is at 20 per cent. Build the scheduler that waits for charging and idle, since that is the realistic deployment pattern. Report per-user gains with their spread, because personalisation that helps the average user and harms a quarter of them is not a success.


### PHY-12: Low-Power Environmental Sensing Network

**Areas.** Edge AI, Data Engineering, Data Science, Sustainability

**Problem.** Build a low-cost sensor node and calibrate it against a reference-grade instrument, producing a corrected reading with a stated uncertainty. Address the hard parts: sensor drift over weeks, cross-sensitivity to temperature and humidity, and node-to-node variation, then build the ingestion and visualisation layer for a small network.

**Why it matters.** Air quality, water and noise monitoring in Indian cities is sparse because reference instruments are expensive.

**Data.** OpenAQ and CPCB reference station readings for colocation calibration; your own node logs collected over at least four weeks, which is the minimum to see drift.

**Tools.** ESP32 with PMS5003, MQ-series, BME280 or SDS011 sensors, MQTT, InfluxDB or TimescaleDB, Grafana, Python with scikit-learn for the calibration model, 3D-printed or improvised enclosure.

**Where to start.** Colocation with a reference instrument is what separates a science project from a toy; arrange access early, since it determines whether this project has a result. Humidity cross-sensitivity on low-cost particulate sensors is large and systematic, and correcting for it is the main modelling contribution. Run for weeks, not days: drift is the finding, and it is invisible in a 48-hour deployment.


### PHY-13: Building Energy Optimisation with Safe Control

**Areas.** RL, Sustainability, Systems, Physical AI

**Problem.** Develop a control policy for building heating, cooling or ventilation that reduces energy use while respecting comfort constraints as hard limits rather than soft penalties. Use a simulator, compare rule-based control, model predictive control and reinforcement learning, and report energy saved, comfort violations and the sample efficiency of each approach.

**Why it matters.** Buildings consume a large share of electricity and their control systems are mostly thermostats from the previous century.

**Data.** Sinergym or CityLearn building simulation environments with EnergyPlus; ASHRAE building data for model calibration to realistic Indian climate zones.

**Tools.** Python, Sinergym or CityLearn, EnergyPlus, Stable-Baselines3, do-mpc or cvxpy for model predictive control, pandas, matplotlib.

**Where to start.** Comfort constraints must be hard, because a policy that saves 30 per cent of energy by letting a room reach 33 degrees is not a solution and a soft penalty will let it happen. Model predictive control with a decent thermal model is a strong, interpretable and sample-efficient baseline that reinforcement learning often fails to beat within any realistic training budget. Report sample efficiency honestly: a policy needing ten simulated years is not deployable in a building that cannot be experimented on.


## Research projects

### PHY-14: Ultra Low Power On Device Vision for Autonomous Weeding with Energy Constrained Inference

**Areas.** Edge Deep Learning, Model Compression

**Problem.** Autonomous weeding platforms must classify and act on plants at vehicle speed using battery power, in variable outdoor illumination and with soil occlusion. Accuracy sufficient for selective herbicide application requires model capacity that exceeds the energy budget, and standard compression degrades exactly the fine grained discrimination between crop and morphologically similar weed. The open problem is a compression and scheduling method that preserves fine grained discrimination while meeting a hard joules per hectare budget.

**Where to start.** Consider input adaptive computation in which easy scenes exit early and difficult scenes receive more capacity, combined with quantisation aware training that protects the discriminative subspace. Measure energy on the actual embedded hardware rather than estimating from operation counts. Report herbicide volume reduction as the operational outcome.


### PHY-15: Continual Personalisation of Ambient Activity Recognition without Cloud Retraining or Catastrophic Forgetting

**Areas.** Deep Learning, On Device Learning

**Problem.** Activity recognition in the home degrades as residents change habits, furniture moves and new devices are installed, yet retraining in the cloud requires exporting intimate sensor data and on device retraining is limited by memory and energy. Naive on device updates cause catastrophic forgetting of activities that occur rarely but matter most, such as a fall. The open problem is on device continual adaptation with a guarantee that rare safety relevant classes are not degraded by adaptation to common classes.

**Where to start.** Explore memory bounded continual learning with class conditional replay of compressed exemplars and a protection mechanism for designated safety classes. Evaluate over a multi month deployment with genuine environmental change rather than simulated drift. Report retention of safety class recall as the primary constraint.


### PHY-16: Latency Aware Hierarchical Reinforcement Learning for Whole Building Thermal Comfort and Energy Cost

**Areas.** Reinforcement Learning, Control

**Problem.** Building control agents that optimise energy cost frequently produce comfort violations that occupants resolve by overriding the system, which destroys the learned policy’s assumptions. The physical system has slow thermal dynamics while occupant behaviour and price signals change quickly, creating a multi timescale control problem that flat agents handle poorly. The open problem is a hierarchical controller that respects thermal inertia at the slow layer and occupant response at the fast layer, with an explicit model of override behaviour as part of the environment.

**Where to start.** Consider a hierarchical agent with a model based slow layer trained on building physics and a model free fast layer, treating occupant override as a costly signal that the policy must learn to avoid. Validate on a calibrated building simulator and then on a real building over a heating or cooling season. Report override frequency alongside energy savings.


### PHY-17: On Device Vision for Elderly Fall and Anomaly Detection with Provable Non Retention of Identifiable Imagery

**Areas.** Computer Vision, Privacy Engineering

**Problem.** Camera based monitoring is the most reliable modality for detecting falls and behavioural anomalies among elderly residents, and it is the modality households most often refuse because of privacy. Architectural claims that images never leave the device are unverifiable to the user. The open problem is a sensing and processing design in which identifiable imagery provably does not persist or leave the device, verified by construction and by external audit, while retaining detection sensitivity for rare critical events.

**Where to start.** Investigate early irreversible transformation at the sensor or first processing stage, with the reconstruction difficulty quantified through inversion attacks, and a hardware attested processing path. Evaluate fall detection sensitivity at low false alarm rates on realistic multi day recordings. Involve prospective users in assessing whether the guarantee is understandable and acceptable.


### PHY-18: Long Tail Rare Event Perception with Data Efficient Generation of Safety Critical Scenarios

**Areas.** Computer Vision, Generative Models

**Problem.** Perception systems achieve excellent aggregate accuracy while failing on rare configurations such as unusual vehicle loads, atypical pedestrian postures or debris, and these rare cases dominate the residual safety risk. Collecting real examples is impractical because the events are rare by definition. The open problem is generating safety critical training scenarios that are both physically plausible and genuinely informative, with a principled criterion for which generated scenarios improve safety rather than merely increasing data volume.

**Where to start.** Investigate generation guided by a model of current perception failure boundaries, so that synthesis targets the region where the system is uncertain and consequences are severe. Validate that training on generated scenarios improves performance on held out real rare events, which requires assembling such a set. Report improvement on the tail rather than aggregate metrics.


### PHY-19: Sensor Fusion with Graceful Degradation and Verified Behaviour under Partial Sensor Failure

**Areas.** Deep Learning, Multimodal Fusion

**Problem.** Fusion architectures trained with all sensors available frequently fail unpredictably when one modality degrades due to weather, occlusion, contamination or hardware fault, and the failure is silent because the network still emits confident outputs. The open problem is a fusion design with characterised and verifiable degradation behaviour, in which the system detects the loss of a modality and reduces its operational envelope in a manner that can be included in a safety case.

**Where to start.** Explore fusion with explicit modality reliability estimation feeding into an operational design domain controller, plus systematic evaluation across a matrix of injected sensor faults. Report performance and confidence calibration for each degradation mode separately. Frame the result in the language of functional safety standards.


### PHY-20: Multi Agent Reinforcement Learning for Mixed Autonomy Traffic with Human Driver Heterogeneity

**Areas.** Reinforcement Learning, Multi Agent Systems

**Problem.** Coordination policies for connected vehicles are typically learned assuming homogeneous or simplistic human drivers, whereas real traffic contains a wide distribution of aggressiveness, attention and compliance, and human behaviour changes in response to the presence of automated vehicles. The open problem is a coordination policy that remains stable and improves throughput across the realistic heterogeneity of human behaviour, including adversarial or exploitative human responses.

**Where to start.** Investigate training against a calibrated distribution of human driver models with adaptation to the observed behaviour of neighbours, and study whether learned policies invite exploitation by aggressive drivers. Evaluate on calibrated microsimulation with real trajectory data. Report throughput, safety surrogate measures and equity across vehicle types.


### PHY-21: Generalist Embodied Driving Agents with Verified Operational Design Domain Awareness

**Areas.** Artificial General Intelligence, Embodied AI

**Problem.** End to end foundation models for driving demonstrate broad competence but have no reliable internal notion of the boundary of their competence, so they behave confidently in conditions they have never encountered. Safe deployment requires the system to recognise that it has left its operational design domain and to hand over or achieve a minimal risk condition. The open problem is a verified competence boundary detector for a generalist driving policy, where the boundary is defined by behavioural evidence rather than by a hand written condition list.

**Where to start.** Investigate learned out of domain detection over the policy’s internal representations, calibrated against demonstrated performance degradation, with the handover behaviour treated as a verified fallback controller. Evaluate on deliberately out of domain conditions withheld from training. Report detection latency relative to the time required for a safe handover.


### PHY-22: Safe Reinforcement Learning for Process Control with Guaranteed Constraint Satisfaction during Exploration

**Areas.** Reinforcement Learning, Safe Control

**Problem.** Learning a control policy directly on a production process is attractive because simulators are inaccurate, but exploration on real equipment risks damage, scrap and injury. Existing safe exploration methods assume a known safe set that is rarely available in practice for a complex process. The open problem is online policy improvement on real equipment with constraint satisfaction guaranteed throughout learning under an imperfectly known model.

**Where to start.** Explore model based safe exploration with uncertainty aware backup controllers and incremental expansion of the certified safe region as evidence accumulates. Validate on a physical testbed with genuine safety constraints rather than in simulation alone. Report the rate of policy improvement against the conservatism of the safety mechanism.


### PHY-23: Reinforcement Learning for Distributed Energy Resource Coordination with Grid Code Compliance

**Areas.** Reinforcement Learning, Distributed Control

**Problem.** Coordinating thousands of distributed batteries, electric vehicles and flexible loads is a natural multi agent control problem, but any policy deployed on real assets must comply with grid codes concerning voltage, frequency and reverse power flow at all times, not on average. The open problem is a scalable coordination policy with hard compliance guarantees that degrade gracefully when communication with a subset of assets is lost.

**Where to start.** Explore multi agent learning with a safety layer derived from network physics, plus explicit handling of communication loss through local fallback behaviours. Evaluate on a realistic distribution feeder model with measured load and generation profiles. Report compliance violations, which must be zero, alongside economic benefit.


### PHY-24: Vision Based Autonomous Inspection of Transmission Infrastructure with Rare Defect Sensitivity

**Areas.** Computer Vision, Remote Inspection

**Problem.** Aerial inspection of transmission lines produces enormous imagery in which the defects of interest, such as a cracked insulator or a damaged conductor strand, occupy a minute portion of the frame and occur rarely. Detectors trained on aggregate metrics miss these while performing well on common conditions. The open problem is detection at very small object scale with high recall on rare defect classes, under variable weather, background and viewing geometry.

**Where to start.** Investigate high resolution processing strategies that preserve small object detail without prohibitive computation, combined with tail aware training and hard negative mining from the vast background. Evaluate with recall at fixed inspector review budget. Report performance per defect class rather than pooled, since class frequency varies by orders of magnitude.
