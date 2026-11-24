# Initial Dataset Analysis

## Dataset Information
- Dataset: ArSarcasm-v2
- Training samples: 12,548
- Testing samples: 3,000
- Number of columns: 4

## Columns
- tweet: Arabic text.
- sarcasm: Sarcasm label.
- sentiment: Sentiment label.
- dialect: Dialect classification target.

## Missing Values
No missing values were found in either dataset.

## Duplicate Analysis
- Training duplicate occurrences: 61
- Testing duplicate occurrences: 4
- Conflicting training tweet groups: 18

## Training/Testing Overlap
Two identical tweet texts were found in both datasets. Both had conflicting dialect labels:
- Training: MSA, Testing: Egyptian.
- Training: Egyptian, Testing: MSA.

These examples require special handling to avoid inconsistent evaluation.

## Dialect Scope
The project focuses on four classes:
- MSA
- Egyptian
- Gulf
- Levantine

Maghrebi examples will be excluded according to the project requirements.