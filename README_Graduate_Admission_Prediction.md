# Graduate Admission Prediction using Artificial Neural Networks

## Project Overview

This project uses an Artificial Neural Network (ANN) to predict graduate
admission chances based on student-related features. It is a
**regression** problem because the model predicts a numerical value.

The dataset was sourced from Kaggle.

## Objective

To build and evaluate a neural-network regression model that estimates
admission chances from the available input features.

## Dataset

-   **Source:** Kaggle
-   **Dataset:** Graduate Admission (Graduate Admission 2)
-   **Target:** Chance of Admit
-   **Dataset link:** \[Add your Kaggle dataset URL\]

> Confirm the exact target-column spelling and dataset version used in
> your notebook.

## Technologies and Libraries

-   Python
-   Pandas and NumPy
-   Scikit-learn
-   TensorFlow
-   Keras
-   Matplotlib / Seaborn (if used)

## Workflow

1.  Load the Kaggle dataset.
2.  Inspect columns, data types, and relevant features.
3.  Separate the target variable (`Chance of Admit`) from the input
    features.
4.  Split the data into training and testing sets.
5.  Apply feature scaling where required.
6.  Build and compile the ANN regression model.
7.  Train the model and evaluate its predictions.

## ANN Concepts Practiced

-   Revisiting Machine Learning fundamentals.
-   Train-test split and standard scaling.
-   Sequential model construction.
-   Dense layers, neurons, weights, and biases.
-   Understanding model summary and trainable parameters.
-   Selecting a regression loss function and optimizer.
-   Training with epochs and validation split.

## Model and Evaluation

-   **Problem type:** Regression
-   **Model:** Artificial Neural Network (ANN)
-   **Reported R² score:** **81%**
-   **Target variable:** `Chance of Admit`
-   **Train-test split:** \[Add the exact split, e.g. 80:20\]
-   **Loss function:** \[Add the loss used\]
-   **Optimizer:** \[Add the optimizer used\]
-   **Epochs:** \[Add the number of epochs\]
-   **Validation split:** \[Add the value used\]

**Note:** The reported 81% is an R² score, not classification accuracy.

## Key Learning

This project helped me understand how an ANN can be applied to a
regression task, where the output is a continuous numerical prediction
rather than a class label.

Along with training and evaluating the model, my goal was to understand
the ANN workflow more clearly and strengthen the mathematical foundation
needed for Forward Propagation and Backpropagation.

## How to Run

1.  Clone or download this repository.
2.  Open the notebook (`.ipynb`) in Jupyter Notebook, Google Colab, or
    Kaggle.
3.  Download the dataset from the Kaggle link above and place it in the
    path expected by the notebook.
4.  Run the notebook cells in order.

## Repository Contents

-   `notebook.ipynb` --- project notebook
-   `dataset.csv` --- dataset file (if redistribution is permitted)
-   `README.md` --- project documentation

## Dataset License

Check the original Kaggle dataset's license and terms before including
dataset files in this repository.

## Future Improvements

-   Experiment with the number of layers and neurons.
-   Compare regression metrics such as MAE, MSE, and RMSE.
-   Examine actual-versus-predicted values and residuals.
