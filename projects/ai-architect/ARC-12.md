<div align="center">

# ARC-12 · Cross Vendor Interoperability Reasoning through Retrieval over Device Capability Knowledge Graphs

**AI Architect · Research project**

[← ARC-11](ARC-11.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-13 →](ARC-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Knowledge_Representation-2BB673?style=flat-square" alt="Knowledge Representation">
</p>

## 📌 Problem

A household accumulates devices from many vendors with inconsistent capability models, so an assistant asked to perform a composite action must reason about what the installed devices can actually do, which is not expressible in a fixed schema. Hard coded integrations do not scale and break with firmware updates. The open problem is a retrieval grounded reasoning system over a live device capability graph that plans composite actions and fails safely when a capability is absent or a firmware change has invalidated it.

## 🧭 Where to start

Investigate automatic construction of a capability graph from device advertisements and documentation, with retrieval over that graph constraining an executable plan, plus verification before actuation. Evaluate on a physically heterogeneous testbed including deliberately incompatible devices. Report unsafe actuation rate, which must be zero for the method to be deployable.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
