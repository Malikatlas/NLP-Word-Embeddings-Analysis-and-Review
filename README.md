# NLP Word Embeddings: Analysis and Comparative Study

This repository contains a comprehensive academic study on word embeddings, including:

- Summaries of 5 recent NLP research papers
- Comparative experiments on word embeddings
- Reflection report on implementation challenges and findings

University: FAST-NUCES Islamabad  
Course: Natural Language Processing  
Student: Muhammad Atlas Malik  
Reg No: 24i-8020  

---

## 📚 Assignment Overview

This project consists of two main components:

1️⃣ Research Paper Summaries  
2️⃣ Embedding Comparison Experiments  

The objective was to understand modern embedding techniques, evaluate their performance, and reflect on implementation challenges.

---

# 📖 Part 1: Research Paper Summaries

The following papers were reviewed and analyzed:

1. Fast2Vec – Hybrid Word2Vec + FastText for Topic Evolution  
2. IDF-Weighted FastText  
3. Domain-Specific Word Embeddings with Structure Prediction  
4. Iterative Mimicking for Word- and Character-Level Models  
5. Affective Retrofitted Word Embeddings (VAD-based)

Each summary includes:
- Methodology
- Performance evaluation
- Strengths and weaknesses
- Applications
- Future research directions

---

# 🧠 Part 2: Word Embedding Experiments

Embeddings Compared:

- Random Initialization
- Word2Vec
- FastText
- GloVe

## 📊 Key Findings

- FastText handled rare and OOV words better due to subword modeling.
- GloVe maintained stable and consistent performance across epochs.
- Word2Vec improved but struggled with unseen tokens.
- Pretrained embeddings significantly outperformed random initialization.

FastText achieved the highest F1 score overall, while GloVe performed nearly as well.

---

# ⚙️ Technical Challenges Faced

- torch._dynamo & numpy incompatibility issues
- Missing NLTK resources
- GloVe download failures
- Memory constraints with RNN training on CPU
- File path configuration errors

Resolved by:
- Fixing torch/torchtext versions
- Using numpy==1.26.4
- Switching to Google Colab GPU (T4)
- Manual embedding downloads

---

# 🔬 Comparison with Modern Contextual Models

Static embeddings (Word2Vec, GloVe, FastText) represent words with a single vector regardless of context.

Recent contextual models (e.g., BERT, ELMo) generate dynamic embeddings depending on sentence context, allowing better semantic disambiguation.

FastText improved OOV handling, but contextual embeddings provide superior semantic awareness in downstream NLP tasks.

---

# 📂 Repository Structure

```
NLP-Word-Embeddings-Analysis-and-Review/
│
├── NLP_A01_24i8020_Section_A.ipynb
├── NLP_Paper_Reviews_Atlas.pdf
├── NLPReflection_Report_Atlas_Section_A.pdf
├── README.md
└── LICENSE
```

---

# 🚀 How to Run

```bash
git clone https://github.com/<your-username>/NLP-Word-Embeddings-Analysis-and-Review.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run notebook:

```bash
jupyter notebook
```

---

# 📌 Key Learning Outcomes

✔ Understanding static vs contextual embeddings  
✔ OOV handling strategies  
✔ Subword modeling importance  
✔ Embedding evaluation (F1, similarity metrics)  
✔ Practical debugging and environment management  

---

# 📜 License

MIT License

---

# ⚠ Disclaimer

This project was developed for academic purposes only.
