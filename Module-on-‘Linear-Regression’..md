## Machine learning models can be classified into the following two categories on the basis of the learning algorithm:

* Supervised learning method: Past data with labels is available to build the model.
1. Regression: The output variable is continuous in nature.
2. Classification: The output variable is categorical in nature.

* Unsupervised learning method: Past data with labels is not available.
1. Clustering: There is no predefined notion of labels.

* Past dataset is divided into two parts in the supervised learning method: 
1. Training data is used for the model to learn during modelling.
2. Testing data is used by the trained model for prediction and model evaluation.

* Linear regression models can be classified into two types depending upon the number of independent variables: 
1. Simple linear regression: This is used when the number of independent variables is 1.
2. Multiple linear regression: This is used when the number of independent variables is more than 1.

* The equation of the best fit regression line Y = β₀ + β₁X can be found by minimising the cost function (RSS in this case, using the ordinary least squares method), which is done using the following two methods:
1. Differentiation
2. Gradient descent 

The strength of a linear regression model is mainly explained by R², where R² = 1 - (RSS/TSS).
RSS: Residual sum of squares
TSS: Total sum of squares

* RSE helps in measuring the lack of fit of a model on a given data. The closeness of the estimated regression coefficients to the true ones can be estimated using RSE. It is related to RSS by the formula: 



### Following two types of linear regression models:

* Simple linear regression
* Multiple linear regression

This session covers the following topics:

> * Introduction to machine learning

> * Supervised and unsupervised learning methods

> * The linear regression model

> * Residuals

> * Residual sum of squares (RSS) and R² (R-squared)

## Modeling uses machine learning algorithms, in which the machine learns from the data just like humans learn from their experiences.

Machine learning models can be classified into the following three types based on the task performed and the nature of the output:

* Regression: The output variable to be predicted is a continuous variable, e.g., the score of a student on a subject.

* Classification: The output variable to be predicted is a categorical variable, e.g., classifying incoming emails as spam or ham.

* Clustering: No predefined notion of a label is allocated to the groups/clusters formed, e.g., customer segmentation. 



You can classify machine learning models into two broad categories:

### Supervised learning methods

* Past data with labels is used for building the model.
* Regression and classification algorithms fall under this category.

### Unsupervised learning methods

* No predefined labels are assigned to past data.
* Clustering algorithms fall under this category.

