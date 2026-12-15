# Lightweight vs. Transformer Detectors for LLM Prompt Injection and Jailbreak Attacks

Code and results for the paper *"Lightweight vs. Transformer Detectors for Prompt Injection and Jailbreak Attacks on Large Language Models: An Accuracy, Latency, and Cross-Dataset Generalization Study"*.

## What it does
- Compares TF-IDF + Naive Bayes / Logistic Regression / Linear SVM / Random Forest against fine-tuned DistilBERT
- Datasets: [deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) and [jackhhao/jailbreak-classification](https://huggingface.co/datasets/jackhhao/jailbreak-classification)
- In-domain and cross-dataset evaluation, plus inference latency

## How to run
1. Open `llm_prompt_injection_experiment.ipynb` in Google Colab
2. Runtime > Change runtime type > T4 GPU
3. Runtime > Run all (about 5–30 minutes)

## Results
See the `results/` folder for all tables (CSV) and figures.

| Model | F1 (A→A) | F1 (B→B) | F1 (A→B) | F1 (B→A) |
|---|---|---|---|---|
| TF-IDF + Naive Bayes | 0.763 | 0.906 | 0.794 | 0.676 |
| TF-IDF + Logistic Regression | 0.849 | 0.978 | 0.707 | 0.154 |
| TF-IDF + Linear SVM | 0.849 | 0.985 | 0.706 | 0.261 |
| TF-IDF + Random Forest | 0.800 | 0.978 | 0.782 | 0.362 |
| DistilBERT (fine-tuned) | 0.879 | 0.993 | 0.697 | 0.235 |

A = prompt injection dataset, B = jailbreak dataset.

## License
MIT
