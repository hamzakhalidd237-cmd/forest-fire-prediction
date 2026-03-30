# Forest Fire Prediction Using Machine Learning

## Objective
Developed predictive classification models to identify whether a forest fire will occur based on environmental data including humidity, wind intensity, tree density, and rainfall.

## Tools & Technologies
- Python (Pandas, NumPy, Scikit-learn)
- Matplotlib & Seaborn for EDA
- Jupyter Notebook

## Models Trained
| Model | Approach |
|-------|----------|
| Logistic Regression | Baseline classifier |
| Decision Tree | Non-linear classification |
| Random Forest | Ensemble method |

## Methodology
1. Loaded dataset with 12 environmental features
2. EDA using histograms and box plots
3. Data cleaning — outlier removal, median imputation, filtered humidity to 40-100 range
4. Feature engineering — OneHotEncoded categorical variables
5. 80/20 train-test split
6. Trained and compared 3 classification models
7. Evaluated using accuracy, precision, recall, F1-score, and confusion matrix

## Key Findings
- Environmental features (humidity, wind, surface litter) are strong fire predictors
- Proper data cleaning significantly improved model accuracy
- Ensemble methods outperformed simpler models for this classification task# forest-fire-prediction
ML classification models to predict forest fire likelihood using Python, Scikit-learn, Pandas
