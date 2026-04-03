# 🔐 Password Strength Prediction using NLP

## 📌 Overview
This project builds a **password strength classification system** using natural language processing (NLP) techniques and machine learning.

The model analyzes passwords as text and predicts their strength (e.g., weak, medium, strong) based on both **character patterns** and **structural features**.

---

## 🎯 Objectives
- Treat passwords as textual data for analysis  
- Extract meaningful features from password structure  
- Build a multiclass classification model  
- Evaluate model performance across different strength categories  

---

## 🧠 Approach

### 1. Data Processing
- Cleaned and prepared password dataset  
- Removed invalid or noisy samples  
- Standardized input format  

---

### 2. Feature Engineering

#### 🔤 NLP Features
- Applied **character-level TF-IDF vectorization**  
- Captured patterns such as:
  - Character sequences  
  - Repetition  
  - Common substrings  

#### 📊 Structural Features
Engineered additional features including:
- Password length  
- Uppercase / lowercase ratio  
- Number of digits  
- Special character frequency  

---

### 3. Model Training
- Built a **multiclass classification model** using scikit-learn  
- Combined TF-IDF features with engineered features  
- Trained and evaluated multiple configurations  

---

### 4. Model Evaluation
- Evaluated performance using:
  - Accuracy  
  - Precision / Recall  
  - Confusion Matrix  

---

## 📊 Key Insights
- Password strength depends on both **structure and character patterns**  
- Combining NLP features with handcrafted features improves performance  
- Longer passwords with diverse character types are more secure  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- scikit-learn  
- NLP (TF-IDF Vectorization)  
- Matplotlib / Seaborn  

---

## 📁 Project Structure
