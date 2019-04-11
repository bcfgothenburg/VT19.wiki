Here we will examine a dataset containing survival data

We will be using the R package `survival`, and a dataset that comes with
that package.

1. Start by installing `survival`.

2. Take a look at the dataset `ovarian` with the functions `head`, `str`
and `summary`.

3. The variables `resid.ds`, `rx` and `ecog.ps` are binary variables, but
they are stored as numeric (1/2). For the values to make sense we will
recode them to factors. `rx` contains information of which treatment the
patient had. Change them to factors with

``` r
ovarian$rx <- factor(ovarian$rx, 
                     levels = c("1", "2"), 
                     labels = c("A", "B"))
```

Similarly change:

  - `resid.ds` (regression of tumors) 1 -> no and
    2 -> yes
  - `ecog.ps` (patients´ performance) 1 -> good and
    2 -> bad

The variable `futime` contains the survival times for the patients and `fustat` information about censoring.

4. Create a `Surv` object using the function `Surv`. Store this object in a variable named `surv_object`.

5. How many patients are censored?

To make a Kaplan Meier plot we first need to create a survfit object, check the help on the `survfit` function for details.
In the KM analysis, compare the two treatments (column `rx`). Store your `survfit` object in a variable called `fit1`.

To make more fancy Kaplan Meier plots we can install the `survminer` package. This package has a function called `ggsurvplot` that makes Kaplan Meier plots.

6. Use the `ggsurvplot` function to make a KM plot using the object `fit1` that you created above. Is there any significant difference in survival when comparing the two treatments?

## If you have time

7. Now instead make a KM analysis using the regression of the tumors (`resid.ds`).

### Cox regression

With KM we can only look at one (factor) variable at the time. To study several variables effect on survival simultaneously we can use Cox Proportional hazard regression.

First make a new variable where we categorize the patients into young and old with:

```r
ovarian$age_group<-factor(ifelse(ovarian$age>=50, "old", "young"), 
                          levels = c("young", "old"))

```

8. Then make a Cox regression using the `coxph` function, and add the predictors `rx`, `resid.ds`, `age_group` and `ecog.ps`

9. And finally, use the function `ggforest` to get a visual represenation of the cox regression


***
### Prev: [Tests comparing two groups](https://github.com/bcfgothenburg/VT19/wiki/Statistics-I:-Tests-comparing-two-groups) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 