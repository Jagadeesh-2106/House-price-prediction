# House-price-prediction
This project implements a linear regression model to predict housing prices in Boston based on selected features from the Boston Housing Dataset.

```markdown
# Boston Housing Price Prediction

## Project Overview
This project implements a linear regression model to predict housing prices in Boston based on selected features from the Boston Housing Dataset.

## Dataset
The dataset used for this project is the Boston Housing Dataset, which contains various attributes of houses in Boston and their median values (MEDV).

**Source:** `https://raw.githubusercontent.com/selva86/datasets/master/BostonHousing.csv`

### Features Used:
*   `rm`: average number of rooms per dwelling
*   `lstat`: percentage of lower status population
*   `ptratio`: pupil-teacher ratio by town

### Target Variable:
*   `medv`: median value of owner-occupied homes in $1000s

## Setup and Installation
To run this notebook, you will need the following Python libraries. You can install them using pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Code Structure
The project is organized into the following steps:
1.  **Import Libraries**: Essential libraries like pandas, numpy, matplotlib, seaborn, and scikit-learn are imported.
2.  **Load Dataset**: The Boston Housing dataset is loaded directly from a URL into a pandas DataFrame.
3.  **Display First Few Rows**: Prints the head of the DataFrame to inspect the data.
4.  **Check for Null Values**: Verifies if there are any missing values in the dataset.
5.  **Select Features and Target**: Defines the independent variables (`X`) and the dependent variable (`y`).
6.  **Split Dataset**: Divides the data into training and testing sets using `train_test_split`.
7.  **Create and Train Model**: A `LinearRegression` model is initialized and trained on the training data.
8.  **Make Predictions**: The trained model makes predictions on the test set.
9.  **Evaluate Model**: Calculates and prints the Root Mean Squared Error (RMSE) and R-squared score to assess model performance.
10. **Plot Actual vs. Prediction**: Visualizes the actual vs. predicted prices to understand the model's accuracy.

## Model Evaluation
The Linear Regression model was evaluated using the following metrics on the test set:
*   **RMSE (Root Mean Squared Error)**: Measures the average magnitude of the errors. A lower RMSE indicates a better fit.
*   **R2 Score (Coefficient of Determination)**: Represents the proportion of the variance in the dependent variable that is predictable from the independent variables. An R2 score closer to 1 indicates a better fit.

**Results:**
*   RMSE: 5.3453
*   R2 Score: 0.6478

## Usage
To run this project:
1.  Open the Jupyter notebook or Google Colab file.
2.  Run all cells in sequence.
3.  Observe the output for data inspection, model training, evaluation metrics, and the actual vs. predicted prices plot.

## Technologies Used
*   Python 3.x
*   pandas
*   numpy
*   matplotlib
*   seaborn
*   scikit-learn
```
