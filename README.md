# NewsSumm: TSC-MDES

**TSC-MDES (Temporal–Semantic Clustering for Multi-Document Event Summarization)**  
A factuality-aware long-context summarization framework for Indian English news.

---

## 📌 Overview
This repository contains the code, experiments, and analysis for the paper:

> *NewsSumm: Factuality-Aware Long-Context Multi-Document Abstractive Summarization for Indian English News*

The framework integrates:
- Temporal segmentation
- Semantic event clustering
- Cross-document salience modeling
- Factuality-aware long-context summarization

---

## 📂 Dataset
- **Dataset:** NewsSumm (Indian English News)
- **Size:** 348,488 articles
- **Note:** Raw dataset is not included due to licensing restrictions.

---

## 🧠 Methodology
1. Temporal–semantic event clustering
2. Source-level deduplication
3. Salience-weighted aggregation
4. Factuality-aware long-context decoding (LED-based)

---

## 🧪 Experiments
Baselines evaluated:
- Lead-3
- TextRank
- BART
- PEGASUS
- Long-T5
- LED
- **LED + TSC-MDES (Ours)**

Metrics:
- ROUGE-1 / ROUGE-2 / ROUGE-L
- Entity Precision
- Hallucination Rate

---
##
Aditya Jaypalsing Patil
Department of AI & Data Science, SPPU


## ⚙️ Setup

```bash
git clone https://github.com/<your-username>/NewsSumm-TSC-MDES.git
cd NewsSumm-TSC-MDES
pip install -r requirements.txt

##
Aditya Jaypalsing Patil
Department of AI & Data Science, SPPU

