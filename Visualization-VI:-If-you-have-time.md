## Grey Scale Plots

When we publish articles it is often expensive to have color plots. Instead we need to create a clear plot in gray scale, where you can still easily see the difference between the groups etc. 

1. In the _Simple settings for plots_ section you created a colored scatterplot with trendlines, text and legend. We will use the same code again, but modify it a bit.

   1. Copy your `plot` and `points` command from the _Simple settings for plots_ section. 

   2. Replace the `col` argument in the `plot` command with `pch=1`.

   3. Replace the `col` argument in the `points` command with `pch=2`. 

   4. Run the code and compare with your previous plot (the previous plot is saved in a file if you followed the instructions).

2. The `lty` argument controls the line type. It takes a number as input. The argument `lty=1` is the default line. 

   1. Copy the `abline` arguments from your color scatter plot .

   2. Replace the color arguments with line types. Use type 1 for sepals and type 2 for petals.

   3. Run the code and compare with your previous plot.

3. We also need to update the legend. 

   1. Copy the legend code from your color plot.

   2. Remove the `col` argument from the code and add/update the `lty` and `pch` arguments to both have vectors with the numbers 1 and 2 as input.

   3. Run the code and compare with your previous plot.



## Multiple plots in the same window

We will now start working with the function `par()`. This is a very useful function when it comes to most plotting functions in R. The arguments in `par` can also be used as arguments directly in to many plotting functions. 

4. Open the help file for `par()` and scroll through it to see a few of all possible settings available.

5. To do multiple plots in the same window we can use `par()` together with the argument `mfrow` or `mfcol`. Both these arguments takes a vector with number of rows and number of columns as input. The difference is if the plots are drawn by row or by column.

      1. Write the code `par(mfrow=c(1,2))` into you script and run it. You might think that "nothing happened", but it did. You have now created a plot window with one row and two columns, although you might not see it.

      2. Copy the entire code from your grey scale plot, place it under the `par` function and run that. Your gray scale plot should now appear in the first position.

      3. Copy your boxplot code from the _Simple plots_ section and run that. The boxplot should now appear on the second position in the plot window.

6. The number of rows and columns in your plot window will remain until you close the window. This means that if you run a new plot command without closing the window, you will get your plot on the next position according to mfrow/mfcol. 

      1. Use the funciton `dev.off()` without arguments to close the window and reset the number of rows and columns to be one.

## Label settings
To get a nice and clear plot for a publication it might be necessary to adjust the size, angle and space for the labels. We will use the boxplot that you created earlier and build it up step by step.

7. Copy the code you wrote to create a boxplot of the numerical columns in _iris_ (from section _Simple plots_). Place this piece of code in a new section in your script. 

8. We will adjust the axis labels a little using the `axis()` function. The `axix()` function takes the axis as first argument. The axis should be a number between 1-4. Check the help file to know which number that corresponds to which axis. The second argument is a vector with the positions on the axis where we want the labels to be. The third argument is the actual labels i.e. the vector with the text we want to use as labels. After that we can use arguments from the `par` function to adjust the font, size, color, etc.

      1. Remove the default labels from the axes. That is done in the first plot command (in this case in the `boxplot()` function) by setting the `xaxt`and the `yaxt` arguments equal to "n".

      2. Use the `axis()` function to set the labels on the x-axis. This is run in a separate function after you have run your first plot command. You should place the labels _at_ position 1, 2, 3, 4 and label them "A", "B", "C", "D".

      3.  Use the `axis()` function to set the labels on the y-axis. You should place the labels _at_ position 2 ,4, 6, 8 and label them 2, 4, 6, 8.


9. The `cex` argument is used to set the font size. `cex` can be combined with `lab`, `main`, `axis` or some other words to define which text that should be adjusted. Default is 1, but we want the text to be slightly larger. 

      1. In your `boxplot` function, add the argument `main` with some suitable header. Run your code to update the plot.

      2. Now add the argument `cex.main =1.5`. Run the code again and observe the difference

      3. Add the argument `cex.axis` to your `axis` functions to set also the font size of the labels to be 1.5. Run your code and observe the difference.

10. Sometimes we want to rotate the labels, especially on the y-axis to make them easier to read. This is done using the `las` argument. You can read about it in the help page for `par`. Depending on what number between 0-3 you give to `las` you will rotate the text differently. Default is 0.

      1. Update the `axis` function for the y-axis to include the argument `las=1` and run the entire plot code section.

11. You also want to give the axes a describing name or text. This can be done in multiple ways. One option is to add the arguments `xlab` and `ylab` together with the `cex.lab` argument in the plotting function (in this case the `boxplot` function). Another option is to add them later using the `title()` function. 

      1. Use the `title()` function with the input `ylab = "cm"` and `cex.lab=1.5`.



***
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals)  
### Previous: [Principal Component Analysis (PCA)](https://github.com/bcfgothenburg/VT19/wiki/Visualization-V:-PCA) 