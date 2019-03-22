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

  - `resid.ds` (regression of tumors) \(1\rightarrow\) no and
    \(2\rightarrow\) yes
  - `ecog.ps` (patients´ performance) \(1\rightarrow\) good and
    \(2\rightarrow\) bad


***
### Prev: [Tests comparing two groups](https://github.com/bcfgothenburg/VT19/wiki/Statistics-I:-Tests-comparing-two-groups) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 