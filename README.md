# Context-Aware Counterspeech NLP Prototype

A lightweight Python/Jupyter Notebook prototype for **context-aware and ethically grounded counterspeech generation**.

This project was created as a proof-of-concept to support the PhD research proposal:

> **Generating Counterspeech Against Online Hate Using Context-Aware and Ethically-Grounded Natural Language Generation**

The notebook demonstrates how a research idea can be translated into a working NLP pipeline using accessible machine-learning tools.

---

## Project Overview

Online hate speech can cause social harm, but content removal alone raises concerns around censorship and freedom of expression. Counterspeech offers an alternative by responding to harmful statements with respectful, factual, and constructive language.

This prototype implements a small end-to-end workflow:

1. Load sample hate-speech statements
2. Represent text using TF-IDF features
3. Group examples into semantic clusters using KMeans
4. Generate counterspeech using rule-based response logic
5. Score toxicity using a simple safety heuristic
6. Evaluate toxicity reduction and semantic similarity
7. Export results to CSV

This is intentionally lightweight. The full PhD research would extend this using transformer embeddings, adaptive clustering, factual grounding, and advanced safety evaluation.

---

## Repository Structure

```text
counterspeech-nlp-prototype/
├── notebooks/
│   └── counterspeech_nlp_prototype_v1.ipynb
├── results/
│   ├── counterspeech_evaluation_summary.csv
│   └── counterspeech_prototype_results.csv
├── docs/
│   └── research_alignment.md
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Methods Used

| Stage | Current Prototype | Future Research Direction |
|---|---|---|
| Text representation | TF-IDF | Sentence-BERT / transformer embeddings |
| Context grouping | KMeans clustering | HDBSCAN / adaptive clustering |
| Counterspeech generation | Rule-based generation | FLAN-T5, LLaMA, or fine-tuned transformer models |
| Toxicity scoring | Simple keyword heuristic | Perspective API, Detoxify, or supervised classifiers |
| Evaluation | Toxicity reduction, semantic similarity | Human evaluation, factuality, persuasiveness, robustness |

---

## Results Summary

The current prototype produced the following evaluation summary:

| Metric | Value |
|---|---:|
| Average hate speech toxicity | 0.0893 |
| Average counterspeech toxicity | 0.0000 |
| Average toxicity reduction | 0.0893 |
| Average semantic similarity | 0.2360 |
| Number of semantic clusters | 3 |

These results show that the prototype can generate non-toxic responses while maintaining some semantic relationship with the original harmful input.

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/counterspeech-nlp-prototype.git
cd counterspeech-nlp-prototype
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook notebooks/counterspeech_nlp_prototype_v1.ipynb
```

Or open the notebook directly in **VS Code Jupyter Notebook**.

---

## Interpretation

This prototype demonstrates feasibility rather than final model performance. It shows that the proposed research can be structured as a practical NLP system with measurable outputs.

Key strengths:

- End-to-end pipeline from input to evaluation
- Context grouping through clustering
- Safety-aware counterspeech generation
- Quantitative evaluation outputs
- Simple design that can be scaled into transformer-based research

Limitations:

- Small manually created sample dataset
- Rule-based counterspeech generation
- Heuristic toxicity scoring
- TF-IDF features instead of transformer embeddings
- No human evaluation yet

---

## Planned Extensions

Future work will include:

- Replacing TF-IDF with Sentence-BERT embeddings
- Replacing KMeans with HDBSCAN clustering
- Using transformer-based generation models such as FLAN-T5 or LLaMA
- Integrating factual grounding through knowledge bases or fact-checking APIs
- Adding robust toxicity evaluation using external safety classifiers
- Conducting human evaluation of tone, persuasiveness, and appropriateness

---

## Author

**Francis Addai Boateng**  
MSc Advanced Data Science  
Research interests: Natural Language Processing, Responsible AI, Large Language Models, Context-Aware Text Generation, Ethical AI

---

## License

This project is released under the MIT License.
