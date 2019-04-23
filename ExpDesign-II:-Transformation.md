Here we will use the following packages and the dataset `midwest`:


```r
library(ggplot2)        # plotting & data
library(dplyr)          # data manipulation
library(tidyr)          # data re-shaping
library(magrittr)       # pipe operator
library(gridExtra)      # provides side-by-side plotting

head(midwest)
```

1. Take a look at the data to see if any of the variables need to be transformed?

### If you have time

For this part we will use a Proteomics dataset that we download and import to R with

```r
dat <- read.csv("http://www.biostat.jhsph.edu/~kkammers/software/CVproteomics/TMT_experiment.csv") 
dim(dat)
```

2. Investigate the distribution of protein expression in this dataset using e.g. histograms, box plots and density plots. Do you need to transform the data?

***
### Prev: [Randomization](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-I:-Randomization) 
### Next: [Multiple Testing](https://github.com/bcfgothenburg/VT19/wiki/ExpDesign-III:-MultTest)  
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 