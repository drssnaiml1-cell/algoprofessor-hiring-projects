<div align="center">

# LLM-17 · Hierarchical Vector Retrieval over Heterogeneous Financial Corpora with Temporal Validity Constraints

**LLM Engineer · Research project**

[← LLM-16](LLM-16.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-18 →](LLM-18.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Vector_Databases-2BB673?style=flat-square" alt="Vector Databases">
</p>

## 📌 Problem

Financial retrieval systems must respect the fact that a document that was true in one quarter may be false in the next, and that using post event information produces look ahead bias that silently invalidates a backtest. Standard vector indexes have no notion of temporal validity, so a nearest neighbour search retrieves the semantically closest chunk regardless of whether it was knowable at the decision time. The open problem is an index structure and query semantics that enforce point in time correctness without discarding the efficiency of approximate nearest neighbour search.

## 🧭 Where to start

Explore time partitioned graph indexes with validity interval metadata pushed into the traversal predicate rather than applied as a post filter, since post filtering destroys recall. Analyse the recall and latency cost of predicate pushdown at varying selectivity. Demonstrate the elimination of look ahead bias by comparing backtest results with and without the constraint.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
