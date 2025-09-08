# Customer Satisfaction Prediction

## Project Overview
This project focuses on predicting customer satisfaction using historical support ticket data. It involves analyzing factors that influence customer satisfaction and building a machine learning model to predict satisfaction levels. The insights from this project can help businesses improve customer support and make data-driven decisions.

## Project Details
- **Domain:** Data Science / Customer Support Analytics  
- **Difficulty Level:** Advanced  
- **Languages & Tools:** Python, SQL, Excel, Jupyter Notebook, VS Code  
- **Machine Learning Model:** Random Forest Classifier  

## Dataset
The dataset contains customer support tickets for various tech products. It includes features like:  
- Ticket ID, Customer Name, Email, Age, Gender  
- Product Purchased, Date of Purchase  
- Ticket Type, Subject, Description, Status, Resolution  
- Ticket Priority, Channel, First Response Time, Time to Resolution  
- Customer Satisfaction Rating (1–5)  

### Use Cases
- Customer Support Analysis  
- Customer Satisfaction Prediction  
- Ticket Resolution Time Prediction  
- Customer Segmentation  
- Recommender Systems for support solutions  

## Steps Implemented
1. **Data Preprocessing:** Handled missing values and encoded categorical variables.  
2. **Exploratory Data Analysis (EDA):** Analyzed ticket trends, customer demographics, ticket types, priorities, and product purchase patterns.  
3. **Feature Engineering:** Selected relevant features and prepared target variable.  
4. **Model Building:** Trained a Random Forest Classifier to predict customer satisfaction.  
5. **Model Evaluation:** Evaluated using accuracy, classification report, confusion matrix, and feature importance.  
6. **Visualization:** Created plots for trends, distributions, and feature importance, with all plots saved automatically.  
7. **Conclusion:** Summarized key insights from the analysis and model results.  
8. **Next Steps / Future Enhancements:** Suggested model improvements, additional ML models, NLP analysis, and deployment possibilities.  

## Folder Structure
Customer_Satisfaction_Prediction/
│
├─ data/ # Dataset CSV files
├─ plots/ # All generated plots
├─ customer_satisfaction.ipynb # Jupyter Notebook with code and analysis
└─ README.md # Project documentation



## Key Insights
- Common customer issues include Refund requests, Software bugs, and Product compatibility.  
- Ticket trends show periods of high support demand.  
- Customer demographics impact satisfaction levels and product preferences.  
- Random Forest model identifies the most important features affecting satisfaction.  

## Future Enhancements
- Try other ML models like XGBoost or Gradient Boosting.  
- Hyperparameter tuning to improve accuracy.  
- NLP analysis on ticket descriptions for automated ticket categorization or sentiment analysis.  
- Deploy as a web app to predict customer satisfaction in real-time.  

## References
- [Random Forest Classifier Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)  
- [Handling Missing Data in Pandas](https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html)  
- [Feature Scaling with StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.pr