## Implementing a Neural Network From Scratch Using NumPy

Inspiration for this project came from Dr Felix Koehler who provides an extremely useful range of resources and learning material for Machine Learning enthusiasts / professionals. Available at https://www.youtube.com/@MachineLearningSimulation 

The following project utilizes only Python and NumPy to implement the full neural network algorithm. Weights are initialized according to the [Xavier-Glorot initialization scheme](https://proceedings.mlr.press/v9/glorot10a/glorot10a.pdf). Biases are zero initialized. Forward pass is implemented using pure Python. The backwards pass / auto-differentiation is implemented using Python and NumPy, according to the vJp / pullback rules (also adjoints) for each respective node in the computational graph. 

The architecture used is a simple MLP with 4 hidden layers. Each layer computes a linear weighted combination (including a bias term) and then applies a non-linear activation (sigmoid). The model hyper-paramters may easily be changed and the data / function which the NN is trained on may also be altered to the project viewers discretion. 
