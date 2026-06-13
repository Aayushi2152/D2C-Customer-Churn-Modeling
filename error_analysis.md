
# Error Analysis

## Overview

The churn prediction model achieved:

- Accuracy: 79.5%
- Precision: 80.0%
- Recall: 75.1%
- F1 Score: 77.5%
- ROC-AUC: 0.858

## False Positives

False positives are customers predicted to churn but who actually remained active.

Business Impact:
- Unnecessary retention incentives
- Additional marketing cost
- Lower campaign efficiency

## False Negatives

False negatives are customers predicted to stay but who actually churned.

Business Impact:
- Lost revenue
- Missed retention opportunities
- Reduced customer lifetime value

## Sample Error Cases

See error_analysis_sample.csv for 10 representative examples used for manual review.

## Recommendation

False negatives should be monitored closely because losing an existing customer is generally more expensive than sending an unnecessary retention offer.
