  Algerian-forest-fire-prediction



A machine learning project for predicting forest fires in Algeria using meteorological and Fire Weather Index (FWI) system data. This project addresses class imbalance using SMOTE and achieves 98% accuracy with Logistic Regression.

📋 Table of Contents
- [Overview]( overview)
- [Dataset]( dataset)
- [Features]( features)
- [Methodology]( methodology)
- [Results]( results)
- [Installation]( installation)
- [Usage]( usage)
- [Model Performance]( model-performance)
- [Visualizations]( visualizations)
- [Technologies Used]( technologies-used)
- [Future Work]( future-work)
- [Contributing]( contributing)
- [License]( license)
- [Contact]( contact)

 🎯 Overview

Forest fires are a critical environmental hazard that can cause devastating ecological and economic damage. This project aims to predict forest fire occurrences in Algeria using machine learning techniques. The model analyzes meteorological conditions and fire weather indices to classify whether conditions are favorable for fire occurrence.

Key Highlights:
- ✅ Achieved   98% accuracy   on test data
- ✅ Handled class imbalance using   SMOTE   (Synthetic Minority Over-sampling Technique)
- ✅ Implemented   Explainable AI   using SHAP values
- ✅ Comprehensive   model evaluation   with confusion matrix and ROC curves

 📊 Dataset

Source: Algerian Forest Fires Dataset  
Kaggle Link: https://www.kaggle.com/datasets/adicse09/ai-project

 Dataset Statistics
- Total Records: 243 entries
-   Features:   13 input features + 1 target variable
-   Time Period:   June - September 2012
-   Classes:   
  - Fire: 56.4%
  - No Fire: 43.6%

    Features Description

| Feature | Description | Type |
|---------|-------------|------|
| day | Day of the month (1-31) | Integer |
| month | Month of the year (6-9) | Integer |
| year | Year (2012) | Integer |
| Temperature | Temperature in Celsius (22-42°C) | Integer |
| RH | Relative Humidity (21-90%) | Integer |
| Ws | Wind Speed (6-29 km/h) | Integer |
| Rain | Rainfall (0-16.8 mm) | Float |
| FFMC | Fine Fuel Moisture Code | Float |
| DMC | Duff Moisture Code | Float |
| DC | Drought Code | Float |
| ISI | Initial Spread Index | Float |
| BUI | Buildup Index | Float |
| FWI | Fire Weather Index | Float |
| Classes | Fire or No Fire (Target) | Categorical |

   🔬 Methodology

    1.   Data Exploration & Preprocessing  
- Loaded and analyzed the Algerian forest fires dataset
- Performed statistical analysis and visualization
- Identified class imbalance (56.4% fire vs 43.6% no fire)

    2.   Handling Class Imbalance  
- Applied   SMOTE   (Synthetic Minority Over-sampling Technique)
- Balanced dataset: 137 samples each for both classes
- Split: 80% training, 20% testing

    3.   Model Training  
- Algorithm:   Logistic Regression  
- Max iterations: 1000
- Random state: 42 for reproducibility

    4.   Model Evaluation  
- Confusion Matrix analysis
- Classification Report (precision, recall, F1-score)
- ROC-AUC Curve
- SHAP values for model interpretability

    5.   Visualization Techniques  
- Class distribution plots
- Confusion matrix heatmap
- ROC curves with AUC scores
- SHAP summary plots
- PCA 2D visualization

   📈 Results

    Model Performance Metrics

| Metric | Fire Class | No Fire Class | Overall |
|--------|-----------|---------------|---------|
|   Precision   | 0.97 | 1.00 | 0.98 |
|   Recall   | 1.00 | 0.96 | 0.98 |
|   F1-Score   | 0.98 | 0.98 | 0.98 |
|   Accuracy   | - | - |   98%   |
|   Support   | 30 | 25 | 55 |

    Confusion Matrix
```
                Predicted
              Fire  No Fire
Actual Fire     30      0
       No Fire   1     24
```

    ROC-AUC Score
-   Fire Class AUC:   0.98
-   No Fire Class AUC:   0.98

   🖼️ Visualizations

The project includes comprehensive visualizations:

1.   Class Distribution   - Before and after SMOTE
2.   Confusion Matrix   - Model prediction accuracy
3.   ROC Curves   - Model discrimination ability
4.   SHAP Summary Plot   - Feature importance and impact
5.   PCA Visualization   - Data distribution in 2D space

   🚀 Installation

    Prerequisites
- Python 3.8 or higher
- pip package manager


   🛠️ Technologies Used

    Core Libraries
-   Python 3.8+   - Programming language
-   pandas   - Data manipulation and analysis
-   NumPy   - Numerical computing
-   scikit-learn   - Machine learning algorithms
-   imbalanced-learn   - SMOTE implementation

    Visualization
-   Matplotlib   - Static visualizations
-   Seaborn   - Statistical data visualization
-   SHAP   - Explainable AI visualizations

    Model Evaluation
-   sklearn.metrics   - Performance metrics
-   sklearn.decomposition   - PCA analysis

   🔮 Future Work

- [ ] Implement additional algorithms (Random Forest, XGBoost, Neural Networks)
- [ ] Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
- [ ] Deploy model as a web application using Flask/Streamlit
- [ ] Create real-time prediction API
- [ ] Expand dataset with more recent data
- [ ] Add feature engineering techniques
- [ ] Implement ensemble methods
- [ ] Create interactive dashboard for predictions
- [ ] Add model monitoring and drift detection


   📧 Contact

  Your Name    
- LinkedIn: https://www.linkedin.com/in/abu-taher-adi-/
- Email: abutaher643309@gmail.com
- Kaggle: https://www.kaggle.com/adicse09

   🙏 Acknowledgments

- Dataset source: [Algerian Forest Fires Dataset on Kaggle]
- Inspired by forest fire prevention research
- Thanks to the open-source community for amazing tools

---

