# Example Code
### With the following preparations
```r
learner = lrn("classif.rpart", cp = .01)
adult_train = tsk("adult_train")
adult_test = tsk("adult_test")
learner$train(adult_train)
predictions = learner$predict(adult_test)
```

## Simple Metrics

1. False Positive Rate Bias

    ```r
    me = MeasureFairness$new("groupwise_abs_diff", base_measure = msr("classif.fpr"))
    predictions$score(me, task = adult_test)
    ```

1. False Negative Rate Bias

    ```r
    me = MeasureFairness$new("groupwise_abs_diff", base_measure = msr("classif.fnr"))
    predictions$score(me, task = adult_test)
    ```

1. False Positive Rate Ratios

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
    predictions$score(me, task = adult_test)
    ```

1. True Positive Rate Ratios

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.tpr"))
    predictions$score(me, task = adult_test)
    ```

## Metrics based on Binary Outcome [Source: (wikipedia)](https://en.wikipedia.org/wiki/Fairness_(machine_learning))

1. Predictive parity, also referred to as outcome test.

    A classifier satisfies Predictive parity if the subjects in the protected and unprotected groups have equal PPV. We could use the following code to assess it:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.ppv"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. False positive error rate balance, also referred to as predictive equality.

    A classifier satisfies predictive equality if the subjects in the protected and unprotected groups have equal FPR. We could use the following code to assess it:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. False negative error rate balance, also referred to as equal opportunity.

    A classifier satisfies equal opportunity if the subjects in the protected and unprotected groups have equal FNR. We could use the following code to assess it:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fnr"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. Equalized Odds

    Users are expected to evaluate Equalized Odds by ratio or absolute difference. A classifier satisfies Equalized Odds if the subjects in the protected and unprotected groups have equal TPR and equal FPR. So we could use the following code to assess Equalized Odds:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.tpr"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.fpr"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. Conditional use accuracy equality

    A classifier satisfies Conditional use accuracy equality if the subjects in the protected and unprotected groups have equal PPV and equal NPV. We could use ratio or absolute difference to assess it:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.ppv"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.npv"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. Overall accuracy equality

    A classifier satisfies Overall accuracy equality if the subject in the protected and unprotected groups have equal prediction accuracy. We could use the following code to assess it:

    ```r
    me = MeasureFairness$new("groupwise_quotient", base_measure = msr("classif.acc"))
    predictions$score(me, task = adult_test) #Should close to 1
    ```

1. Treatment equality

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

### With the following preparations:

Since the following metrics relied on predicted probability score. We need to change the predict type:
```r
learner = lrn("classif.rpart", cp = .01)
adult_train = tsk("adult_train")
adult_test = tsk("adult_test")
learner$predict_type = "prob"
learner$train(adult_train)
predictions = learner$predict(adult_test)
```

## Metrics based on Predicted Probability Score (This would require the implementation of Probability Score)

1. Test-fairness, also known as calibration or matching conditional frequencies.

    A classifier satisfies Test-fairness if individuals with the same predicted probability score have the same probability to be classified in the positive class when they belong to either the protected or the unprotected group:

1. Well-calibration is an extension of the previous definition.

    A classifier satisfies Well-calibration if individuals inside or outside the protected group have the same predicted probability score **S** they must have the same probability of being classified in the positive class, and this probability must be equal to **S**.

1. Balance for positive class.

    A classifier satisfies this definition if the subjects constituting the positive class from both protected and unprotected groups have equal average predicted probability score **S**. This means that the expected value of probability score for the protected and unprotected groups with positive actual outcome **Y** is the same.

1. Balance for negative class.

    A classifier satisfies this definition if the subjects constituting the negative class from both protected and unprotected groups have equal average predicted probability score **S**. This means that the expected value of probability score for the protected and unprotected groups with negative actual outcome **Y** is the same, satisfying the formula:


