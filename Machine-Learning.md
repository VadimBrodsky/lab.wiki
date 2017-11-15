## Definition of Machine Learning

Older informal definition:

> Machine Learning: A Field of study that gives computers the ability to learn without being explicitly programmed.
Arthur Samuel (1959)


Modern definition:

> Well-posed Learning Problem: A computer program is said to _learn_ from experience E with respect to some task T and some performance P, if its performance on T, as measured by P, improves with experience E.
Tom Mitchell (1998)

Example: playing checkers:
- E = the experience of playing many games of checkers
- T = the task of playing checkers.
- P = the probability that the program will win the next game.


## Types of Machine Learning Algorithms:
- Supervised learning - teach the computer to do something
- Unsupervised learning - let the computer to learn by itself
- Reinforcement learning
- Recommender systems


## Supervised Learning - right answers given

In supervised learning, we are given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output.

Can scale up to infinite number of input features or properties.

Supervised learning problems categories:
- *Regression problem*: trying to predict results within a continuous output (price), map input variables to some continuous function.
- *Classification problem*: trying to predict results in a discrete output (0 or 1). map input variables into discrete categories.


## Unsupervised Learning - no right answers or labels given

Unsupervised learning approaches problems with little or no idea what our results should look like. Derive structure from data where not necessarily know the effect of the variables. No feedback based on the prediction results.

- *Clustering*: Derive structure that the data based on relationships among the variables in the data. Finds a way to automatically create group that are somehow similar or related by different variable.
- *Non-clustering*: The "Cocktail Party Algorithm", find structure in a chaotic environment. (i.e. identifying individual voices and music from a mesh of sounds).


## Model Representation - Linear regression with one variable

Description of a supervised learning problem more, given a training set, to learn a function h : X → Y so that h(x) is a “good” predictor for the corresponding value of y.

Notation:
- *m* - number of training examples, training set
- *x*'s' - input variable / feature
- *y*'s' - output variable / feature
- *x,y*  - one training set example
- *x^(i),y^(i)* - ith training example

Training Set => 
 |> Learning Algorithm, x
 |> h (hypothesis function)
 |> Estimated value of y
 
h maps from x's to y's

#### Linear regression with one variable x
Also called univariate linear regression

Choose `/theta_0`, `/theta_1` so that `h_/theta(x)` is close to `y` for our training set `(x,y)`

![hypothesis function](http://chart.apis.google.com/chart?cht=tx&chl=h_%5Ctheta%20%3D%20%5Ctheta_0%20%2B%20%5Ctheta_1x)

```tex
h_\theta = \theta_0 + \theta_1x
```

#### Cost function
Also called squared error function

Measure the accuracy of the hypothesis function. This takes an average difference of all the results of the hypothesis with inputs from x's and the actual output y's.

![cost funcion](http://chart.apis.google.com/chart?cht=tx&chl=J(%5Ctheta_0%2C%20%5Ctheta_1)%20%3D%20%5Cfrac%20%7B1%7D%7B2m%7D%20%5Cdisplaystyle%20%5Csum%20_%7Bi%3D1%7D%5Em%20%5Cleft%20(%20%5Chat%7By%7D_%7Bi%7D-%20y_%7Bi%7D%20%5Cright)%5E2%20%3D%20%5Cfrac%20%7B1%7D%7B2m%7D%20%5Cdisplaystyle%20%5Csum%20_%7Bi%3D1%7D%5Em%20%5Cleft%20(h_%5Ctheta%20(x_%7Bi%7D)%20-%20y_%7Bi%7D%20%5Cright)%5E2%0A)

```tex
J(\theta_0, \theta_1) = \frac {1}{2m} \displaystyle \sum _{i=1}^m \left ( \hat{y}_{i}- y_{i} \right)^2 = \frac {1}{2m} \displaystyle \sum _{i=1}^m \left (h_\theta (x_{i}) - y_{i} \right)^2
```
- it is `{1}\over{2}\bar{x}` where `\bar{x}` is the mean of the squares of `h_\theta(x_i) - y_i`
- or the difference between the predicted value and the actual value

The objective is to get the best possible line. The best possible line is the average squared vertical distances of the scattered points from the line will be the least. Ideally, the line should pass through all the points of our training data set. Value of `J(\theta_0, \theta_1)` will be 0. Try to minimize the cost function.



### Resources

- [Deep Learning](https://www.deeplearning.ai/)
- [Machine Learning Stanford](https://www.coursera.org/learn/machine-learning)
- [Mahine Learning Nano Degree](https://www.udacity.com/course/machine-learning-engineer-nanodegree--nd009)
- [Super Harsh Guide to Machine Learnig](https://www.reddit.com/r/MachineLearning/comments/5z8110/d_a_super_harsh_guide_to_machine_learning/)
- [Open AI Gym](https://github.com/openai/gym)
- [Octave Docker Image](https://hub.docker.com/r/compdatasci/octave-desktop/)
- [Tex functions](https://khan.github.io/KaTeX/function-support.html#annotation)
- [Tex Formula Editor](http://atomurl.net/math/)
