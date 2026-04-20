# ❤️ Heart Disease Prediction (Machine Learning)

## 🧠 Problem Statement

Can we predict whether a person has heart disease based on medical attributes?

This project builds a machine learning model to analyze patient health data and predict the presence of heart disease.

---

## 🏗️ Project Structure

```
project-2.ipynb        # Main Jupyter Notebook
heart.csv             # Dataset
README.md             # Documentation
```

---

## 📊 Dataset Description

The dataset contains medical attributes related to heart health.

### Features

- **age** → Age of the patient  
- **sex** → Gender (0 = Female, 1 = Male)  
- **cp** → Chest pain type  
- **trestbps** → Resting blood pressure  
- **chol** → Cholesterol level  
- **fbs** → Fasting blood sugar  
- **restecg** → Resting ECG results  
- **thalach** → Maximum heart rate achieved  
- **exang** → Exercise induced angina  
- **oldpeak** → ST depression  
- **slope** → Slope of peak exercise ST segment  
- **ca** → Number of major vessels  
- **thal** → Thalassemia  
- **target** → 0 = No disease, 1 = Disease  

---

## ⚙️ Approach

### 🔹 Step 1: Data Exploration

- Loaded dataset using Pandas  
- Checked for missing values  
- Analyzed feature distributions  

---

### 🔹 Step 2: Data Preprocessing

- Selected relevant features  
- Handled categorical values  
- Split dataset into training and testing sets  

---

### 🔹 Step 3: Model Training

Models used:
- Logistic Regression  
- Decision Tree  
- Random Forest  

---

### 🔹 Step 4: Model Evaluation

- Accuracy Score  
- Confusion Matrix  
- Compared performance of different models  

---

## 📈 Results

- Random Forest generally provides better accuracy  
- Model successfully predicts heart disease presence  
- Helps in understanding important health indicators  

---

## 🧪 Sample Prediction

```python
model.predict([[63,1,3,145,233,1,0,150,0,2.3,0,0,1]])
```

---

## 🚀 How to Run

```bash
# Clone repository
git clone https://github.com/your-username/heart-disease-prediction.git

# Install dependencies
pip install numpy pandas matplotlib scikit-learn

# Run notebook
jupyter notebook
```

---

## 📌 Key Highlights

- Real-world healthcare dataset  
- Multiple ML models used  
- Model comparison included  
- Beginner to intermediate level project  

---

## 🔮 Future Improvements

- Hyperparameter tuning  
- Feature importance analysis  
- Deploy model using Streamlit or Flask  
- Add more datasets for better accuracy  

---

## ⚠️ Disclaimer

This project is for educational purposes only and should not be used for medical diagnosis.

---

## 👨‍💻 Author

**Tejas Dhawan**
