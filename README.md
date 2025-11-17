#Multivariable Linear Regression with Gradient Descent

Overview

This repository contains the implementation of a Multivariable Linear Regression model trained using the Gradient Descent optimization algorithm. The goal of this project is to model the relationship between a dependent variable (Salary) and two independent variables (Experience and Age) using vectorized computation techniques.

The linear model used for prediction is:


$$\hat{y} = m_1 x_1 + m_2 x_2 + c$$


Where $x_1$ is Experience, $x_2$ is Age, and $\hat{y}$ is the predicted Salary.

Project Files

Task1b Multivariable Regression.ipynb: The main Jupyter Notebook containing all the code, documentation blocks, and visualization required for the assignment.

Dataset

The model is trained on the publicly available Multiple Linear Regression Dataset sourced from Kaggle.

Source: Kaggle Dataset Link

Variables:

Independent Variables (Features, X): Experience (year), Age

Dependent Variable (Target, y): Salary

Methodology

The entire training process was implemented from scratch using numpy for core matrix operations, avoiding high-level libraries like scikit-learn for the core regression logic.

Key Steps:

Data Loading and Preprocessing: The semicolon-separated CSV file was loaded using Pandas. Feature scaling (Normalization) was applied to the independent variables to ensure efficient and stable convergence of the Gradient Descent algorithm. An intercept term (column of ones) was added to the feature matrix $X$.

Cost Function: The Mean Squared Error (MSE) cost function $J(\theta)$ was implemented to measure model performance.

Gradient Descent Implementation: The vectorized form of the Gradient Descent update rule was used to iteratively adjust the parameter vector $\theta = [c, m_1, m_2]^T$.

Training: The model was trained for 1000 epochs with a learning rate ($\alpha$) of 0.01.

Results and Performance

Final Parameters (for Scaled Data)

After 1000 epochs, the model converged to the following parameters:

Parameter

Symbol

Value

Intercept

$c$ ($\theta_0$)

4899.7885

Coefficient for Experience

$m_1$ ($\theta_1$)

1998.0439

Coefficient for Age

$m_2$ ($\theta_2$)

859.0714

Final Cost (Mean Squared Error)

The model achieved a low error rate, confirming successful convergence:

$$\text{Final MSE} = 538,623.98$$

Cost Convergence Plot

The plot below shows the rapid decrease in the Mean Squared Error (MSE) over the training epochs, confirming the stability and convergence of the Gradient Descent algorithm to the optimal parameters.

Setup and Running the Project

To run this project locally, ensure you have Python and Git installed, then follow these steps:

Clone the Repository:

git clone [https://github.com/ObMTHsTech/Multivariable-Linear-Regression-using-Gradient-Descent.git](https://github.com/ObMTHsTech/Multivariable-Linear-Regression-using-Gradient-Descent.git)
cd Multivariable-Linear-Regression-using-Gradient-Descent


Install Dependencies:

pip install numpy pandas matplotlib jupyter


Run the Notebook:

jupyter notebook


Open the Task1b Multivariable Regression.ipynb file in your browser to view the code, documentation, and results.
