Following two types of linear regression models:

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

dentify what type of problem this is:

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
