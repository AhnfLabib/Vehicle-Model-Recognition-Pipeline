# Vehicle Make & Model Recognition (VMMR) - Machine Learning Pipeline

A comprehensive machine learning project for classifying vehicle make and model from pre-extracted image features. This project implements multiple preprocessing strategies, dimensionality reduction techniques, feature selection methods, and classifier comparisons using 4-fold cross-validation.

## 📋 Project Overview

This project builds a supervised classification pipeline to predict vehicle make/model from 512-dimensional feature vectors. The implementation systematically explores:

- **2 Normalization Strategies**: StandardScaler and MinMaxScaler
- **2 PCA Configurations**: 64 and 128 components (capturing ~71% and ~85% variance respectively)
- **2 Feature Selection Methods**: SelectKBest (mutual information) and SelectFromModel (RandomForest-based)
- **2 Classifier Families**: Multinomial Logistic Regression and Random Forest
- **Evaluation Metrics**: Accuracy, Macro F1-Score, and Macro ROC-AUC using 4-fold stratified cross-validation

## 🎯 Key Results

**Best Performing Pipeline:**
- **Normalization**: MinMaxScaler
- **PCA**: 128 components
- **Feature Selection**: SelectFromModel (RandomForest-based)
- **Classifier**: Logistic Regression
- **Performance**:
  - Accuracy: ~0.70
  - Macro F1-Score: ~0.70
  - Macro ROC-AUC: ~0.95

## 📁 Project Structure

```
Final_Project_Ahnaf/
├── README.md                          # This file
├── LICENSE                            # MIT License
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
├── final_notebook.ipynb               # Main analysis notebook (recommended)
├── data_analysis.ipynb                # Initial data exploration
├── data_exploration_and_analysis.ipynb # Extended exploration
├── modeling_pipeline.ipynb            # Alternative pipeline implementation
├── teammate_brief.txt                 # Quick reference guide
├── test_predictions.csv               # Test set predictions
├── FinalProject Requirements (1).pdf # Project requirements
└── VMMR_subset_images 2/              # Dataset directory
    ├── train_features.csv             # Training features (5000 × 512)
    ├── train_data.csv                 # Training labels
    ├── test_features.csv              # Test features
    └── train_images/                  # Original image files (10 classes)
```

### Notebook Guide

- **`final_notebook.ipynb`**: Complete end-to-end pipeline (recommended starting point)
- **`modeling_pipeline.ipynb`**: Alternative implementation with systematic experimentation
- **`data_analysis.ipynb`**: Initial exploratory data analysis
- **`data_exploration_and_analysis.ipynb`**: Extended data exploration and visualization

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Final_Project_Ahnaf
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Notebooks

1. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Open and run `final_notebook.ipynb`**
   - This notebook contains the complete pipeline from data loading to model evaluation
   - All cells can be executed sequentially

3. **Alternative: Execute programmatically**
   ```bash
   jupyter nbconvert --to notebook --execute final_notebook.ipynb --inplace
   ```

## 📊 Dataset

- **Training Set**: 5,000 samples across 10 balanced vehicle classes (500 samples per class)
- **Features**: 512-dimensional feature vectors (pre-extracted from images)
- **Classes**:
  - chevrolet_impala_2004-2005
  - dodge_grand caravan_2005-2006
  - ford_explorer_2001-2002
  - ford_mustang_2000-2001
  - ford_taurus_2002-2003
  - honda_accord_2005-2006
  - honda_odyssey_2005-2006
  - nissan_altima_2005-2006
  - toyota_camry_2002-2003
  - volkswagen_jetta_2002-2003

## 🔬 Methodology

### Preprocessing Pipeline

1. **Data Loading**: Read CSV files without headers, verify data integrity
2. **Label Encoding**: Convert string labels to numeric format
3. **Normalization**: Apply StandardScaler or MinMaxScaler
4. **Dimensionality Reduction**: Apply PCA with 64 or 128 components
5. **Feature Selection**: Select top features using mutual information or RandomForest importance
6. **Classification**: Train Logistic Regression or Random Forest classifiers

### Evaluation Strategy

- **Cross-Validation**: Stratified 4-fold CV to ensure balanced class distribution
- **Metrics**: 
  - Accuracy (overall correctness)
  - Macro F1-Score (class-balanced F1)
  - Macro ROC-AUC (one-vs-one multiclass AUC)

### Experimental Design

The project explores all combinations of:
- 2 normalizers × 2 PCA configs × 2 feature selectors × 2 classifiers = **16 configurations**

Each configuration is evaluated using 4-fold CV, with results aggregated and compared.

## 📈 Key Findings

1. **MinMax Scaling** slightly outperformed StandardScaler when combined with PCA, likely because it preserves the relative scale of feature values better for this dataset.

2. **PCA with 128 components** consistently improved performance over 64 components (~0.02 macro F1 improvement), indicating that retaining ~85% variance is beneficial despite increased computational cost.

3. **SelectFromModel** (RandomForest-based) proved more stable than SelectKBest after PCA compression, providing ~0.03 macro F1 improvement.

4. **Logistic Regression** achieved the best overall performance, with Random Forest as a close second (~0.02 macro F1 difference).

## 🛠️ Technologies Used

- **Python 3.8+**
- **scikit-learn**: Machine learning algorithms and utilities
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib & seaborn**: Data visualization
- **Jupyter Notebook**: Interactive development environment

## 📝 Requirements Checklist

✅ **2 Normalization Options**: StandardScaler, MinMaxScaler  
✅ **2 PCA Configurations**: 64 and 128 components with variance analysis  
✅ **2 Feature Selection Methods**: SelectKBest (mutual info), SelectFromModel (RF)  
✅ **Multiple Classifiers**: Logistic Regression, Random Forest  
✅ **4-Fold Cross-Validation**: Stratified CV for all experiments  
✅ **Comprehensive Metrics**: Accuracy, Macro F1, Macro ROC-AUC  
✅ **Results Documentation**: Tables, visualizations, and analysis

## 🔮 Future Improvements

- Add SVM or Gradient Boosting classifiers for broader comparison
- Implement nested cross-validation for hyperparameter tuning
- Explore probability calibration (Platt scaling) for better ROC-AUC estimates
- Investigate deep learning approaches using raw images
- Experiment with ensemble methods combining top-performing models

## 👥 Authors

- Ahnaf Labib

## 📄 License

This project is for educational purposes as part of a Machine Learning course.

## 🙏 Acknowledgments

- Dataset: VMMR (Vehicle Make and Model Recognition) subset
- Course: Machine Learning (Fall 2025)

---

**Note**: The dataset images are stored locally and not included in this repository due to size constraints. Only the extracted feature vectors (CSV files) are provided.

