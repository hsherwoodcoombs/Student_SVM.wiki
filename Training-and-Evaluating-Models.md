# Training and Evaluating Models

Now we begin to select models to evaluate our data. I have chosen three classification models in addition to two support models for fun :) The models are assessed primarily on their F<sub>1</sub> scores but also on their computational efficiency. 


## *Model A: Support Vector Machines*
[Support vector machines](http://scikit-learn.org/stable/modules/svm.html "Support Vector Machines") are a supervised learning method belonging to the discriminant model family. Support Vector Machines (SVMs) can be used in the case of both classification and regression.

An SVM algorithm is used to calculate an optimal hyperplane by classifying training data into categorical functions. The algorithm then learns to assign new examples to a corresponding category of relating features. In this case, we want to classify students into two classes: those who passed and those who did not.

One can tune an SVM using parameters (including the all-mighty Kernel trick). A kernel can be applied to many function types including those which are non-linear and linear. A non-linear SVM can prove handy by generating a complex relationship among the data while reducing the upfront preprocessing in the data. As a downside, this process can take longer since it can be computationally exhaustive. 

The **strengths** of using SVMs are:
- Highly effective with large datasets
- Memory efficient
- Theoretical guarantees of performance
- Not affected by local minima
- Does not suffer from the *curse of dimensionality*
- Application versatility and ability to apply custom Kernel functions or the *Kernel trick* for domain knowledge

The **weaknesses** to using SVMs are: 
- Performs best when the number of samples is greater tan the number of features 
- Requires a developed kernel function
- Does not provide probability estimates directly

SVMs are often applied to solve problems of uncertainty and often applied in biological and other science. 

A Support Vector Machine is a reasonable choice for this data because `n < m`, that is the number of samples exceeds the number of features. We can also make justification for the SVC because of its ability to handle non-linear models without much end-user tuning. We can throw fairly complex data at it and in return get a rather strong model simple due its ability to transform the data and generate non-linear models.


#### Tabular results for SVM:

| Training Set Size | Training Time | Prediction Time (test) | F<sub>1</sub> Score (train) | F<sub>1</sub> Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 100                |      0.0074             |           0.0007       |    0.8806        |         0.7463  |
| 200               |        0.0220           |            0.0010      |    0.8622        |    0.7465       |
| 300               |       0.0617            |          0.0012        |    0.8421        |    0.7862       |
| **MEAN**          |     *0.0304*            |    *0.0010*            |   *0.8616*       |     *0.7585*    |


## *Model B: Nearest Neighbor*
The [nearest neighbor](http://scikit-learn.org/stable/modules/neighbors.html "Nearest Neighbors") algorithm offers a simple learning method for classification data using instance-based learning. (Though it also can be used for unsupervised learning). KNN is described as a "lazy learner" as opposed to an "eager learner" because new data is compared to the training data to make a judgment as to if the instance fits; the data itself is a function. 

The **strengths** of using the nearest neighbor algorithm are:
- The simplicity of the model can be quick due to local approximation
- The cost of the learning process is minimal
- Accuracy increases and weights can be used to 'smooth' classifier

The **weakness** of using k-nearest neighbor are:
- Expense: The algorithm can be expensive when implementing on large datasets
- Results can be subject to bias and underfitting
- The curse of dimensionality is highly exhibited in the model
KNN is most frequently used for classification problems including pattern recognition, DNA sequencing, and fraud detection. 

KNN is a reasonable choice for this data because we could organize the features and assign weights to feature importance. Because it measures distance, it can also be valuable to fit a non-linear classification. Since our dataset is intermediate, KNN is a good choice.

#### Tabular results for nearest neighbor classifier:

| Training Set Size | Training Time | Prediction Time (test) | F<sub>1</sub> Score (train) | F<sub>1</sub> Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
|100                 |       0.0013            |    0.0015              |   0.7972         |     0.7068      |
| 200               |     0.0008              |    0.0025              |   0.8571         |     0.7121      |
| 300               |       0.0010            |    0.0065              |   0.8722         |     0.7482      |
| **MEAN**          |       *0.0010*          |    *0.0035*            |   *0.8422*       |    *0.7482*     |

### *Model C: Decision Tree*
A [decision tree](http://scikit-learn.org/stable/modules/tree.html "Decision Trees") model offers an intuitive method to split the data. DTs are often used as a reference before fitting a more complex model due to their speed. Because of their computational efficiency, it often lacks in being a strong performer otherwise and is prone to overfitting.

The **benefits** of using a decision tree are: 
- Little computation required to perform classification on model
- Able to handle categorical and continuous variables
- Identify important features

The **weaknesses** of using a decision tree are: 
- Sensitivity to overfitting and underfitting data
- Bins may introduce bias
- May lack human reasoning or intuitive splitting
- Can be expensive for large datasets or for many features 
    - `cost = O(n^n)`

DTs are used in many environments. These learning algorithms can be used for portfolio theory in finance, game theory in statistics, DNA sequencing in molecular biology, and also in software development. 
    
A DT can be a reasonable choice for this data because it is computationally efficient. The model is less complex and can be more simple to understand and interpret. 

#### Tabular results for decision tree classifier:

| Training Set Size | Training Time | Prediction Time (test) | F<sub>1</sub> Score (train) | F<sub>1</sub> Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 100               |          0.0019         |         0.0003         |      1.0000      |     0.6942      |
| 200               |          0.0016         |         0.0005         |      1.0000      |     0.7132      |
| 300               |          0.0021         |         0.0003         |      1.0000      |     0.7167      |
| **MEAN**          |       *0.0019*          |    *0.0004*            |   *1.0000*       |    *0.7080*     |

### Model D: Logistic Regression

| Training Set Size | Training Time | Prediction Time (test) | F<sub>1</sub> Score (train) | F<sub>1</sub> Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 100               |          0.0023         |         0.0007         |      0.8517      |     0.7612      |
| 200               |          0.0020         |         0.0003         |      0.8380      |     0.7794      |
| 300               |          0.0046         |         0.0005         |      0.8381      |     0.7910      |
| **MEAN**          |       *0.0030*          |    *0.0005*            |   *0.8426*       |    *0.7772      |

### Model E: Gaussian Naive Bayes

| Training Set Size | Training Time | Prediction Time (test) | F<sub>1</sub> Score (train) | F<sub>1</sub> Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 100               |          0.0022         |         0.0005         |      0.8550      |     0.7481      |
| 200               |          0.0011         |         0.0004         |      0.8321      |     0.7132      |
| 300               |          0.0010         |         0.0004         |      0.8088      |     0.7500      |
| **MEAN**          |       *0.0016*          |    *0.0005*            |   *0.8320*       |    *0.7350*     |


# Notes from results: 

Lowest mean training time: *Decision Tree*

Lowest mean prediction time for training: *Decision Tree*

Highest mean F<sub>1</sub> score for training: *SVC*

Lowest mean prediction time for testing: *Decision Tree*

Highest mean F<sub>1</sub> score for testing: *Logistic Regression*