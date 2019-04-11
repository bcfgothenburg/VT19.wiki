Here we continue with the same dataset as in the previous part. Above we
compared the two types of supplements. Here we will instead compare the
different doses.

1. Make a boxplot of the variable `len` in the dataframe `my\_data`, use the variable `dose` as grouping variable.

2. Check if the assumptions for making an ANOVA is satisfied. If the assumptions are satisfied, make a one-way anova with `dose` as independent variable. 

Remember to specify dose as a factor variable and not a numeric
variable. You can compare with what happens if you skip this.

3. Is there a significant difference between the doses on tooth length?

4. Now add the `supp` variable to the model in the ANOVA to make it a 2-way ANOVA. **What do you observe now? Was it expected or surprising?**

5. Next, we will also add an interaction between supplement type and dose
in the ANOVA. **Describe what you see when the interaction is added to the model**

6. Make posthoc t-tests comparing the two supplements for each of the three
doses. **Use these results to explain why you did not get a significant t-test
in the beginning, but a significance of supp in the 2-way anova**

7. Make a boxplot visualizing the variable `len` on the y axis, and both the variables `supp` and `dose` on the x-axis. To do this you need to write a formula in the `boxplot` function similat to the one used when you did the two-way anova.



***
### Prev: [Tests comparing two groups](https://github.com/bcfgothenburg/VT19/wiki/Statistics-I:-Tests-comparing-two-groups) 
### Next: [Contingency tables](https://github.com/bcfgothenburg/VT19/wiki/Statistics-III:-Contingency-tables) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 