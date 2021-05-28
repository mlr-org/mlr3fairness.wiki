# Existing Features from other fairness packages:

## Fairness package:

### Reporting Metrics:
1. Accuracy parity metric : (TP + TN) / (TP + FP + TN + FN)
1. Demographic parity metric : (TP + FP)
1. Equalized Odds metric : TP / (TP + FN)
1. False Negative Rate (FNR) parity metric : FN / (TP + FN)
1. False Positive Rate (FPR) parity metric :  FP / (TN + FP)
1. Matthews Correlation Coefficient (MCC) parity metric :  (TP × TN - FP × FN) / sqrt((TP + FP) × (TP + FN) × (TN + FP) × (TN + FN))
1. Negative Predictive Value (NPV) parity metric : TN / (TN + FN)
1. Predictive Rate Parity metric : TP / (TP + FP)
1. Proportional parity metric : (TP + FP) / (TP + FP + TN + FN
1. ROC AUC parity metric
1. Specificity parity metric : TN / (TN + FP)

## aif360 package:

### Debiasing Strategies：

1. [Reweighing](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Reweighing)
1. [Adversarial debiasing](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Adversarial_debiasing)
1. [Reject Option Based Classification](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Reject_Option_based_Classification)
1. [Optimized Pre-Processing](https://arxiv.org/abs/1704.03354)

### Reporting Metrics