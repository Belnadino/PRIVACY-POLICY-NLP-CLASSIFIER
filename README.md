# Evaluating NLP and LLM Approaches for Privacy Policy Classification and Ethical Implications

## 📌 Overview
This project explores and compares **traditional NLP machine learning models** and **Large Language Models (LLMs)** for multi-label classification of privacy policy text using the OPP-115 dataset. It evaluates model performance, class imbalance handling, and ethical implications of automated policy understanding systems.

The work demonstrates both **classical NLP pipelines (TF-IDF + SVM)** and **LLM-based classification (zero-shot and few-shot prompting)** for real-world privacy policy analysis.

---

## 🎯 Objectives
- Preprocess and analyse privacy policy datasets (OPP-115 corpus)
- Perform exploratory data analysis (EDA) including n-grams and class imbalance study
- Build baseline NLP classifiers using:
  - TF-IDF + SVM
  - Logistic Regression
  - Random Forest
- Evaluate LLM-based classification using:
  - Zero-shot prompting
  - Few-shot prompting
- Compare performance between classical ML and LLM approaches
- Analyse ethical implications of automated privacy policy classification

---

## 📊 Dataset
- **Dataset:** OPP-115 Privacy Policy Corpus
- Contains annotated privacy policy segments across multiple categories such as:
  - First Party Collection/Use
  - Third Party Sharing/Collection
  - Data Retention
  - Do Not Track
  - Policy Change
- Multi-label classification problem with strong class imbalance

---

## 🧠 Methods

### 1. Data Preprocessing
- Lowercasing text
- Removing URLs, emails, and special characters
- Tokenization
- Stopword removal
- Lemmatization

---

### 2. Feature Extraction
- TF-IDF Vectorization
- Word2Vec embeddings (experimental comparison)
- N-gram analysis (unigrams, bigrams, trigrams)

---

### 3. Machine Learning Models
- Support Vector Machine (SVM) ⭐ best baseline model
- Logistic Regression
- Random Forest

**Best Performing Model:**
- Weighted SVM with class balancing

---

### 4. LLM-Based Classification
- Model: Orca Mini v9 1.1B Instruct
- Approaches:
  - Zero-shot prompting
  - Few-shot prompting
- With and without rule constraints

---

## 📈 Key Results

### Baseline Model (SVM)
- Micro F1: **0.6865**
- Macro F1: **0.6854**
- Hamming Loss: **0.0893**

### LLM Performance
- Zero-shot (with rules):
  - Micro F1: **0.2149**
  - Hamming Loss: **0.8217**
- Few-shot (with rules):
  - Micro F1: **0.2050**
  - Hamming Loss: **0.5455**

### Key Insight
✔ Classical ML (SVM + TF-IDF) significantly outperforms LLM prompting for structured classification tasks under class imbalance.

---

## ⚖️ Ethical Considerations
- Privacy policies evolve rapidly with AI-driven systems
- Dataset limitations (OPP-115 is outdated for modern AI products)
- Risk of misclassification of AI training and data usage clauses
- Importance of human/legal oversight in automated policy interpretation
- Bias and imbalance affect fairness and reliability

---

## 🚀 Technologies Used
- Python
- Scikit-learn
- Pandas & NumPy
- NLTK / SpaCy
- TensorFlow (for experimentation)
- Hugging Face / LLM inference tools
- Jupyter Notebook

---

## 📂 Project Structure
```

├── data/
├── notebooks/
│   ├── EDA.ipynb
│   ├── baseline_models.ipynb
│   ├── llm_classification.ipynb
└── README.md

```

---

## 📌 Key Contributions
- Built full NLP pipeline from preprocessing to evaluation
- Compared classical ML vs LLMs on real-world legal text
- Conducted detailed error and bias analysis
- Designed ethical interpretation of privacy policy automation

---

## 📚 References
- OPP-115 Dataset (Wilson et al., 2016)
- Scikit-learn documentation
- HuggingFace Transformers
- Jurafsky & Martin (Speech and Language Processing)
- Relevant papers on imbalanced learning and LLM bias

---

## 👤 Author
**Student Name:** Belnadino  
Natural Language Processing Coursework  
Coursework Project (2026)


