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

## Complex Metrics

* Equalized Odds

* Equalized Odds Bias



