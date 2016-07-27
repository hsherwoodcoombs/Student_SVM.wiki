# Model Tuning

SVMs have a benefit of which they are very malleable. That is, they can easily be adjusted through parameter settings to yield better results. 

In the SVM the decision boundary at work is separating the two classes: students who pass and those who fail. To better fit data and maximize the plane, we can test a variety of SVM parameters and call on `GridSearchCV` to run through them and find the optimal solution. 

The parameters I originally tested were: 

- `C: [1, 10, 100, 1000]`
- `gamma: [1e-3, 1e-2]`
- `kernel: [rbf, linear, sigmoid, poly]`
- 'degree: [0, 1, 2, 3]'

Evaluations showed rbf and linear kernels produced maximum results. I further began to tune my parameters further and focus in on an rbf kernel. 

My final parameter list after playing around: 

- `C: [1, 0.99, 1.0001, 1.0111111111111111111111111]`
- `gamma: [0.09, 0.009, 0.0999, 0.11, 0.1]`
- `kernel: [rbf]`

### The Best Estimator
Which resulted in the best estimator for my SVC selected by an exhaustive grid search: 

`Best estimator: SVC(C=1.01111111111, cache_size=200, class_weight=None, coef0=0.0,
  decision_function_shape=None, degree=3, gamma=0.09, kernel='rbf',
  max_iter=-1, probability=False, random_state=None, shrinking=True,
  tol=0.001, verbose=False)`

## Results of Tuned Model

- My tuned model achieved a **training** F<sub>1</sub> score of 0.9736 and a **testing** F<sub>1</sub> score of 0.8000. 
- While the F<sub>1</sub> score has **increased** from the untuned model by approximately 28%, the prediction and training time has **slowed** by approximately 39%