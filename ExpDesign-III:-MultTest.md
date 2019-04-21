Here we will use a gene expression data from the leukemia ALL/AML study of Golub et al. (1999). Load the leukemia dataset:


```r
require(multtest)
data(golub)
class(golub)
```

1. Check which objects are loaded with this dataset.


2. Take a look at the data with the different functions you have learned through the last weeks of the Seminar Series. Hint: try to figure out how many samples and proteins this dataset contains, how would you describe the distribution of the protein expression values?

**Sample groups**

3. Treated and  controls are defined with the vector `golum.cl`. Use this to perform a suitable test comparing the gene expression of the two groups for each gene. Hint: here you can use either a for loop or the apply function.

4. How many proteins have a p-value below 0.05?

**Use the R function `p.adjust` to adjust the p-values for multiple testing.**

5. Try out a few of the different adjustment methods, at least `fdr` and `bonferroni`. Compare the results.

***
### Prev: [Transformation](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-II:-Transformation)
### Next: [Power and Sample Size](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-IV:-Power-Sample-Size) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 