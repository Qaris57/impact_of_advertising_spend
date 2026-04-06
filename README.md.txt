Advertising Spend Impact on Revenue Prediction
📌 Overview

This project analyzes the relationship between advertising expenditure and company revenue using data analytics and machine learning techniques. The goal is to develop a predictive model that helps businesses understand how different advertising channels contribute to sales and optimize their marketing strategies.

🎯 Objectives
Analyze the relationship between advertising spend and revenue
Identify the most effective advertising channels
Build a multiple linear regression model for revenue prediction
Evaluate model performance using standard metrics
❓ Problem Statement

Businesses invest heavily in advertising across platforms such as TV, radio, social media, and print. However:

The contribution of each channel to revenue is often unclear
Budget allocation is inefficient
Decisions are frequently based on intuition rather than data

This project addresses these issues by providing a data-driven predictive solution.

📂 Dataset
Source: Kaggle Advertising Dataset
Features:
TV – Television advertising spend
Radio – Radio advertising spend
Social Media – Digital advertising spend
Newspaper – Print advertising spend
Target:
Sales – Company revenue
🧠 Methodology
Data preprocessing and exploration
Statistical analysis of advertising channels
Model development using Multiple Linear Regression
Model Formula
𝑆
𝑎
𝑙
𝑒
𝑠
=
𝛽
0
+
𝛽
1
(
𝑇
𝑉
)
+
𝛽
2
(
𝑅
𝑎
𝑑
𝑖
𝑜
)
+
𝛽
3
(
𝑆
𝑜
𝑐
𝑖
𝑎
𝑙
𝑀
𝑒
𝑑
𝑖
𝑎
)
+
𝛽
4
(
𝑁
𝑒
𝑤
𝑠
𝑝
𝑎
𝑝
𝑒
𝑟
)
+
𝜖
Sales=β
0
	​

+β
1
	​

(TV)+β
2
	​

(Radio)+β
3
	​

(SocialMedia)+β
4
	​

(Newspaper)+ϵ
🛠️ Tools & Technologies
Python
Pandas & NumPy
Matplotlib / Seaborn
Scikit-learn
📈 Model Evaluation

The model is evaluated using:

Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score (Coefficient of Determination)
🔍 Key Insights
Advertising has a measurable impact on revenue
Some channels contribute more significantly than others
Data-driven decisions improve marketing ROI
✅ Expected Outcomes
A reliable model for predicting revenue based on ad spend
Insights into optimal budget allocation
A decision-support tool for marketing strategy