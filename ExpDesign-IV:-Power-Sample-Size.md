In this part we will revisit the datasets from last weeks exercises.

1. For the dataset `ToothGrowth`, we have two supplements. Install and load the R package `effsize`. Use the data to calculate Cohen's d (`cohen.d`) and sample sizes to calculate the power. What is the power at this sample size?


2. If we assume the same effect size and significance level are the same, how large samples are needed to obtain 80 % power?


3. Next we look at the analysis we did with ANOVA for comparing the different doses.
Use the formula from the slide handouts to calculate the effect size `f`. Use this together with the observed sample size to calculate power of this experiment.

4. How large groups would you need for power=85 %?

5. Chisqure test: for this test we used the dataset `survey` in the package `MASS`. We did a Chisquare test testing for association between the variables `Exer` and `Sex`. To calculate the effect size for this test you first need to have the cell proportions instead of counts. How would you do that?

6. Next, calculate the effect size using the function `ES.w2()`, and use this value as input for calculating the power for the chisquare test. 

7. How many samples would you need for a 80 % power?


## If you have time

8. In the Linear Regression exercise you first analyzed a model with one independent variable. Calculate the power for this analysis. Here the effect size is `f2=R^2/(1-R^2)`. 

9. Why do you think the power is so large when the R2 value is so low?


***
### Prev: [Multiple Testing](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-III:-MultTest)  
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 