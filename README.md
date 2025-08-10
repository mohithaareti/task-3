# task-3
# Housing Price Prediction using Linear Regression

## Overview
This project predicts house prices based on features like area, number of bedrooms, bathrooms, etc. 
We use a machine learning algorithm called **Linear Regression**.

## Steps
1. **Import and Preprocess Data**:
   - Load the CSV file containing housing data.
   - Convert non-numeric (categorical) columns like 'mainroad' or 'furnishingstatus' into numbers using encoding.

2. **Split Data**:
   - We divide the data into two parts:
     - **Training set** (80%): used to teach the model.
     - **Test set** (20%): used to check how well the model works.

3. **Train the Model**:
   - Use **Linear Regression** from scikit-learn to learn the relationship between features (e.g., area, bedrooms) and price.

4. **Evaluate the Model**:
   - **MAE (Mean Absolute Error)**: average of absolute errors. Lower is better.
   - **MSE (Mean Squared Error)**: average of squared errors. Lower is better.
   - **R² Score**: how well the model explains the data. Closer to 1 is better.

5. **Plot the Regression Line**:
   - Show the relationship between area and price for both actual and predicted values.

## Interpretation of Coefficients
- Each coefficient shows how much the price changes when that feature increases by 1 (while others stay the same).
- Example: If the coefficient for 'area' is 235.96, then for every extra square foot, price increases by ₹235.96 (approx).
