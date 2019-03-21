A heat map is a visualization of a clustering. It is often used in expression analysis to find groups of genes that are more or less expressed for groups of samples.

We will continue with the _iris_ data set and do a heatmap to see if the three different species are recognized in the clustering.

1. The function `heatmap()` will plot a heat map. It takes a matrix as input. Since _iris_ is a data frame we need to translate it to a matrix using the `as.matrix()` function.

   1. Translate the four numerical columns of _iris_ to a matrix and store it a variable called _iris.M_.

   2. Create a heatmap using your matrix _iris.M_.

2. You will notice that your heatmap looks a bit strange. The reason is that the columns are very differently distributed (as you saw in a previous section). We can scale the columns so that the data is easier to compare. To do that we use the argument `scale="column"`

   1. Add the scale argument to your heatmap code and run it to see if it looks better. 

3. You might also have the problem that you can't see the entire column names. There is an argument called `margins` that can adjust the margin size of the plot. Read in the help file how to adjust the margins.

***
### Next: [Principal Component Analysis (PCA)](https://github.com/bcfgothenburg/VT19/wiki/Visualization-V:-PCA)  
### Previous: [Distributions](https://github.com/bcfgothenburg/VT19/wiki/Visualization-III:-Distributions)  
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals)