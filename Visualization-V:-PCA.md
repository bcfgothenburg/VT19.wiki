Principal Component Analysis is a linear transformation where you emphasize the variation in your data. It is a way to rotate the room and look at the data from an angle where the largest variation is expressed. You can use the principal components to identify and adjust for population or sample stratification in your data.

1. We will start by calculating the principal components. This is done in a function called `prcomp()`. This function takes a numerical data frame as input.  

   1. Calculate the prinicipal components for the **numerical** columns in _iris_ using the `prcomp()` function. Store them in a variable called _pc_.

      ```
      pc<-prcomp(...)
      ```

   2. Plot your _pc_ variable with the `plot` function. Set `type="l"`. This plots the variances of the principal components. You can see that the variance is large for the first PC and decreases for every PC. 


2. Your _pc_ variable contains a lot of information. It is neither a vector, a data frame, a matrix or any of the other classes we have seen so far. 

   1. Write `class(pc)` in your console to find out which class _pc_ belongs to.

   2. Write `names(pc)` in your console to find out what _pc_ contains.

3. The prinicpal components are found in the matrix _pc$x_. We can plot them in a score plot. 

   1. Take a look at the matrix _pc$x_ using `head()` to find out how the principal components are stored.

   2. Then extract PC1 and PC2 from _pc$x_ and save them into new variables

      ```
      PC1<-pc$x[, ... ]
      PC2<-pc$x[, ... ]
      ```

   3. Now plot _PC1_ against _PC2_ using the `plot()` function. 

   4. To be able to distinguish the different species, add the `col` argument with the _iris$Species_ vector as input.

 
4. Often when we work with multiple variables they have different distributions. Even if all are normally distributed they usually have different mean values and standard deviation. To make the comparison of variables easier we can add two arguments to the `prcomp()` function. The argument `center = TRUE` will center the data around 0 and the argument `scale = TRUE` will scale the variables to have a variance of 1. The `center` and `scale` arguments are by default set to FALSE but it is recommended to set these TRUE.

   1. Add the `center = TRUE` and `scale = TRUE` arguments to your `prcomp()` function and run it.

   2. Extract the first and second principal component again and plot them to see the difference. If you have saved your code in a script this will be very easy to just run again.


***
### Next: [If you have time](https://github.com/bcfgothenburg/VT19/wiki/Visualization-VI:-If-you-have-time) 
### Previous: [Heat Maps](https://github.com/bcfgothenburg/VT19/wiki/Visualization-IV:-Heat-Maps) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 
