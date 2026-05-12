# 🌸 KNN Regressor - Iris Dataset (Streamlit App)

## 📌 Project Overview
This project demonstrates the implementation of a **K-Nearest Neighbors (KNN) Regressor** using the Iris dataset. A simple and interactive **Streamlit web app** is built to visualize model performance and make predictions.

---

## 🧠 About KNN Regressor
KNN Regressor is a **supervised machine learning algorithm** used to predict continuous values. It works by finding the **k nearest neighbors** and calculating the average of their values.

---

## 📊 Dataset
- **Dataset**: Iris Dataset
- **Features**:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- Target is treated as a **continuous variable** for regression.

---

## ⚙️ Features of the App
- Select number of neighbors (**k**) using slider  
- Choose weighting method (**uniform / distance**)  
- View real-time **model performance metrics**  
- Input custom values for prediction  
- Interactive and user-friendly UI  

---

## 📈 Evaluation Metrics
The model performance is evaluated using:

- **Mean Squared Error (MSE)**  
- **Mean Absolute Error (MAE)**  
- **R² Score (Coefficient of Determination)**  

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies
```bash
pip install streamlit scikit-learn numpy
```

### 2️⃣ Run the App
```bash
streamlit run app.py
```

---

## 🖥️ Streamlit Interface
The app includes:
- Sidebar for hyperparameter tuning  
- Main panel showing model performance  
- Input section for making predictions  

---

## 📊 Sample Output
- MSE: Low value → Better accuracy  
- MAE: Low value → Small prediction error  
- R² Score: Close to 1 → Strong model  

---

## 💡 Key Concepts Used
- KNN Regression  
- Feature Scaling (StandardScaler)  
- Train-Test Split  
- Model Evaluation Metrics  
- Streamlit UI Development  

---

## ⚠️ Limitations
- Slow for large datasets  
- Sensitive to feature scaling  
- Choice of k affects performance  

---

## 🔮 Future Improvements
- Add visualization graphs (Actual vs Predicted)  
- Compare different values of k  
- Use advanced models (Random Forest, SVR)  
- Deploy app online  

---

## 👩‍💻 Conclusion
This project shows how KNN Regressor can be applied to predict continuous values and how Streamlit can be used to build an interactive machine learning application.

---

⭐ This project is useful for learning basic ML concepts and building simple web apps.