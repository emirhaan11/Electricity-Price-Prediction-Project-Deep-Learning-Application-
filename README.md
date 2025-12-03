# Electricity Price Prediction Project (Deep Learning Application) 

My goal was to build a model that predicts future electricity prices using historical data (wind speed, system load, previous prices, etc.).

## About the Project
In this study, I created an Artificial Neural Network (ANN) model using TensorFlow and Keras. I implemented data cleaning, normalization, and Feature Engineering steps.
- **What I did:** 
  - Cleaning unnecessary columns from the dataset.
  - Compressing data between 0 and 1 (MinMaxScaler).
  - Lag Features: I added the price from the previous hour and the previous day as new columns to give the model "memory."
  - Used Dropout and EarlyStopping to prevent Overfitting.

## Results and Observations
The model generally makes reasonable predictions when prices follow a normal trend. However, I observed the following during the process:
1. General Trend: The model successfully captures the general trend and normal fluctuations of electricity prices.
2. Sudden Spikes (Volatility): The model cannot fully capture points where electricity prices suddenly shoot up (spikes). It usually tends to make more "average" and safe predictions.
3. Large Differences: In some predictions, there are still significant differences between the real value and the estimated value. The error rate remains high, especially for outliers in the dataset.

The model reached a stable state with the following metrics during training:
- Training Loss (Huber): ~0,0005
- Validation Loss (Huber): ~0,0002
- Mean Absolute Error (MAE): ~0.02

## Technologies Used
- Python
- Pandas & NumPy
- TensorFlow / Keras
- Scikit-Learn
- Matplotlib

