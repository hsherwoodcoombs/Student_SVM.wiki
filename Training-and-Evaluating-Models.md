# Training and Evaluating Models

Now we begin to select models to evaluate our data. I have chosen three classification models in addition to two support models for fun :) The models are assessed primarily on their F<sub>1</sub> scores but also on their computational efficiency. 


## *Model A: Support Vector Machines*
[Support vector machines](http://scikit-learn.org/stable/modules/svm.html "Support Vector Machines") are a supervised learning technique that is often used for classiciation. Support vectors are often used to calculate an optimal hyperplane by classifying training data into categorical functions. The algorithm then learns to assign new examples to a corresponding category of relating features. 

The **strengths** of using SVMs are:
- Highly effective with large datasets
- Memory efficient
- Theoretical guarentees of performance
- Not affected by local minima
- Does not suffer from the *curse of dimensionality*
- Application versatality and ability to apply custom Kernel functions or the *Kernel trick* for domain knowledge

The **weaknesses** to using SVMs are: 
- Performs best when the number of samples is greater tan the number of features 
- Requires a developed kernel function
- Does not provide probability estimates directly


#### Tabular results for SVM:

| Training Set Size | Training Time | Prediction Time (test) | F1 Score (train) | F1 Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 95                |      0.0017             |           0.0009       |    0.8759        |         0.7712  |
| 195               |        0.0039           |            0.0015      |    0.8716        |    0.7712       |
| 295               |       0.0076            |          0.0019        |    0.8707        |    0.7682       |
| **MEAN**          |     *0.0043*            |    *0.0015*            |   *0.8742*       |     *0.7702*    |


## *Model B: Nearest Neighbor*
The [nearest neighbor](http://scikit-learn.org/stable/modules/neighbors.html "Nearest Neighbors") algorithm offers a simple learning method for classification data using instance based learning. (Though it also can be used for unsupervised learning). 

The **strengths** of using the nearest neighbor algorithm are:
- The simplicity of the model can be quick due to local approximation
- The cost of the learning process is minimal
- Accuracy increases and weights can be used to 'smooth' classifier

The **weakness** of using k-nearest neighbor are:
- Expense: The algorithm can be expensive when implementing on large datasets
- Results can be subject to bias and underfitting
- The curse of dimensionality is highly exibited in the model


#### Tabular results for nearest neighbor classifier:

| Training Set Size | Training Time | Prediction Time (test) | F1 Score (train) | F1 Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
|95                 |       0.0016            |    0.0014              |   0.7812         |     0.7338      |
| 195               |     0.0010              |    0.0020              |   0.8592         |     0.7183      |
| 295               |       0.0009            |    0.0027              |   0.8733         |     0.7448      |
| **MEAN**          |       *0.0011*          |    *0.0047*            |   *0.8379*       |    *0.7323*     |

### *Model C: Decision Tree*
A [decision tree](http://scikit-learn.org/stable/modules/tree.html "Decision Trees") model offers an intuitive method to split the data.

The **benefits** of using a decision tree are: 
- Little computation required to perform classification on model
- Able to handle categorical and continuous variables
- Identify important features

The **weaknesses** of using a decision tree are: 
- Sensistivity to overfitting and underfitting data
- Bins may introduce bias
- May lack human reasoning or intuitive splitting
- Can be expensive for large datasets or for many features 
    - `cost = O(n^n)`


#### Tabular results for decision tree classifier:

| Training Set Size | Training Time | Prediction Time (test) | F1 Score (train) | F1 Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 195               |          0.0018         |         0.0002         |      1.0000      |     0.7302      |
| 195               |          0.0014         |         0.0002         |      1.0000      |     0.7259      |
| 195               |          0.0029         |         0.0003         |      1.0000      |     0.7534      |
| **MEAN**          |       *0.0018*          |    *0.0003*            |   *1.0000*       |    *0.7323*     |

### Model D: Logistic Regression

| Training Set Size | Training Time | Prediction Time (test) | F1 Score (train) | F1 Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 95               |          0.0025         |         0.0003         |      0.8346      |     0.7259      |
| 195               |          0.0019         |         0.0004         |      0.8333      |     0.7714      |
| 295               |          0.0039         |         0.0002         |      0.8421      |     0.7176      |
| **MEAN**          |       *0.0028*          |    *0.0003*            |   *0.8367*       |    *0.7383*     |

### Model E: Gaussian Naive Bayes

| Training Set Size | Training Time | Prediction Time (test) | F1 Score (train) | F1 Score (test) |
| :---------------: | :---------------------: | :--------------------: | :--------------: | :-------------: |
| 95               |          0.0022         |         0.0004         |      0.8387      |     0.7391      |
| 195               |          0.0013         |         0.0005         |      0.8417      |     0.7111      |
| 295               |          0.0015         |         0.0006         |      0.8131      |     0.7651      |
| **MEAN**          |       *0.0016*          |    *0.0003*            |   *0.8312*       |    *0.7384*     |


# Notes from results: 

Lowest mean training time: *Decision Tree*

Lowest mean prediction time for training: *Decision Tree*

Highest mean F<sub>1</sub> score for training: *SVC*

Lowest mean prediction time for testing: *Decision Tree, Logistic Regression*

Highest mean F<sub>1</sub> score for testing: *SVC*