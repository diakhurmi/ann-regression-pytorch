# ANN Regression using PyTorch

An implementation of an Artificial Neural Network (ANN) for solving a regression problem using PyTorch. This project focuses on building, training, validating, and evaluating a neural network for predicting continuous numerical values.

## Technologies Used
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Key Concepts
- Artificial Neural Networks using `nn.Module`
- Fully connected layers using `nn.Linear`
- Activation functions (ReLU)
- Forward propagation and backpropagation
- Loss calculation using Mean Squared Error (MSE)
- Model optimization using Adam
- Training and validation loops
- Model checkpointing using validation loss

## Model Architecture

A fully connected neural network consisting of an input layer, hidden layers, and an output layer for regression.

## Model Evaluation

The model's performance is evaluated using:

- **Mean Squared Error (MSE):** Measures prediction error.
- **R² Score:** Measures how well the model explains variations in the target variable.

## Project Structure

```text
ann-regression-pytorch/
│
├── ANN_Regression.ipynb
├── README.md
├── .gitignore
└── requirements.txt
```

## Key Learnings
- Implementing neural networks using PyTorch.
- Understanding epochs, batches, and gradient-based optimization.
- Monitoring training and validation loss.
- Evaluating regression model performance.
- Saving and loading trained model parameters.

## Future Improvements
- Experimenting with different network architectures.
- Hyperparameter tuning.
- Exploring regularization techniques.

---

**Project Type:** Minor Machine Learning Project  
**Domain:** Deep Learning | Supervised Learning  
**Framework:** PyTorch
