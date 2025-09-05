# Titanic Dataset Decision Tree Classifier

## 📌 Overview
This project demonstrates how to build and evaluate a **Decision Tree model** using Python and scikit-learn.  
It includes:
- Data preprocessing (label encoding categorical features like `Sex` → `Gender`)  
- Training a Decision Tree model  
- Evaluating model accuracy  
- Loading the trained model for future use  

---

## 📂 Project Files
- `DecisionTree.ipynb` → Jupyter Notebook with full workflow  
- `decision_tree_model.pkl` → Saved trained model (generated after running the notebook)  
- `README.md` → Documentation  

---

## ⚙️ Requirements
Install the dependencies before running:
```bash
pip install pandas scikit-learn joblib
````

---

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Charanraju360/decisionTree.git
   cd decision-tree-project
   ```

2. Open the Jupyter notebook:

   ```bash
   jupyter notebook DecisionTree.ipynb
   ```

3. Run all cells to:

   * Load the dataset
   * Preprocess data
   * Train the Decision Tree
   * Evaluate accuracy

---

## 📊 Model Evaluation

The model achieved an accuracy of:

```
Accuracy: 0.74
```

---

## 💾 Loading the Model

The trained model can be loaded using **joblib**:

```python
import joblib

# Load
loaded_model = joblib.load("decision_tree_model.pkl")
loaded_model.predict(Your_Data)
```
