# moonnet

<p align="center">
  <img src="assets/centered-white-dog.jpg" alt="A fluffy white Pomeranian facing the camera, with its face centered" width="900">
</p>

A small neural network, two interleaving moons, and gradients built from scratch. This project walks through binary classification with a local implementation of `micrograd`, from individual scalar operations to a learned decision boundary.

## The notebook

The notebook [MLP_binary_classifier.ipynb](MLP_binary_classifier.ipynb) provides a full demo of training an MLP binary classifier with two hidden layers. This is achieved by initializing a neural net from the `micrograd.nn` module, implementing a simple SVM "max-margin" binary classification loss, and using an SGD-style parameter update for optimization.

Using two 16-node hidden layers, the network learns the following decision boundary on the moons dataset:

<p align="center">
  <img src="assets/decision-boundary.png" alt="Learned decision boundary separating the two classes in the moons dataset" width="700">
</p>

The dots are the labeled examples; the background colors show the model's predicted classes across the input space. The image above is exported from the notebook's saved output.

<sub>Reference: [Andrej Karpathy's micrograd](https://github.com/karpathy/micrograd).</sub>