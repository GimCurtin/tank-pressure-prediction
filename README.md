# tank-pressure-prediction
ML regression project predicting blast pressure from industrial tank failure data. Compares Linear Regression, Gradient Boosting, Random Forest, and a Neural Network with automated tuning via Keras Tuner. Includes outlier removal, missing value imputation, and feature normalisation.



Dataset
The dataset was provided as part of a university assignment (COMP3010) and contains features describing industrial tank properties and sensor readings, with the target variable being pressure at the sensor location. The dataset files are not included in this repository as they were provided under a university licence.
Models Used

Linear Regression
Gradient Boosting Regressor (GBR)
Random Forest Regressor (RFR)
Neural Network (with automated hyperparameter tuning via Keras Tuner)

Preprocessing Pipeline

Outlier removal using IQR method
Mean imputation for missing values
Categorical encoding (Status column: Subcooled/Superheated)
Quantile Transformation (normal distribution output) for feature normalisation
Feature engineering: calculated tank Volume from dimensions

Technologies & Libraries

Python
scikit-learn
TensorFlow / Keras
Keras Tuner
pandas
NumPy
matplotlib
seaborn
scipy

How to Run

Open the notebook in Google Colab
Upload train.csv and test.csv when prompted
Run all cells in order

Notes
This was my first machine learning project, completed as part of a university unit (COMP3010). The focus was on exploring and comparing multiple regression approaches on the same dataset.
