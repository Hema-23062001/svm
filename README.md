# Support Vector Machine on HIGGS Dataset

## 📌 Project Overview
This project applies **Support Vector Machines (SVM)** to the **HIGGS dataset** to classify signal vs. background events.  
It includes:
- Data preprocessing & feature engineering
- Exploratory Data Analysis (EDA)
- Feature selection (SelectKBest, RFE)
- Training with Linear, SGD, and Kernel SVMs
- Model evaluation (accuracy, precision, recall, F1, AUC)
- Sensitivity analysis & interpretability using SHAP

📄 Detailed report: [`SVM.pdf`](SVM.pdf)  
📓 Code: [`SVM.ipynb`](SVM.ipynb)

---

## 🚀 Installation & Setup
Clone the repository:
```bash
git clone https://github.com/your-username/SVM-Higgs.git
cd SVM-Higgs
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## 📊 Results
- **Linear SVM** achieved ~0.69 F1-score  
- **Custom Kernel SVM** achieved the best performance with AUC ~0.55  
- SHAP analysis revealed important features driving predictions  

---

## 🔍 Future Work
- Optimize hyperparameters with GridSearchCV  
- Experiment with ensemble methods (Random Forest, XGBoost)  
- Improve class imbalance handling (SMOTE, weighted SVMs)

---

## 👤 Author
- Your Name  
- [LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)
