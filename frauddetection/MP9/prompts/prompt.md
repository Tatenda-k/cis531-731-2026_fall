# MP 7 Prompt Specification: Few-Shot Fraud Classification (IEEE-CIS)

**Model:** Qwen/Qwen2.5-3B-Instruct
**Model revision (commit hash):** aa8e72537993ba99e69dfaafa59ed015b17504d1
**Label space:** binary (`fraud`, `legitimate`)
**Input:** serialized IEEE-CIS transaction records

---

## 1. System Instruction

Keep this identical across all conditions. Do not add examples, base-rate hints, or wording about how common fraud is.

```text
You are a fraud analyst reviewing a payment transaction record.
Classify the transaction as exactly one of the following labels:
fraud
legitimate
Respond with the label only. Do not explain.
```

---

## 2. Demonstration and Query Format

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

Rules:
- Same separator, whitespace, and field order in every demonstration and the query.
- One blank line between shots.
- Demonstrations and queries are produced by the same serializer. Do not hand-edit any record.

---





