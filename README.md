# 🌳 Play Tennis Prediction: Decision Tree Classifier

## Project Overview

This project implements a **Decision Tree Classifier** to solve the classic machine learning problem of predicting whether or not a person will **Play Tennis** based on four environmental features: `Outlook`, `Temperature`, `Humidity`, and `Wind`.

Decision Trees are intuitive and easy-to-interpret models that use a set of if-then-else rules to make predictions. This project demonstrates the core concepts of tree-based classification, feature encoding, and model interpretation.

## Key Files

| File Name | Description |
| :--- | :--- |
| `tennis_dt.ipynb` | The main Jupyter Notebook containing the data preparation, Decision Tree model training, and sample predictions. |
| `data.txt` | A text file containing the raw data used for the project, outlining the features and the target variable. |
| `README.md` | This overview file. |

## Methodology

### 1. Data Preparation
Since the data contains only categorical features (e.g., 'Sunny', 'Hot', 'High', 'Weak'), they must be converted into a numerical format that the machine learning algorithm can process.

* **Label Encoding:** All categorical features (`Outlook`, `Temperature`, `Humidity`, `Wind`, and the target `PlayTennis`) were converted into numerical representations (e.g., $0$, $1$, $2$) for the Decision Tree model.

### 2. Decision Tree Model
The **Decision Tree Classifier** was trained on the preprocessed data. The output of this model is a visual tree structure, which represents the decision logic used to classify an instance.

* **Model Training:** The classifier learns the optimal splits (the *if-then-else* rules) from the data to maximize the separation between the 'Yes' (Play Tennis) and 'No' classes.

## Model Performance and Interpretation

The "Play Tennis" dataset is small and linearly separable, meaning a simple model can usually learn the underlying rules perfectly.

| Metric | Result (Typical for this dataset) |
| :--- | :--- |
| **Accuracy** | $\mathbf{1.0}$ ($\mathbf{100\%}$) |

### Key Findings: The Decision Rule

The Decision Tree model often reveals the most important feature(s) for the classification. For this dataset, the **Outlook** is almost always the most critical feature at the root of the tree:

* **If Outlook is Overcast:** **Prediction is Yes (Play Tennis).**
* **If Outlook is Sunny or Rain:** Further features like **Humidity** or **Wind** are consulted to make the final decision.

### Sample Predictions

The notebook demonstrated the model's ability to classify unseen samples based on the trained rules:

* `prediction (1=yes,0=no): [1]` (e.g., Outlook=Overcast)
* `prediction (1=yes,0=no): [0]` (e.g., Outlook=Sunny and Humidity=High)

## Technologies and Libraries

* **Python 3.x**
* **VS code**
* `pandas` (for data manipulation)
* `scikit-learn` (for **DecisionTreeClassifier**, `LabelEncoder`, and metrics)

You can also view the notebook directly on GitHub or platforms like **Google Colab** without needing a local setup.

## 👩‍💻 Author
**Aditi K**  
CSE (AI & ML) | Tennis | DT
