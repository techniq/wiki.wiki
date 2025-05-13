## Algorithms

### Linear and Polynomial Regression
- Draw best fitting line
  - Can also be a circle, parabola, curve, ...
- Example: guess price of house based on sq. footage and prices of other houses

### Least Squares
- https://en.wikipedia.org/wiki/Least_squares
- [Where did the least-square come from?](https://towardsdatascience.com/where-did-the-least-square-come-from-3f1abc7f7caf)
- [regression-js](https://github.com/tom-alexander/regression-js)
  - https://bl.ocks.org/daluu/5bb59ef3f3fed3de227535da367649ba
- d3-regression
  - https://github.com/harrystevens/d3-regression
  - [Introducing d3-regression](https://observablehq.com/@harrystevens/introducing-d3-regression)
- d3 examples
  - [Interactive Linear Regression](http://bl.ocks.org/easadler/edae96ae440aa0361a4d#leastsquares.js)
  - [Plotting a trendline with D3.js](http://bl.ocks.org/benvandyke/8459843)
    - [Least Squares Fit](http://bl.ocks.org/tommyogden/f416a5c27971908845a9)
  - [Creates linear regression data for use in d3.js](https://gist.github.com/pmkroeker/6b890305b3a17b3dd70521ec19d90a52)


### Logistic Regression
- Example: Acceptance at a University
- Single slice

### Neural Network
- Multiple slices

#### Videos
- [A friendly introduction to Deep Learning and Neural Networks](https://www.youtube.com/watch?v=BR9h47Jtqyw)
- [A friendly introduction to Convolutional Neural Networks and Image Recognition](https://www.youtube.com/watch?v=2-Ol7ZB0MmU)

### Naive Bayes Algorithm
- Looking at previuos data
- Example: detect spam emails
  - Look at word cheap - 80% probable
  - Spelling mistake - 70%
  - Missing title - 90%

### Decision tree
- Example: recommending apps

### Gradient descent

### Linear optimization
- Find the line that maximizes the distance between boundary points

### Support Vector Machine

### Kernel Trick
- Add a "z-axis", same as curved line (xy)
  - To separate `xy = 0` and `xy = 2`, `xy = 1` or `y = 1/x`

### Support Vector Machine Kernel Trick
- Moving items up/down and draw a line

### K-Means Clustering
- Example: optimal place for pizza parlors based on location of pizza eaters
  - Pick 3 random locations, color each house closest to locations, the move parlor to center of those colors.  Reclassify houses and recenter, ...

### Hierarchical Clustering
- Example: Determine number of parlors needed to service houses
  - If 2 houses are close, they should be served by the same pizza parlor
    - Continue grouping closest houses, join groups, until maximum distance is reached

## Articles
- [A visual introduction to machine learning](http://www.r2d3.us/visual-intro-to-machine-learning-part-1/)
- [Model Tuning and the Bias-Variance Tradeoff](http://www.r2d3.us/visual-intro-to-machine-learning-part-2/)

## Videos
- [A Friendly Introduction to Machine Learning](https://www.youtube.com/watch?v=IpGxLWOIZy4)
- [Data Science for Beginners video 1: The 5 questions data science answers](https://docs.microsoft.com/en-us/azure/machine-learning/machine-learning-data-science-for-beginners-the-5-questions-data-science-answers)
  - Question 1: Is this A or B? uses classification algorithms
  - Question 2: Is this weird? uses anomaly detection algorithms
  - Question 3: How much? or How many? uses regression algorithms
  - Question 4: How is this organized? uses clustering algorithms
  - Question 5: What should I do now? uses reinforcement learning algorithms
- [Microsoft Developers Network - Machine Learning](https://www.youtube.com/watch?v=yImW_pN6Vhk)
- [AI School](https://aischool.microsoft.com/learning-paths?wt.mc_id=AID642788_EML_5311968)
- [A friendly introduction to Recurrent Neural Networks](https://www.youtube.com/watch?v=UNmqTiOnRfg)
- [A friendly introduction to Convolutional Neural Networks and Image Recognition](https://www.youtube.com/watch?v=2-Ol7ZB0MmU)
- [Machine Learning: Testing and Error Metrics](https://www.youtube.com/watch?v=aDW44NPhNw0)
- [A friendly introduction to Deep Learning and Neural Networks](https://www.youtube.com/watch?v=BR9h47Jtqyw)

## Azure Machine Learning
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/machine-learning/)
- [Documentation](https://docs.microsoft.com/en-us/azure/machine-learning/)
- [Azure ML cheat sheet mini site](http://azuremlsimpleds.azurewebsites.net/simpleds/)
- [Diving deep into what’s new with Azure Machine Learning](https://azure.microsoft.com/en-us/blog/diving-deep-into-what-s-new-with-azure-machine-learning/)

## TensorFlow
- [Home](https://www.tensorflow.org/)
- [tensorflow-js-playground](https://github.com/brysgo/tensorflow-js-playground)

### Videos
- [6.1: Introduction to TensorFlow.js - Intelligence and Learning](https://www.youtube.com/watch?v=Qt3ZABW5lD0)
- [6.2: TensorFlow.js: Tensors - Intelligence and Learning](https://www.youtube.com/watch?v=D-XzAeVvMkg)
- [6.3: TensorFlow.js: Variables & Operations - Intelligence and Learning](https://www.youtube.com/watch?v=KzWF_wzx9PU)
- [6.4: TensorFlow.js: Memory Management - Intelligence and Learning](https://www.youtube.com/watch?v=FbSlrm2GmC8)
- [6.5: TensorFlow.js: Layers API Part 1 - Intelligence and Learning](https://www.youtube.com/watch?v=F4WWukTWoXY)
- [Coding Challenge #104: Linear Regression with TensorFlow.js](https://www.youtube.com/watch?v=dLp10CFIvxI)
- [Coding Challenge #105: Polynomial Regression with TensorFlow.js](https://www.youtube.com/watch?v=tIXDik5SGsI)
- [Coding Challenge #106: XOR Problem with TensorFlow.js](https://www.youtube.com/watch?v=N3ZnNa01BPM)

### Examples
- [D3 graph controlled with the camara (TensorFlow.JS with posenet)](https://github.com/aralroca/posenet-d3)
- [How to build a Teachable Machine with TensorFlow.js](https://beta.observablehq.com/@nsthorat/how-to-build-a-teachable-machine-with-tensorflow-js)

## Prophet
- https://facebook.github.io/prophet/

## What-If
- [The What-If Tool: Code-Free Probing of Machine Learning Models](https://ai.googleblog.com/2018/09/the-what-if-tool-code-free-probing-of.html?m=1)
- https://pair-code.github.io/what-if-tool/

## Other
- [Attacking Machine Learning with Adversarial Examples](https://blog.openai.com/adversarial-example-research/)
- [UCI Machine Learning Repository (Datasets)](https://archive.ics.uci.edu/ml/index.php)
- [Machine Learning cheatsheets for Stanford's CS 229](https://github.com/afshinea/stanford-cs-229-machine-learning)
- [Common mistakes when carrying out machine learning and data science](https://www.kdnuggets.com/2018/12/common-mistakes-data-science.html)