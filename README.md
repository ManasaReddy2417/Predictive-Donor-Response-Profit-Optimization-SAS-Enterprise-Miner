Predictive Donor Analytics & Profit Optimization using SAS Enterprise Miner

This project focuses on improving the effectiveness of a non-profit organization’s direct marketing campaign by applying predictive analytics techniques using SAS Enterprise Miner. The primary objective of the project was to identify individuals who are most likely to donate and to estimate the expected donation amount, enabling the organization to optimize its marketing strategy and maximize net profit.

The dataset used in this project contained historical information about previous donors, including demographic variables, past donation behavior, and other attributes that could influence donation decisions. Initially, Exploratory Data Analysis (EDA) was performed to understand the structure of the data, identify relationships between variables, and determine the most important predictors of donation behavior. Techniques such as correlation analysis, variable worth analysis, and scatter plots were used to identify key variables like previous gift amount and donation frequency that strongly influence donation amounts.

After data exploration, the dataset was prepared for modeling through data partitioning, feature scaling, and normalization to ensure that machine learning algorithms performed effectively. The data was divided into training, validation, and testing datasets to ensure proper model evaluation and avoid overfitting.

Multiple classification models were developed to predict whether a donor would respond to a marketing campaign. These models included Logistic Regression, Decision Trees, Neural Networks, K-Nearest Neighbors (KNN), and Random Forest. The models were evaluated using metrics such as misclassification rate and confusion matrices to determine their effectiveness in identifying potential donors.

In addition to classification, regression models were developed to predict the expected donation amount for individuals who were likely to donate. The regression models were evaluated using Average Squared Error and model accuracy to determine the best-performing approach.

Among all the models tested, Random Forest achieved the best performance for donor classification, while Neural Network models provided strong results for predicting donation amounts. Using these models, the organization can target high-probability donors instead of sending mail to all previous contacts. This targeted strategy helps reduce unnecessary marketing costs, improve response rates, and maximize the overall profitability of fundraising campaigns.

This project demonstrates how machine learning and predictive analytics in SAS can be applied to real-world marketing problems to support data-driven decision making and improve business outcomes.
