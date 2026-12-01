# ML-Capstone-Project

This is our Machine Learning Capstone Project on the **UCI Cleveland Heart Disease Dataset**. The project covers the full machine learning workflow: loading and cleaning the data, exploratory data analysis (EDA), building and evaluating three models (Linear Regression, Logistic Regression, and K-Means Clustering), and documenting the results.

## Folder Structure

```text
ML-Capstone-Project/
├── data/
│   ├── heart_disease_raw.csv
│   └── heart_disease_clean.csv
├── notebooks/
│   └── ML_Capstone_Project.ipynb
├── results/
│   ├── age_distribution.png
│   ├── target_distribution.png
│   ├── correlation_heatmap.png
│   ├── linear_regression.png
│   ├── confusion_matrix.png
│   ├── elbow_method.png
│   └── kmeans_clusters.png
├── capstone_project.py
├── project_report.pdf
└── README.md
```

## How to Run the Code

1. Create and activate a Python virtual environment (optional but recommended):

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. Run the Python script from the project folder:

```bash
python capstone_project.py
```

The script downloads the dataset, cleans it, saves the raw and cleaned CSV files into `data/`, trains and evaluates all three models, and saves the plots into `results/`.

4. Or open the Jupyter notebook locally:

```bash
jupyter notebook notebooks/ML_Capstone_Project.ipynb
```

5. Or run it directly on Google Colab:
   - [Google Colab Notebook](https://colab.research.google.com/drive/1dLed8Gp6-qiy1Tu-hRO1uJt3XIyP57VQ?usp=sharing)

## Summary of Results

| Task | Model | Target | Results |
| :--- | :--- | :--- | :--- |
| Regression | Linear Regression | `age` | MSE = 70.565, RMSE = 8.40 years, R² = 0.045 |
| Classification | Logistic Regression | `target_binary` | Accuracy = 83.61%, Precision = 82.35%, Recall = 87.50% |
| Clustering | K-Means (K = 2) | Unsupervised | Silhouette Score = 0.237 |

## Final Report

You can read the full project report here: [project\_report.pdf](https://www.google.com/search?q=project_report.pdf)