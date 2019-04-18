This home assignment is the exam for the workshop R programming fundamentals. We want you to hand in your script(s) and 3 plots (one PCA plot, one scatter plot and one heatmap) in pdf format. Hand in deadline is 3rd of May 2019.

We will work with gene expression data and try to identify probes that can differentiate between two groups of samples.

1.	Download the data https://github.com/bcfgothenburg/VT19/blob/master/GeneExpressionDataForHomeAssignmentRprogramming.txt

2. QC: Read in the data to R and spend some time to get to know the data. Most of the file contains gene expression values, but you also have one column called group. 

    1.	Standardize the gene expression values to a mean of 0 and an SD of 1. If you like you can use the script you wrote in the “Script Writing” exercise.

   2.	Do a principal component analysis (PCA) and create a score plot with the first two principal components (PCs) on the x and y axes. Use the group variable to colorize the samples. The plot should be saved as a pdf file that you will hand in. 

    Hint: Both standardization and PCA are done on numerical values only. 


3.	To test if a gene probe have different expression levels in the groups we can use a two sample t-test. In this dataset we have approximately 45000 probes and we want to do one t-test for every single probe. This can be done either using a for loop or by writing your own function that can be used in the apply() function. From the t-tests we want to save the p-values and estimated **difference** between the groups, for all probes. 

    Hint: You might need to calculate the differences from the estimated group means. Save the p-values in one vector and the estimated differences in another vector. The length of the vectors should be equal to the number of probes.

4.	Calculate the Bonferroni correction of the significance level 0.05 for the tests and check how many significant probes you have.

    Hint: it should be somewhere between 300-1000. 

5.	Create a scatter plot where you have the estimated differences (from above) on the x-axis and the **negative 10 logarithm** of the p-values on the y-axis. Log10 can be calculated using the function log10(). Mark your significant probes in the plot either with a separate color or using a horizontal line that marks the adjusted significance limit. Check that you highlighted a reasonable amount of genes compared with what you got from point 4 above. The plot should be saved as a pdf file that you will hand in.

    Hint: When you mark your significant genes, remember that you work with -log10 scale. 


6.	Create a heatmap with **only the significant probes**. You should have probes in rows and samples in columns. To do this you need to create a subset of the data where you only include significant probes. You can select the columns by checking which positions in your p-value vector that have values below the adjusted p-value. You also need to transpose the subset so that you have probes in rows and samples in columns. When you do the heatmap, use the argument _scale=”row”_. The plot should be saved as a pdf file that you will hand in.

7.	Finally, make sure that your code is clean and well commented so the one you share it with easily can follow it. Also make sure that you can run the code from start to end and that the resulting plots will be the same as what you send us. 

8.    Send your code, the PCA plot, the scatter plot and the heatmap to Marcela Davila. If you don’t have her e-mail address you find it here: https://cf.gu.se/english/bioinformatics/contact



***
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 
***