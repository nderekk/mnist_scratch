Project: MNIST Pure MLP from Scratch in PyTorch

Description
-----------
This project is an educational implementation of a Multi-Layer Perceptron (MLP) built entirely from scratch to classify the MNIST dataset. While it utilizes PyTorch for fast tensor operations, it strictly avoids high-level modules like `torch.nn` and `torch.optim`. The goal of this project is to demonstrate the underlying math of deep learning, including custom forward passes, backpropagation, and weight updates.

Features
--------
* Built from Scratch: Custom implementations of linear layers, forward propagation, and backpropagation.
* Activation Functions: Custom Softmax and ReLU implementations.
* Weight Initialization: Xavier/Glorot initialization to mitigate vanishing gradients.
* Loss Function: Custom Cross-Entropy loss calculation.
* Optimization: Mini-batch gradient descent implemented manually.
* Evaluation & Visualization: Includes code to visualize the worst incorrect predictions, plot a Confusion Matrix, and generate a detailed classification report.

Architecture & Hyperparameters
------------------------------
* Input Layer: 784 neurons (28x28 flattened images)
* Hidden Layers: 128 neurons, 64 neurons (ReLU activations)
* Output Layer: 10 neurons (Softmax activation for 10 classes)
* Epochs: 5
* Learning Rate: 0.05
* Batch Size: 32

Results
-------
The model achieves an accuracy of approximately 97.20% on the MNIST test set of 10,000 images after just 5 epochs of training.

Requirements
------------
To run the Jupyter Notebook, you will need the following Python libraries installed:
* torch
* torchvision
* numpy
* matplotlib
* scikit-learn
* seaborn

Usage
-----
1. Clone the repository.
2. Open the `mnist_pure_mlp.ipynb` notebook in Jupyter or Google Colab.
3. Run the cells sequentially to download the data, train the custom network, and view the evaluation metrics and plots.
