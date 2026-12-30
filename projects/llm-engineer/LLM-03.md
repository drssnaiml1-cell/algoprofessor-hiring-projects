<div align="center">

# LLM-03 · KV-Cache Budgeting for Long-Context Serving

**LLM Engineer · Build project**

[← LLM-02](LLM-02.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-04 →](LLM-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** Context length is sold as a feature and paid for in memory; whoever makes long context cheap wins the serving market.

## 📌 Problem

Compare KV-cache compression strategies under a fixed memory budget: sliding window, attention-sink retention, heavy-hitter eviction (H2O-style), and quantized cache. Measure retrieval accuracy in long documents, generation quality and tokens per second per gigabyte as the budget tightens.

## 📡 Data

LongBench for long-context tasks; a needle-in-a-haystack probe you construct at several depths and context lengths; Indian legal judgments or NCERT textbooks as a long-document corpus with natural structure.

## 🛠️ Tools

Python, PyTorch, Transformers with custom attention hooks, vLLM or SGLang for the baseline server, memory profiling with torch.cuda.memory\_stats, seaborn for the budget-quality heatmaps.

## 🧭 Where to start

Build the needle probe first; it is a two-day job and it is the only instrument that will show you clearly where each policy fails. Expect eviction policies to look excellent on perplexity and bad on retrieval, which is exactly the discrepancy worth reporting. Watch for the attention-sink effect: dropping the first few tokens degrades quality far more than their count suggests, and discovering that yourself is more valuable than reading it.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
