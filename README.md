# 🛡️ SMS Spam & Scam Detection System

An end-to-end Machine Learning and Natural Language Processing (NLP) project built to classify SMS and email messages as **Safe (Ham)** or **Spam / Scam**, featuring automated model selection and an interactive **Gradio** web interface.

---

## 🚀 Project Workflow

1. **Data Splitting & Preprocessing:**
   - Split the dataset into **Train (70%)**, **Validation (15%)**, and **Test (15%)** using stratified sampling to preserve class balance.
   - Applied text preprocessing after splitting to prevent data leakage (lowercasing, removing numbers and punctuation, stopword removal, and stemming with `PorterStemmer`).
2. **Feature Extraction:**
   - Converted cleaned text into numerical features using `TF-IDF` (`max_features=3000`).
3. **Model Training & Automated Selection:**
   - Trained and evaluated three classifiers: **Multinomial Naive Bayes**, **Logistic Regression**, and **Linear SVM**.
   - Generated Classification Reports and comparison charts on the validation set, automatically selecting the best-performing model based on the highest **Validation F1-Score**.
4. **Final Training & Evaluation:**
   - Retrained the winning model on the combined **Train + Validation** dataset.
   - Evaluated strictly on the unseen **Test** set using **Accuracy**, **Precision**, **Recall**, **F1-Score**, a **Confusion Matrix**, and an **ROC Curve**.
5. **Interactive Web Interface:**
   - Built a **Gradio** UI powered automatically by the selected best model to predict whether any input message is Safe or Spam/Scam with probability scores and empty-input validation.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, NLTK, Scikit-learn, Matplotlib, Seaborn, Gradio
- **Environment:** Google Colab

---

## 📸 Screenshots & Results

![Screenshot 1](Screenshot%20(1).png)

![Screenshot 2](Screenshot%20(2).png)

![Screenshot 3](Screenshot%20(3).png)

---

## ▶️ How to Run

1. Open `SMS_Spam_Detection.ipynb` in **Google Colab** (or download and run it in Jupyter Notebook).
2. Run all cells sequentially (`Runtime > Run all`).
3. Use the generated **Gradio** interface to test custom messages or click on the built-in examples.
