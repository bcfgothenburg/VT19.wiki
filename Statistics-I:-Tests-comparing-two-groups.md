### Dataset

Here, we will use the built-in R data set named `ToothGrowth`. “The
response is the length of odontoblasts (cells responsible for tooth
growth) in 60 guinea pigs. Each animal received one of three dose levels
of vitamin C (0.5, 1, and 2 mg/day) by one of two delivery methods,
orange juice or ascorbic acid (a form of vitamin C and coded as VC).”

1. Start by assigning the object `ToothGrowth` to a new variable called
`my_data`

### Examine the data

2. Start by making a histogram and a `qqplot` of the length variable `len` to
see how the data is distributed.

### Check normality

3. To test if the variable `len` is normal distributed, use the
`shapiro.test` function.

**Is it suitable to assume normal distribution when you analyze this
dataset?**

### Visualize Data

4. Make a boxplot of the length variable `len` split into groups accrording to the supplement type `supp`

### two sample test

5. Based on the result of your previous check of normality choose to make
either a t-test or a wilcoxon test. Make a test comparing the two
supplements OJ and VC. If you chose a t-test, first check if you can
assume equal variances before you perform your test.


***
### Next: [ANOVA](https://github.com/bcfgothenburg/VT19/wiki/Statistics-II:-ANOVA) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 