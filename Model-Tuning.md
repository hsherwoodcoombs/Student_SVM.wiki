# Model Tuning

SVMs have a benefit of which they are very malleable. That is, they can easily be adjusted through parameter settings to yield better results. 

In the SVM the decision boundary at work is separating the two classes: students who pass and those who fail. To better fit data and maximize the plane, we can test a variety of SVM parameters and call on `GridSearchCV` to run through them and find the optimal solution. 

The parameters I originally tested were: 

- `C: [1, 10, 100, 1000]`
- `gamma: [1e-3, 1e-2]`
- `kernel: [rbf, linear, sigmoid, poly]`
- `degree: [0, 1, 2, 3]`

Evaluations showed rbf and linear kernels produced maximum results. I further began to tune my parameters further and focus in on an rbf kernel. 

My final parameter list after playing around: 

- `C: [1, 0.99, 1.0001, 1.0111111111111111111111111]`
- `gamma: [0.09, 0.009, 0.0999, 0.11, 0.1]`
- `kernel: [rbf]`

### The Best Estimator
Which resulted in the best estimator for my SVC selected by an exhaustive grid search: 

`Best parameters: {'kernel': 'rbf', 'C': 1, 'gamma': 0.07455550011}`

`Best estimator: SVC(C=1, cache_size=200, class_weight=None, coef0=0.0,
  decision_function_shape=None, degree=0, gamma=0.07455550011,
  kernel='rbf', max_iter=-1, probability=False, random_state=None,
  shrinking=True, tol=0.001, verbose=False)`

## Results of Tuned Model
**Final training** F<sub>1</sub> score: 0.9559


**Final testing** F<sub>1</sub> score: 0.7945


## Conclusion

- The training F<sub>1</sub> score has **increased** from the untuned model by approximately 14% indicating a stronger fit. The number showed little moved between training set sizes as well. 
- The training time of the model has also **increased** significantly. Approximately 85%.
- The prediction for training and testing **decreased** significantly under a training set size of 200. This could indicate a lag in performance between sample sizes. However, the model performed strongly with a training set size of 300 so it doesn't seem too concerning. 
- As the sample size grew, the test F<sub>1</sub> increased. This bodes well for a large dataset. 

Overall, the tuned model outperformed the untuned one. Adjusting the parameters (gamma, C, and kernel) proved beneficial. The final F<sub>1</sub> indicated a strong fit to the data. The model achieved a **training set accuracy** of 0.9367 and a **test set accuracy** of 0.6842. These are strong numbers indicating a strong prediction for the classification of a student's success. 