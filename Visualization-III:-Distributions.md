Before you start analyzing new data you should always get familiar with it. A great way is to study how the data is distributed. 

## Histograms
A very easy alternative to check the distribution of your data is using a histogram. The `hist()` function takes a vector and computes a histogram of it.

1. Draw a histogram of the Sepal Width from the Iris data frame.

2. One useful argument in the `hist` function is `breaks`. You can use it to set how many staples you want.

   1. Do a histogram for Sepal Length and add the argument `breaks=20`.

   2. Do a histogram for Petal Length where the input to `breaks` is `c(1:10)`

   3. Do a histogram for Petal Width where the input to `breaks` is `seq(0,5,by=0.2)`

   4. Did you observe the differences? 

## Density plots
Instead of looking at histograms we can calculate the density function for a vector and plot it. 

3. The density is calculated using the function `density()`. Calculate this for all four numeric vectors in the Iris data frame and store them into th variables _SW_ for _Sepal Width_, _SL_ for _Sepal Length_, _PW_ for _Petal Width_ and _PL_ for _Petal Length_:

   ```
   SW <- density(iris$Sepal.Width)
   SL <- ...
   PW <- ...
   PL <- ...   
   ```

4. Plot the density function _SW_ using the `plot` function. Also add the arguments 

      * `type = "l"` to plot the density as a line, 

      * `xlim = c(0,10)` to be able to fit in also the other density functions, 

      * `xlab=""` to not get a label under the x-axis.

5. Add the density functions _SL_, _PW_ and _PL_ to the same plot using the `points()` function together with the `type="l"` argument. You can also use the `col` argument to give the different lines different colors.


## If you have time 
If you feel that you have a lot of time there are some additional settings that can make the density plot look a lot better. If you don't have time now, you can go back to this part later. 

6. To be able to distinguish the distributions we can add colors to the plot. Since the distributions are overlapping we will work with transparent colors. The `palette()` function will set the color palette and transparency for coming plots. It takes for example a color palette function as argument. (Recall the boxplot session for color palettes). We will use four colors from the `terrain.colors()` palette. The transparency is an argument in the color pallet, called `alpha`, that takes a number between 0-1 where 1 is non transparent and 0 is no color.  


   1. Add the following code to your script and run it:

      ```
      palette(terrain.colors(4, alpha=0.7))
      ```

    2. Based on the description above, try to understand what happened when you ran the code from _a_.


7. We will now fill the space under the lines using a function called `polygon()`. It takes a density function and a color as arguments. Since we already decided that we will only use four colors from the terrain colors, it's enough to give the `col` argument a number between 1-4.

   1. Use the `polygon()` function together with each of the density functions and a different color per density to fill the plot with colors: 
 
       ```
       polygon(SW, col=1)
       polygon(..., col=2)
       ...
       ```

8. Add a legend to the plot:

      ``` 
      legend("topright", legend=c(...), col=c(...), pch=20)
      ```


***
### Next: [Heat-Maps](https://github.com/bcfgothenburg/VT19/wiki/Visualization-IV:-Heat-Maps)  
### Previous: [Low level functions](https://github.com/bcfgothenburg/VT19/wiki/Visualization-II:-Low-level-functions)  
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 