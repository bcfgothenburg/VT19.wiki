In the previous part we had a continuous response variable. Here we will instead consider the binary outcome variable `diabetes`.

1. Perform a Logistic regression analysis using the `glm` function with diabetes as dependent variable
and glucose as independent variable. What do you set for the parameter `family`? Store your `glm` object in a variable named `mod.g1`.

2. Does glucose have a significant association to diabetes status? Use the function `summary` to check this.

3. Now make a new logistic regression where you also add `mass` and `age` to the previous model. Store your new model in an object named `mod.g2` like this `mod.g2<-glm(...)`. Also make an anova comparing the two models like `anova(m1, m2, test="LRT")`, is the updated model significantly better than the previous one?

4. Finally make a logistic regression with all variables as predictors. For this you write the formula as `diabetes ~ .`. Name this new model `mod.g3`. Which variables are significant? Next, compare all 3 models with `anova()`.


***
### Prev: [Linear Regression](https://github.com/bcfgothenburg/VT19/wiki/Statistics-IV:-Linear-Regression) 
### Next: [Survival](https://github.com/bcfgothenburg/VT19/wiki/Statistics-VI:-Survival)
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 