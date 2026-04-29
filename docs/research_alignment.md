# Research Alignment

This prototype supports the PhD proposal **Generating Counterspeech Against Online Hate Using Context-Aware and Ethically-Grounded Natural Language Generation**.

## Prototype components

| Proposal component | Prototype implementation | Future PhD extension |
|---|---|---|
| Text representation | TF-IDF vectorisation | Sentence-BERT or other transformer embeddings |
| Context adaptation | KMeans clustering | HDBSCAN / adaptive semantic clustering |
| Counterspeech generation | Rule-based response generation | Fine-tuned transformer / LLM-based generation |
| Safety filtering | Heuristic toxicity scoring | Perspective API, Detoxify, or supervised toxicity classifiers |
| Evaluation | Toxicity reduction and semantic similarity | Human evaluation, factuality checks, robustness testing |

## Purpose

The goal is not to present the final doctoral system, but to demonstrate that the research idea can be operationalised into a working pipeline. The notebook shows how hate-speech examples can be represented, grouped by context, converted into non-toxic counterspeech, and evaluated using measurable outputs.