![image](https://user-images.githubusercontent.com/101002065/172257418-3de07a95-945d-4539-b14f-0d22cc3c7b0c.png)






### Question 1: 

Supervised and Unsupervised Learning

Identify what type of problem this is:

You have the past data on the performance of two cricket teams; based on different parameters and the match results, you have to predict which team will win.


Supervised learning

✓ Correct
Feedback:
You have the data of the past few years to train your model on. Since you know the results of different games based on different performance parameters, it will be a supervised learning problem, more specifically, a classification problem, as your output variable (i.e., the name of the team) is categorical.


Unsupervised learning

### Question 2:

Identify what type of problem this is:

You feed a large collection of spam emails to the learning model to identify the different subgroups of these spam emails. No labels are presents in the data set.


Supervised learning


Unsupervised learning

✓ Correct
Feedback:
This can be addressed using unsupervised learning, as there are no labels assigned to your data set and they need to be identified. 

### Question 3:
Identify what type of problem this is:

Consider a large data set of the medical profiles of cancer patients with no labels. The model has to learn whether there are different groups of such patients for which separate treatments may be tailored.


Supervised learning


Unsupervised learning

✓ Correct
Feedback:
This can be addressed using an unsupervised learning algorithm, in which you group patients into different clusters.


## Regression Line

https://www.mathsisfun.com/equation_of_line.html 
![image](https://user-images.githubusercontent.com/101002065/172258774-87325df2-5da5-45f1-82d1-28d033b885e6.png)

Intercept of a Straight Line
What is the intercept of the given line? Use the graph given above to answer this question.


3

✓ Correct
Feedback:
The value of y when x = 0 in the given straight line is 3. So, the intercept in this case is 3.


What is the slope of the given line? Use the graph given above to answer this question.

1/2

✓ Correct
Feedback:
The slope of any straight line can be calculated by (y₂ - y₁)/(x₂ - x₁), where (x₁, y₁) and (x₂, y₂) are any two points through which the given line passes. This line passes through (0,3) and (2, 4); so, the slope of this line would be (4-3)/(2-0) = ½.

What would be the equation of the given line?

Y = X/2 + 3

✓ Correct
Feedback:
The standard equation of a straight line is y = mx + c, where m is the slope and c is the intercept. In this case, m = ½ and c = 3. So, the equation would be Y = X/2 + 3.


### simple linear regression model
A simple linear regression model attempts to explain the relationship between a dependent variable and an independent one using a straight line.

The independent variable is also known as the predictor variable, and the dependent variables are also known as the output variables.

https://www.youtube.com/watch?v=ufSiKnskey4

### Best Fit Line
In regression, a best fit line is a line that fits the given scatter plot in the best way. Let’s see how you can define the notion of a best fit line.


What is the main criterion used to determine the best-fitting regression line?

The line that minimises the sum of squares of distances of points from the regression line

✓ Correct
Feedback:
The criterion is given by the ordinary least squares (OLS) method, which states that the sum of squares of residuals should be minimum. 


### Least Squares Regression Line

The coefficients of the least squares regression line are determined by the ordinary least squares method, which essentially means minimising the sum of the squares of the:

(y-coordinates of the actual data) - (y-coordinates of the predicted data)

✓ Correct
Feedback:
The ordinary least squares method has a criterion of the minimisation of the sum of squares of residuals. Residuals are defined as the difference between the y-coordinates of the actual data and the y-coordinates of the predicted data.

### Gradient descent
Gradient descent is an optimisation algorithm that optimises the objective function (cost function for linear regression) to reach the optimal solution.






Differentiate the function w.r.t the parameter and equate to 0.

For minimisation – the function value of the double differential should be greater than 0.
For maximisation - the function value of the double differential should be less than 0.


Differentiation w.r.t x
Consider a function  f (x,y)= (x-y-1)^2 + (3x-2y-1)^2. Answer the following questions (which are steps to minimise a cost function) and finally obtain the minimum value of the function f(x,y).

Select the correct function g(x,y) obtained by differentiating f(x,y) w.r.t x.

✓ Correct
2(10x-7y-4)


Differentiation w.r.t y
Consider a function f (x,y)= (x-y-1)^2 + (3x-2y-1)^2 . Answer the following questions (which are steps to minimise a cost function) and finally obtain the minimum value of the function f (x,y).

Select the correct function h(x,y) obtained by differentiating f (x,y) w.r.t y.

✓ Correct
2(-7x+5y+3)

Simultaneous Equations
Find out the values of x and y obtained by equating g(x,y) = 2(10x-7y-4) and h(x,y) = 2(-7x+5y+3) to 0 and solving the linear equations.

✓ Correct
x=-1, y=-2

Minimum Value
Substituting the values of x and y obtained in the previous questions, find the minimum value of f (x,y)= (x-y-1)^2 + (3x-2y-1)^2.

✓ Correct
0


## Strength of Simple Linear Regression

**RSS (Residual Sum of Squares)**

In the previous example of marketing spend (in lakh rupees) and sales amount (in crore rupees), let’s assume that you get the same data in different units: marketing spend (in lakh rupees) and sales amount (in dollars). Do you think there will be any change in the value of the RSS due to a change in the units (as compared to the value calculated in the Excel demonstration)?


Yes, the value of the RSS will change because the units are changed.

✓ Correct
Feedback:
The RSS for any regression line is given by this expression: 
 RSS is the sum of the squared difference between the actual and the predicted values, and its value will change if the units change, as it has units of ​y^2

​. For example, (₹140 - ₹70)^2 = 4900, whereas (2 USD - 1 USD)^2 = 1. So, the value of the RSS is different varies when the units are changed.


## R-squared, RSS and TSS


Residual Sum of Squares (RSS)
Find the value of the RSS for this regression line.
![image](https://user-images.githubusercontent.com/101002065/172460131-ff2e725d-e927-4d94-8e4c-cf7b9229cc78.png)


6.25

✓ Correct
Feedback:
The residuals for all 5 points are -0.5, 1, 0, -2, 1. The sum of squares of all 5 residuals would be 0.25 + 1 + 0 + 4 + 1 = 6.25.

Total Sum of Squares (TSS)
Find the value of the TSS for this regression line.

14

✓ Correct
Feedback:
The average of the y-value for all the data points (3 + 5 + 5 + 4 + 8)/5 = 25/5 = 5. So, the term for each datapoint would be -2, 0, 0, -1, 3. The squared sum of these terms would be 4 + 0 + 0 + 1 + 9 = 14.

R²
The RSS for this example comes out to be 6.25, and the TSS comes out to be 14.

What would be the R² for this regression line?

1 - (6.25/14)

✓ Correct
Feedback:
The R² value is given by 1 - (RSS/TSS). So, in this case, the R² value would be 1 - (6.25 / 14).


R-squared
The strength of a linear regression line is determined by the value of the R-squared. If this value is found to be 0, what does it imply?

No variance in the data is being explained by the fitted line.

✓ Correct
Feedback:
Correct! The value of R-squared lies between 0 and 1, where 1 implies that the variance in the data is being explained by the model, and 0 implies that none of the variance values is being explained by the model. Obviously, it is very difficult to achieve either of the extreme values.



Correlation
The following two straight lines were fitted for two sets of datapoints:
![image](https://user-images.githubusercontent.com/101002065/172463827-a863bbe4-8d01-45d1-8131-5e825bb35c14.png)
![image](https://user-images.githubusercontent.com/101002065/172463850-99d84601-f064-4766-8646-33a629efad22.png)

What will the value of the correlation coefficients be for each of the two cases?

1 and 1

✓ Correct
Feedback:
Notice that the relationship between X and y is perfectly linear in both cases. Their slopes are 1 and 0.5. But since all the points lie on the straight line, the correlation coefficient would be 1. The slope of the straight line does not determine the correlation between the variable


Correlation
Suppose that you run a linear regression on the data, where you have X as the independent variable and y as the target variable. You find that the correlation between y and X is -0.92. What can you say in this situation?

X and y are strongly related.

✓ Correct
Feedback:
Correct! The absolute value of the correlated coefficient is very high. The negative sign just implies that X and y are negatively correlated. Hence, they have a very strong negative correlation.



Machine Learning Models
A Singapore-based startup Healin launched an app called JustShakeIt, which enables a user to send an emergency alert to emergency contacts and/or caregivers simply by shaking the phone with one hand. The program uses a machine learning algorithm to distinguish between actual emergency shakes and everyday jostling, using data with labels.

What kind of problem is this?

Supervised learning-Classification

✓ Correct
Feedback:
The algorithm has to distinguish between actual emergency shakes and everyday jostling. Here, your output variable has predefined labels (shake/jostle), which are categorical in nature. So, this is a supervised learning-classification problem.



Q&A
Graded Questions


Question 1/1
Mandatory
Question 1
Incorrect


Question 1/1
Mandatory
Regression in Machine Learning
Select all the tasks where linear regression algorithm can be applied.

(More than 1 option may be correct.)


You have a dataset of BMI (body mass index) and the fat percentage of the customers of a fitness centre. Now, the fitness centre wants to predict the fat percentage of a new customer, given his BMI.

✓ Correct
Feedback:
Here, the output variable (dependent variable, which is to be predicted) is the fat percentage, which is a numeric variable. So, this is a regression task.


You have collected data from a house rental website like commonfloor.com. The data has the rental prices of apartments and customer ratings as HIGH or LOW. You want to predict the customer rating, given the rental price of a new house.


You want to predict the sales of a retail store based on its size, given the dataset of sales of retail stores and their sizes.

✓ Correct
Feedback:
Here, the output variable (dependent variable, which is to be predicted) is sales, which is a numeric variable. So, this is a regression task.


You want to predict whether a customer is likely to leave the telecom network.


## Q&A
Assumptions of Simple Linear Regression
Before moving on to the Python code, we need to address an important aspect of linear regression: the assumptions of linear regression.

 

While building a linear model, you assume that the target variable and the input variables are linearly dependent. But do you need any assumptions other than this?


You are making inferences on the 'population' using a 'sample'. The assumption that variables are linearly dependent is not enough to generalise the results you obtain on a sample to the population, which is much larger in size than the sample. Thus, you need to have certain assumptions in place in order to make inferences.

 

Let's understand the importance of each assumption one by one:

 

There is a linear relationship between X and Y:

X and Y should display some sort of a linear relationship; otherwise, there is no use of fitting a linear model between them.
 


Error terms are normally distributed with mean zero(not X, Y):

There is no problem if the error terms are not normally distributed if you just wish to fit a line and not make any further interpretations.
But if you are willing to make some inferences on the model that you have built (you will see this in the coming segments), you need to have a notion of the distribution of the error terms. One particular repercussion of the error terms not being normally distributed is that the p-values obtained during the hypothesis test to determine the significance of the coefficients become unreliable. (You'll see this in a later segment)
The assumption of normality is made, as it has been observed that the error terms generally follow a normal distribution with mean equal to zero in most cases.
 



Error terms are independent of each other:

The error terms should not be dependent on one another (like in a time-series data wherein the next value is dependent on the previous one).
 

Error terms have constant variance (homoscedasticity):

The variance should not increase (or decrease) as the error values change.
Also, the variance should not follow any pattern as the error terms change.
 

You will look at each of these assumptions in more detail later and validate these while building the model.

 

You can also go through the following [link ](http://people.duke.edu/~rnau/testing.htm)to see what happens when the assumptions are violated. But things will anyway get clearer once we keep moving ahead.



Assumptions of Simple Linear Regression
What will be the effect of the error terms not being homoscedastic in nature?


The inferences made on the model would be unreliable.

✓ Correct
Feedback:
Yes! Even if you fit a line through the data, you cannot make inferences about the model. The parameters used to make inferences (which you will study in later segments) will become highly unreliable.


Assumptions of Simple Linear Regression
You saw the following image in the lecture. What all assumptions on the error terms is this image referring to?




The error terms are normally distributed.

✓ Correct
Feedback:
Yes. From the image, it is evident that the error terms are normally distributed. But is something missing?


The mean in the distribution of the error terms is zero.

✓ Correct
Feedback:
Yes. If you look at the image carefully, you will see that the two bell curves shown have a mean of zero. 



If it is still not clear, think of it like this: The means of each of these normal distributions are shown to be lying on the line. Now, if the error term lies on the line itself, that would mean that the error term is actually zero.

 

But are you still missing something?


The error terms have constant variance.

✓ Correct
Feedback:
Yes. If you look at the image, in both the distributions, the standard deviation is shown to be sigma, which refers to the assumption that the error terms have a constant variance.

But are you missing something?


None of the above