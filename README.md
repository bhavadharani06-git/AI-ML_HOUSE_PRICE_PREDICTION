# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the price of a house based on its features using Machine Learning algorithms. The model is trained on historical housing data and learns the relationship between house characteristics and selling price.

The project compares the performance of two regression algorithms:

- Linear Regression
- Decision Tree Regression

The objective is to build an accurate prediction model that can estimate house prices based on user inputs.

---

## 🎯 Problem Statement

House prices depend on various factors such as area, number of bedrooms, bathrooms, parking space, and other amenities. Predicting house prices manually is difficult because many features influence the final price.

This project uses Machine Learning to automate the prediction process.

---

## 📂 Dataset

The dataset contains the following features:

| Feature | Description |
|----------|-------------|
| Price | Target variable (House Price) |
| Area | Total area of the house |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Stories | Number of floors |
| Guestroom | Availability of guest room |
| Basement | Availability of basement |
| Parking | Number of parking spaces |

---

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📚 Machine Learning Algorithms

### 1. Linear Regression
- Predicts house prices using a linear relationship between input features and price.
- Provides fast and interpretable predictions.

### 2. Decision Tree Regression
- Predicts prices by splitting the data into decision rules.
- Captures non-linear relationships in the dataset.

---

## 🔄 Project Workflow

1. Import required libraries
2. Load the dataset
3. Perform data preprocessing
4. Explore the dataset using visualizations
5. Split data into training and testing sets
6. Train Linear Regression model
7. Train Decision Tree Regression model
8. Evaluate model performance
9. Compare both models
10. Predict house prices

---

## 📊 Model Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Mean Absolute Percentage Error (MAPE)

---

## 📈 Results

| Model | Accuracy (Approx.) |
|--------|--------------------|
| Linear Regression | 99% |
| Decision Tree Regression | 98% |

The Linear Regression model achieved the highest prediction accuracy on this dataset.

---

## 📁 Project Structure

```
House-Price-Prediction/
│
├── house_price_dataset.xlsx
├── House_Price_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/House-Price-Prediction.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Run the Jupyter Notebook or Google Colab notebook.

---

## 💡 Future Improvements

- Add more housing features
- Hyperparameter tuning
- Random Forest Regression
- XGBoost Regression
- Deploy using Flask or Streamlit
- Build a web application for real-time predictions

---

## 👩‍💻 Author

**Bhavadharani R**

Final Year B.E. Electronics and Communication Engineering

Nehru Institute of Engineering and Technology

Interested in Machine Learning, Artificial Intelligence, IoT, and Software Development.

---

## ⭐ Conclusion

This project demonstrates how Machine Learning can accurately predict house prices using housing characteristics. Among the models tested, Linear Regression produced the best performance with approximately 99% accuracy, making it an effective solution for house price estimation.
