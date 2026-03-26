# Predicting Customer Response to Marketing Campaigns

**Author:** Sampath Lakshmanan

## Executive Summary
This project analyzes customer demographics and purchasing behavior to predict whether a customer will respond to a marketing campaign. Several machine learning models were evaluated. XGBoost (with SMOTE and tuning) provided the best balance between precision and recall, making it the most effective model for identifying potential responders in an imbalanced dataset.

## Rationale
Businesses want to target customers who are most likely to respond to marketing campaigns. Predicting responses helps reduce marketing costs and improve campaign effectiveness.

## Research Question
Can customer demographics, spending behavior, and engagement patterns predict whether a customer will respond to a marketing campaign?

## Data Sources
Customer Personality Analysis dataset (Kaggle), including:
- Demographics (Age, Income)
- Spending behavior (product categories)
- Engagement metrics (web visits, purchases)

## Methodology
- Data Cleaning and Feature Engineering
- Exploratory Data Analysis (EDA)
- Model Training:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
  - Gradient Boosting
  - XGBoost
- Model Evaluation:
  - Accuracy, Precision, Recall, F1 Score
- Handling Imbalance:
  - SMOTE
  - Class balancing
- Hyperparameter tuning using GridSearchCV

## Results
- Logistic Regression achieved high accuracy but low recall.
- Random Forest, SVM, and Gradient Boosting performed moderately but had lower recall.
- XGBoost provided the best baseline performance.
- Tuned XGBoost slightly improved overall performance.
- XGBoost with SMOTE achieved the best balance of recall and F1 score.
- Balanced Logistic Regression significantly improved recall but reduced precision.

## Key Insights
- Customers with higher income and higher spending are more likely to respond.
- The dataset is imbalanced, with more non-responders than responders.
- F1 score is a better metric than accuracy for this problem.
- This indicates that marketing campaigns should focus on high-value customers to improve response rates.

## Model Evaluation

- ROC-AUC Score: ~0.78, indicating good ability of the model to distinguish between responders and non-responders.

- Confusion Matrix shows:
  - High number of true negatives (correctly predicted non-responders)
  - Significant number of false negatives (missed actual responders), which impacts recall

- ROC Curve:
  - The curve lies above the diagonal baseline, showing better-than-random performance
  - However, there is still room for improvement in detecting the minority class (responders)
- ROC-AUC and Confusion Matrix for deeper evaluation

## Project Workflow
```mermaid
flowchart TD
    A[Customer Personality Analysis Dataset<br/>Kaggle] --> B[Input Features]

    B --> B1[Demographics<br/>Age, Income]
    B --> B2[Spending Behavior<br/>Product Categories]
    B --> B3[Engagement Metrics<br/>Web Visits, Purchases]

    B1 --> C[Data Cleaning and Feature Engineering]
    B2 --> C
    B3 --> C

    C --> D[Exploratory Data Analysis]
    D --> E[Check Class Imbalance]
    E --> F[Apply SMOTE / Class Balancing]

    F --> G[Model Training]

    G --> G1[Logistic Regression]
    G --> G2[Random Forest]
    G --> G3[Support Vector Machine]
    G --> G4[Gradient Boosting]
    G --> G5[XGBoost]

    G1 --> H[Hyperparameter Tuning<br/>GridSearchCV]
    G2 --> H
    G3 --> H
    G4 --> H
    G5 --> H

    H --> I[Model Evaluation]

    I --> I1[Accuracy]
    I --> I2[Precision]
    I --> I3[Recall]
    I --> I4[F1 Score]
    I --> I5[ROC-AUC]
    I --> I6[Confusion Matrix]

    I --> J[Best Model Selection]

    J --> K[XGBoost with SMOTE and Tuning<br/>Best Balance of Recall and F1 Score]

    K --> L{Will Customer Respond<br/>to Marketing Campaign?}

    L -->|Yes| M[Potential Responder<br/>Target for Campaign]
    L -->|No| N[Non-Responder<br/>Do Not Target]

    K --> O[Business Insight]
    O --> P[Focus on Higher Income and Higher Spending Customers]
```

## Next Steps
- Further hyperparameter tuning
- Try advanced models (LightGBM)
- Improve feature engineering
- Use ensemble methods (stacking)
- Improve recall to capture more responders

## Project Structure
- customer_personality_analysis.ipynb

## Contact
For questions or feedback, please contact Sampath Lakshmanan.
