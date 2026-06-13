
# Model Card – Customer Churn Prediction Model

## 1. Model Overview
This model predicts customer churn within 60 days using behavioral, transactional, engagement, and support-related features for a D2C e-commerce platform.

## 2. Intended Use
- Identify customers at risk of churn
- Support targeted retention campaigns
- Help marketing prioritize high-value customers

## 3. Data Used
- Recency, frequency, monetary behavior
- Web/app engagement metrics
- Support ticket interactions
- Marketing engagement signals

## 4. Model Approach
Logistic Regression was selected as the final model after comparison with Random Forest due to better interpretability and stable performance.

## 5. Performance Metrics
- Accuracy: 79.58%
- Precision: 80.09%
- Recall: 75.11%
- F1 Score: 77.52%
- ROC-AUC: 0.858

## 6. Key Features
Top features influencing churn prediction:
- recency_days
- last_visit_days_ago
- monetary_180d
- frequency_180d
- sessions_30d

## 7. Limitations
- Slight over-reliance on inactivity-based features
- Some churners with moderate engagement are missed
- No time-series behavioral trend modeling

## 8. Ethical Considerations
- Model should not be used for automated punitive actions
- May bias toward inactive users
- Should be used with human oversight in CRM decisions

## 9. Monitoring Plan
- Monitor prediction drift over time
- Track churn rate vs predicted churn rate
- Retrain every 3–6 months

## 10. Conclusion
This model provides a strong baseline for churn prediction with good interpretability and business applicability, suitable for integration into retention systems.
