🍽️ Tip Prediction: Linear Regression Analysis
1. Project Objective

The goal of this project is to predict the tip amount a waiter will receive based on various factors such as the total bill, party size, and time of day. This is a Regression problem using the classic tips dataset.
2. Data Exploration & Preprocessing
Exploratory Data Analysis (EDA)

    Target Variable: The tip amount was visualized against total_bill, revealing a strong positive linear relationship.

    Missing Values: A sanity check confirmed the dataset was clean with zero missing values.

Data Processing

    Categorical Encoding: Converted categorical features (sex, smoker, day, time) into numerical format using One-Hot Encoding (pd.get_dummies), expanding the dataset for machine learning compatibility.

    Correlation Analysis: Generated a correlation matrix to identify key drivers of tip amount.

        Strongest Predictor: total_bill (0.68 correlation).

        Secondary Predictor: size (0.49 correlation).

3. Machine Learning Model

A Linear Regression model was selected due to the clear linear trend observed in the data.

    Features Selected: total_bill (as the primary driver).

    Train-Test Split: The data was split 80/20 to ensure the model was evaluated on unseen data.

4. Results & Evaluation

The model's performance was evaluated using Mean Absolute Error (MAE) and R-Squared (R²) score.
Metric	Score	Interpretation
MAE	$0.62	On average, the model's prediction is within 62 cents of the actual tip.
R² Score	0.54	The model explains 54% of the variance in tip amounts based on the bill alone.
Conclusion

The analysis confirms that the total bill amount is the single most reliable predictor of tipping behavior. While the model is effective for general estimation (within ~$0.60 error), tipping contains inherent human randomness that simple linear factors cannot fully capture.
