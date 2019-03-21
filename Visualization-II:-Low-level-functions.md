 1. Make a plot with _Sepal Length_ on the x-axis and _Sepal Width_ on the y-axis. Set the x-label to "Length (cm)" and the y-label to "Width (cm)". Set the header to "Scatterplot of Iris data". Add the `col` argument to make the points blue.


 2. We can now plot other points into the same plot using the function `points()`. The `points()` function is used in the same way as `plot()` except that you don't do the overall settings like header, labels etc. 

    1. Use the `points()` function to plot _Petal Length_ against _Petal Width_ into the previous plot. Use the `col` argument to make the points red. 


3. You might notice that some of the red circles are outside of the borders. The `plot()`function automatically sets the axis limits to something that fits the vectors given. When you use `points()` to add more points to the plot, the limits are not updated. Instead we need to set them when we run the `plot()` function.

    1. Update your `plot` command with the arguments `xlim=c(0,10)` and `ylim = c(0,5)` and run it again followed by the `points` command. 

4. We can add a trend line into the plot using the function `abline()`. This function takes the intercept and the slope as arguments. Since we don't know these numbers in advance we need to calculate them. The `lm()` function does the calculation for us. We will study this function more in the statistics exercise so for now it is enough to know that 

   ```
   sepal.y <- lm(iris$Sepal.Width~iris$Sepal.Length)
   ```

   will give you the intercept and slope for the trend line of sepal length vs width, and store it into the variable _sepal.y_.

   1. Calculate the trend lines for the sepals and petals and store them into the variables _sepal.y_ and _petal.y_.

   2. Use _sepal.y_ together with the argument `col="blue"` in the `abline()` function to draw a trend line for the sepals in your scatter plot.

   3. Also draw a red trend line for the petals.


5. As you will learn in the statistics exercise, the `lm()` function also gives you p-values for the test if the slope equals zero. For now we will use that the petals have a statistically significant association between width and length (p<0.01) while the sepals don't (p=0.1). We can add this information as text in the plot using the `text()` function. Try the following code: 

    ```
    text(9,3.6,"p < 0.01",col="red")
    text(9.5,3,"p = 0.1",col="blue")
    ```

6. To know which color that corresponds to sepals and petals we can add a legend. This is done with the `legend()` function, that takes position (either as a predefined position or coordinates), text, color and line or point type as arguments. Here the text, color and line/point types are vectors with one element per line or set of points. The text argument is called `legend` (the same as the function name). The color argument is `col`. The arguments to set the type of points or lines are `pch`and `lty`. You find more details  about the `pch`and `lty` arguments in the _If you have time_ section. 

   1. Try the code to set the legend for the points: 

      ```
      legend("bottomright",legend=c("Sepal","Petal"),col=c("blue","red"), pch=c(1,1))
      ```

   2. Now change the `pch=c(1,1)` argument to be `lty=c(1,1)` and run the legend function again. What is the difference?

7. Save your plot into a file using the _Export_-button.

***
### Next: [Distributions](https://github.com/bcfgothenburg/VT19/wiki/Visualization-III:-Distributions)  
### Previous: [High level functions](https://github.com/bcfgothenburg/VT19/wiki/Visualization-I:-High-level-functions)  
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 
