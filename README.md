# 📈 Stock Market Price Prediction Using Machine Learning

## 🚀 Project Overview

This project focuses on analyzing historical stock market data and predicting stock closing prices using Machine Learning regression algorithms.

The project was developed using **Python in Google Colab**, where historical stock market data was collected from Kaggle, cleaned, preprocessed, and used to train and evaluate three different Machine Learning models.

The main objective was to compare the performance of different regression algorithms and understand how they perform on stock price prediction.

## 🎯 Project Objectives

- Analyze historical stock market data.
- Perform data cleaning and preprocessing.
- Visualize stock price trends over time.
- Implement multiple Machine Learning regression algorithms.
- Evaluate and compare model performance.
- Compare actual closing prices with predicted values.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Google Colab | Development Environment |
| Pandas | Data Cleaning and Manipulation |
| NumPy | Numerical Computations |
| Scikit-learn | Machine Learning Models |
| Matplotlib | Data Visualization |

## 📂 Dataset Information

The dataset was obtained from Kaggle and contains historical stock market information.

**Stocks Analyzed:**
- AAPL – Apple
- MSFT – Microsoft
- NFLX – Netflix
- GOOG – Google

The dataset was processed before applying Machine Learning algorithms.

## ⚙️ Project Workflow

1. **Data Collection:** Collected historical stock market data from Kaggle.
2. **Data Cleaning:** Cleaned and prepared the dataset using Pandas.
3. **Data Preprocessing:** Organized the data for Machine Learning implementation.
4. **Model Implementation:** Trained three different regression models.
5. **Model Evaluation:** Evaluated predictions using MSE, MAE and R² Score.
6. **Data Visualization:** Created visualizations to analyze stock trends and compare model performance.

## 🤖 Machine Learning Models

Three regression algorithms were implemented:

### 1. Linear Regression
Used to model the relationship between input features and stock closing prices.

### 2. K-Nearest Neighbors (KNN) Regression
Used to predict stock prices based on neighboring data points.

### 3. Decision Tree Regression
Used to model relationships through decision-based splits in the dataset.

## 📊 Model Performance Comparison

The models were evaluated using three performance metrics:

- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **R² Score:** Measures how much variation in the target values is explained by the model.

### Evaluation Results

| Model | MSE | MAE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 2.2781 | 1.1188 | 99.97% |
| Decision Tree Regression | 7.9476 | 2.0564 | 99.90% |
| KNN Regression | 5798.4609 | 59.6277 | 28.93% |

**Best Performing Model:** Linear Regression achieved the highest R² Score and the lowest MSE and MAE among the three models in this experiment.

*Note: These are the initial experimental results. Further validation using chronological train-test splitting and time-series evaluation is recommended to check generalization and prevent data leakage.*

## 📈 Data Visualizations

The project includes the following visualizations:

- Historical stock price trends.
- Stock price comparison of AAPL, MSFT, NFLX and GOOG.
- Machine Learning model R² score comparison.
- Actual vs Predicted stock closing prices.

## 📁 Project Structure

```text
Stock-Market-Price-Prediction/
│
├── Stock_Market_Price_Prediction.ipynb
│
└── README.md
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Upload or load the required Kaggle dataset.
4. Install the required Python libraries if necessary.
5. Run the notebook cells sequentially.
6. Analyze the model evaluation results and visualizations.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Working with real-world financial datasets.
- Data cleaning and preprocessing using Pandas.
- Implementing regression algorithms using Scikit-learn.
- Evaluating Machine Learning models using performance metrics.
- Comparing different regression algorithms.
- Creating meaningful data visualizations.

## 🔮 Future Improvements

- Implement advanced regression algorithms.
- Apply time-series forecasting techniques.
- Perform hyperparameter tuning.
- Use chronological validation and walk-forward evaluation.
- Improve prediction accuracy and model generalization.

## 👨‍💻 Author

**Rajan Maurya**

Machine Learning | Python | Data Science

---

⭐ If you find this project interesting, feel free to explore the repository!
