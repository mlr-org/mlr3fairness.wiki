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

### [Debiasing Strategies：](http://aif360.mybluemix.net/)

1. [Reweighing](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Reweighing)
1. [Adversarial debiasing](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Adversarial_debiasing)
1. [Reject Option Based Classification](https://en.wikipedia.org/wiki/Fairness_(machine_learning)#Reject_Option_based_Classification)
1. [Optimized Pre-Processing](https://arxiv.org/abs/1704.03354)
1. [Disparate Impact Remover](https://towardsdatascience.com/ai-fairness-explanation-of-disparate-impact-remover-ce0da59451f1)
1. [Learning Fair Representations](https://www.cs.toronto.edu/~toni/Papers/icml-final.pdf)
1. [Calibrated Equalized Odds Post-processing](https://arxiv.org/pdf/1709.02012.pdf)
1. [Equalized Odds Post-processing](https://github.com/Trusted-AI/AIF360/blob/master/aif360/algorithms/postprocessing/eq_odds_postprocessing.py)
1. [Meta Fair Classifier](https://arxiv.org/abs/1806.06055)
1. [Prejudice Remover](https://github.com/Trusted-AI/AIF360/blob/master/aif360/algorithms/inprocessing/prejudice_remover.py)

### Reporting Metrics

1. Statistical Parity Difference
1. Equal Opportunity Difference
1. Average Odds Difference
1. Disparate Impact
1. Theil Index
1. Euclidean Distance
1. Mahalanobis Distance
1. Manhattan Distance
1. Accuracy

（About 70 different metrics, could check the API documents)[https://aif360.readthedocs.io/en/latest/]