# MP 7 Prompt Specification: Few-Shot Fraud Classification (IEEE-CIS)

**Model:** Qwen/Qwen2.5-3B-Instruct
**Label space:** binary (`fraud`, `legitimate`)
**Input:** serialized IEEE-CIS transaction records

---

##  System Instruction

Keep this identical across all conditions. Do not add examples, base-rate hints, or wording about how common fraud is.

```text
You are a fraud analyst reviewing a payment transaction record.
Classify the transaction as exactly one of the following labels:
fraud
legitimate
Respond with the label only. Do not explain.
```

---

## Demonstration and Query Format

Demonstration (one per shot):

```text
Transaction: {serialized_record}
Label: {fraud | legitimate}
```

Query:

```text
Transaction: {serialized_record}
Label: 
```

---

```Output parser
the predictions are 

```

## Experimental Factors

k (shots) - 0, 1, 3, 5, 8 
Seeds  - 0, 1, 2, 3, 4 

##  Failure-Mode Controls

###  Majority-label bias
`sample_demonstrations()` ensures that the demonstrations are balanced
###  Demonstration-position bias
`sample_demonstrations` enusres that each seed uses a different ordering
###  Label leakage
train_texts = train_df["text"].tolist()
train_texts only uses the 'text' column, and doesn't use the 'isFraud' column

##  Bootstrap methods
  Resample rows with replacement. For each of the n_boot iterations, it draws n row indices uniformly at random from 0..n-1, with replacement. Some queries appear multiple times in the resample and others are left out.
  Compute the statistic on each resample. stat_fn takes the resampled indices and returns a number, here macro-F1. This builds an empirical distribution of the statistic under resampling.
  Take the percentiles. With alpha=0.05, it returns the 2.5th and 97.5th percentiles of those n_boot values as the interval (lo, hi).



