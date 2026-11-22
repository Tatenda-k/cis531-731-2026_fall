# MP 7 Report: Few-Shot Trope Classification

## 1. Data Source for Gold Examples
The 50 labeled examples used in this report were drawn from the **training set** `/ieee_fraud/silver/train_vectors.parquet`

## 2. Evaluation Set
Graded metrics were computed on `/ieee_fraud/silver/validation_vectors.parquet`

## 3. Protocol
- Label space: [isfraud,legitmate]
- Shot sweep: k in {0, 1, 3, 5, 8}
- Confidence intervals: 95% bootstrap
- Demonstration selection:  class-balanced: 25 examples for each label space
- Demonstration order: order returned by FAISS

## 4. Model and Environment
- Model: Qwen/Qwen2.5-1.5B-Instruct
- Decoding: greedy (do_sample=False), max_new_tokens = 12
- Hardware: beocat jupyter with spark

## 5. Prompt
- prompts/prompt.md


## 7. Results
Macro-F1 mean ± std per shot count, Precision@k, and Recall@k (each with 95% bootstrap CIs)
