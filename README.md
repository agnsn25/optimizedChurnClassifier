🚀 AI PM Project: Optimized Customer Churn Prediction - Saving $207,496 in Annual Revenue

This project details the development and optimization of a machine learning classifier to proactively identify high-value customers at high risk of churning, enabling targeted retention campaigns to maximize Customer Lifetime Value (CLV).

💰 Quantifiable Business Impact

Deployment of this Optimized Logistic Regression model on the test set achieved the following results:
- Target Metric (F1-Score): ≈0.595 (Highest robust balance between Precision and Recall).
- True Positives Identified: 267 (Customers correctly flagged for retention efforts).
Estimated Annual Revenue Saved: $207,496 (Based on True Positives × Average Annual Customer Value).


🧠 Model Optimization & The PM Decision

We followed a rigorous ML workflow: 
- established a baseline 
- addressed class imbalance using SMOTE
- systematically optimized the best-performing models using GridSearchCV with 5-Fold Cross-Validation (CV).

Final Decision: Tuned Logistic Regression

Rationale - 
	- Tuned Logistic Regression had F1 ≈ 0.595.
	- Initial Logistic Regression had F1 ≈ 0.603. 
	- The Tuned Logistic Regression model was chosen for robustness. Optimization via CV ensures strong generalization to unseen data, prioritizing model stability over a marginal, potentially overfit score of the Initial Logistic Regression.


🔎 Model Interpretability and Actionable Insights

We used the model's coefficients to create a risk profile, allowing retention teams to understand the why behind the prediction.

	- We notice that InternetService being Fiber Optic has the highest positive correlation with Churn -> Customers with Fiber Optic are more likely to churn and form great target groups.
	- MonthlyCharges have the largest negative correlation with Churn. Higher monthly charges could signal commitment in the form of bundled services subscribed to, over time. -> Customers with High monthly charges are likely to continue due to trust built and higher cost to switch. 


Major Risk Factors (Positive Correlation / High Leverage for Churn):
	- InternetService_Fiber optic: The single highest risk factor, suggesting core dissatisfaction with the high-cost, high-speed service.

	- Phone Service, Streaming Movies, and TV: Customers paying for multiple extra services are highly vulnerable.

Major Protective Factors (Negative Correlation / High Leverage for Retention):

	- MonthlyCharges: The largest protective factor. After accounting for service type, high charges signal a strong, stabilizing financial commitment.

Lack of Swings: We noted that traditional metrics like Tenure and TotalCharges played surprisingly minor roles, suggesting their influence was absorbed by the highly correlated MonthlyCharges feature during the linear modeling process.


🛠 Technical Implementation
Data Source: Telco Customer Churn Dataset (Telco.csv).

Preprocessing: Handled missing values (TotalCharges imputation), scaled numerical data (StandardScaler), and used One-Hot Encoding for categorical features.

Tools/Libraries: pandas, scikit-learn, imblearn (SMOTE), GridSearchCV.

Reproduce This Analysis

To replicate the results, clone the repository and install the dependencies:
- git clone [YOUR GITHUB REPO URL]
- cd ai-pm-customer-churn-model
- pip install -r requirements.txt
- python churn_prediction.py



