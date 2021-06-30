# Example Code
With the following preparations
```r
learner = lrn("classif.rpart", cp = .01)
adult_train = tsk("adult_train")
adult_test = tsk("adult_test")
learner$train(adult_train)
predictions = learner$predict(adult_test)
```

## Simple Metrics

* False Positive Rate Bias

```r
me = MeasureFairness$new("groupwise_abs_diff", base_measure = msr("classif.fpr"))
predictions$score(me, task = adult_test)
```

* False Negative Rate Bias

```r
me = MeasureFairness$new("groupwise_abs_diff", base_measure = msr("classif.fnr"))
predictions$score(me, task = adult_test)
```

* False Positive Rate Ratios

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
predictions$score(me, task = adult_test)
```

* True Positive Rate Ratios

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.tpr"))
predictions$score(me, task = adult_test)
```

## Complex Metrics (Source: (wikipedia)[https://en.wikipedia.org/wiki/Fairness_(machine_learning)]

* Predictive parity, also referred to as outcome test.

A classifier satisfies Predictive parity if the subjects in the protected and unprotected groups have equal PPV. We could use the following code to assess it:

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.ppv"))
predictions$score(me, task = adult_test) #Should close to 1
```

* False positive error rate balance, also referred to as predictive equality.

A classifier satisfies predictive equality if the subjects in the protected and unprotected groups have equal FPR. We could use the following code to assess it:

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
predictions$score(me, task = adult_test) #Should close to 1
```

* False negative error rate balance, also referred to as equal opportunity.

A classifier satisfies equal opportunity if the subjects in the protected and unprotected groups have equal FNR. We could use the following code to assess it:

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fnr"))
predictions$score(me, task = adult_test) #Should close to 1
```

* Equalized Odds

Users are expected to evaluate Equalized Odds by ratio or absolute difference. A classifier satisfies Equalized Odds if the subjects in the protected and unprotected groups have equal TPR and equal FPR. So we could use the following code to assess Equalized Odds:

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.tpr"))
predictions$score(me, task = adult_test) #Should close to 1
```

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
predictions$score(me, task = adult_test) #Should close to 1
```

* Conditional use accuracy equality

A classifier satisfies Conditional use accuracy equality if the subjects in the protected and unprotected groups have equal PPV and equal NPV. We could use ratio or absolute difference to assess it:

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.ppv"))
predictions$score(me, task = adult_test) #Should close to 1
```

```r
me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.npv"))
predictions$score(me, task = adult_test) #Should close to 1
```

* Overall accuracy equality

A classifier satisfies Overall accuracy equality if the subject in the protected and unprotected groups have equal prediction accuracy. We could use the following code to assess it:

```r
```

* Treatment equality

A classifier satisfies this definition if the subjects in the protected and unprotected groups have an equal ratio of FN and FP, satisfying the formula:

Assume A is the protected field with binary variable. Then FN{A=a}/FP{A=a} = FN{A=b}/FP{A=b}

However, we could do a simple transformation and assess FN{A=a}/FN{A=b} = FP{A=a}/FP{A=b}. Then we could use the following code:
```r
me1 = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fp"))
me2 = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fn))

#The following two measure should be equal
predictions$score(me1, task = adult_test)
predictions$score(me2, task = adult_test)
```


