# Selecting the Best Model

After comparing and analyzing the results from the models, there are noticeable differences.  

I would argue the best model for this dataset is a support vector machine. Of the three models I tested, the support vector machine yielded the highest F<sub>1</sub> score over all three training sizes. 

The decision tree model and K nearest neighbors classifier performed weakly in contrast to the SVM. Though the two classifiers performed faster in training in prediction, they both scored low in their respected F<sub>1</sub> scores. The Decision Tree Model can more notably be assumed to overfit the data, having an F<sub>1</sub> score of 1.0. 

As the training size grows, the SVC remains strong. While the change in F<sub>1</sub> score on the training set decreases minimally (approximately 1.5%) the change in F<sub>1</sub> score on the training set increases by approximately 4.9%, outweighing the minimal loss. 

Based on the available data, limited resources, cost, and performance I would select the SVM as the most appropriate model. An SVM is computationally efficient as the training set grows while still yielding strong results. 

# Model in Layman's Terms

### What is a SVM?
A support vector machine is a learning algorithm that receives data as input and outputs a function which can be used to predict future data. SVMs maximize the margin around a line (or in more than two dimensions, hyperplanes) when there are many possible solutions, therefore defining the best way to *linearly separate the data*.

When we want to make a new prediction on a student, the SVM will output what group the student belongs too: the passing students or failing students. This prediction is determined by a calculated divide among the two groups (pass/fail). 

In a linear function, the separator is expressed as `ax + by = c` such that:

   a<span style="color:red">x</span> + b<span style="color:red">y</span> ≥ c, for <span style="color:red">red</span> points
   
   a<span style="color:blue">x</span> + b<span style="color:blue">y</span> ≤ c, for <span style="color:blue">green</span> points
   
In the case of students passing, we are given data for a set of students. The data includes age, health, school, number of failures, etc. These attributes become features to collectively distinguish and predict against the target variable which is if the student passed or not. The goal is to classify these two groups of students- those who passed and those who did not- so we can distinguish them from another and create a prediction mechanism.

Below is a modeled SVM, displaying three support vectors (credit OpenCV). 

![Support Vector Model](http://docs.opencv.org/2.4/_images/optimal-hyperplane.png)

### The Kernel Trick
SVMs are great but in the real world, not all data is optimally separated linearly. This is how the kernel trick comes in! The **Kernel Trick** essentially allows you to build a more optimal division so you are not bound to only linear models. The model works by mapping data on different dimensions (think graphically by x-y-z) so the points are separable. 

![Kernel Trick](https://www.dtreg.com/uploaded/pageimg/SvmDimensionMap.jpg)