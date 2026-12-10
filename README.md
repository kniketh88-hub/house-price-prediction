House Price Prediction using Linear Regression

Project Overview

This project uses Machine Learning to predict median house values in California using Multiple Linear Regression.

It uses the California Housing Dataset from Scikit-learn to train and evaluate a regression model based on various housing and geographical features.

Dataset

- Dataset: California Housing Dataset
- Total Samples: 20,640
- Features: 8
- Target: MedHouseVal (Median House Value)

Features Used

- MedInc – Median Income
- HouseAge – Median House Age
- AveRooms – Average Rooms
- AveBedrms – Average Bedrooms
- Population – Population
- AveOccup – Average Occupancy
- Latitude – Geographic Latitude
- Longitude – Geographic Longitude

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Machine Learning Workflow

1. Load the California Housing Dataset.
2. Perform data exploration and preprocessing.
3. Split the dataset into training and testing sets (80/20).
4. Apply StandardScaler for feature scaling.
5. Train a Multiple Linear Regression model.
6. Evaluate the model using different regression metrics.
7. Perform 5-fold Cross-Validation.
8. Compare the model against a Dummy Regressor baseline.
9. Visualize predictions and model performance.

Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- 5-Fold Cross-Validation R² Score

A Dummy Regressor is also used as a baseline for comparison.

Visualizations

The project includes:

- House Value Distribution
- Feature Correlation Heatmap
- Actual vs Predicted Values
- Residual Plot
- Standardized Feature Coefficients

Project Structure

house-price-prediction/
│
├── house_price_prediction.ipynb
├── requirements.txt
└── README.md

How to Run

1. Clone this repository:

git clone https://github.com/kniketh88-hub/house-price-prediction.git

2. Navigate to the project folder:

cd house-price-prediction

3. Install the required libraries:

pip install -r requirements.txt

4. Launch Jupyter Notebook:

jupyter notebook

5. Open "house_price_prediction.ipynb" and run the cells.

Future Improvements

- Experiment with other regression algorithms.
- Perform hyperparameter tuning.
- Improve prediction accuracy.
- Build a simple web application for house price prediction.

Author

Niketh

GitHub: "@kniketh88-hub" (https://github.com/kniketh88-hub)
