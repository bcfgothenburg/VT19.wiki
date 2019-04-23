## Randomization in study design 

### Two Sample t-test

1. Consider an experiment where you want to compare 2 treatments, using 20 subjects. How would you randomize subjects to treatment using R
    a. if it is required to have equal numbers in each group? (use the function `sample`)
    b. if each subject is randomly assigned to one of the treatments?
2. How would you randomize the order that measurements are recorded?

### Two-way anova

3. Consider an experiment with 30 subjects where you want to compare three different conditions. To make measurements 2 different instruments will be used.
Make a design matrix that randomly assigns subjects to groups and instrument to minimize systematic errors

## Randomization tests

4. Consider the dataset `ToothGrowth` from last week. Then we made a t-test comparing the two supplements.
    a. First create a new data.frame called `X2` containing the columns `len` and `supp`
    b. write a for-loop (e.g. length 1000) that in each step of the loop shuffles the supplement values and calculates a t-test in each round. Store the randomized t-statistic values in a vector and calculate the randomization p-value.
    c. compare the randomization p-value to the asymptotic t-test p-value.
    

***
### Next: [Transformation](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-II:-Transformation) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 