<div align="center">

# PHY-08 · Assistive Perception for Independent Mobility

**Physical AI Scientist · Build project**

[← PHY-07](PHY-07.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-09 →](PHY-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Edge_AI-2BB673?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Accessibility technology is a genuine market and a genuine good, and Indian streetscapes are nothing like the data these systems are trained on.

## 📌 Problem

Build a wearable or phone-based assistive perception system for a specific task faced by a visually impaired user, such as detecting obstacles at head height, identifying a bus number, reading a signboard, or finding a doorway. Evaluate under Indian street conditions, and design the feedback channel, audio or haptic, as carefully as the perception, since that is where such systems usually fail their users.

## 📡 Data

Self-collected street imagery and video with documented conditions, Mapillary Vistas for street-level pretraining, Open Images for object classes, and an Indian signage set you collect for the text variant.

## 🛠️ Tools

Python, a lightweight detector such as YOLO-nano or MobileNet-SSD, PaddleOCR for signage, TensorFlow Lite or ExecuTorch on Android, text-to-speech, a vibration motor with ESP32 for the haptic variant.

## 🧭 Where to start

Latency and false negatives are the safety-critical quantities; a missed obstacle is a fall, so set your operating point accordingly and justify it. Design the feedback channel with input from someone who would use it, because continuous audio narration is overwhelming and useless in practice while a sparse, well-timed cue is valuable. Measure on real streets with the lighting, crowding and surface irregularity actually present, and treat consent and privacy of bystanders seriously in the README.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
