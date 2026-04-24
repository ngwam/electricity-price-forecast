# Electricity Price Forecasting Project
# Overview
This project focuses on analysing and forecasting electricity prices using historical energy market data. The aim is to understand how factors such as system load, wind production, and calendar effects influence electricity price movements over time.

The project includes data cleaning, feature engineering, exploratory analysis, and a machine learning model to predict electricity prices.

# Dataset
The dataset contains historical electricity market information including:

- Date and time of observation  
- Electricity price  
- System load  
- Wind energy production  
- Temperature  
- CO2 intensity  
- Holiday information  
# Project Steps

 1. Data Cleaning
- Converted time column into proper datetime format  
- Handled missing values  
- Converted numerical columns from text to numeric types  

 2. Feature Engineering
- Extracted year, month, day, and weekday from datetime  
- Created lag features to capture past price behaviour  
- Encoded holiday information into numerical format  

3. Exploratory Data Analysis
- Analysed electricity price trends over time  
- Compared price with system load and wind production  
- Identified seasonal and daily patterns  
 4. Model Building
- Used Random Forest Regressor  
- Trained on historical time-based splits  
- Included lag features and energy variables  

5. Evaluation
Model performance:

- MAE: 8.43  
- RMSE: 22.30  
- R² Score: 0.59  

The model captures general trends but struggles with sudden price spikes.



# Key Insights
- Electricity prices are strongly influenced by system demand  
- Higher wind production tends to reduce prices  
- Sudden spikes are difficult to predict using only historical patterns  
- Time-based features improve prediction quality  

# Tools Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

# Future Improvements
- Include weather-related external datasets  
- Try advanced models such as XGBoost or LSTM  
- Improve feature engineering with longer time lags  
- Build a forecasting dashboard for visual analysis  

