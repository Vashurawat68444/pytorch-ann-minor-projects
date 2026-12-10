# PyTorch ANN Minor Projects

This repository contains two end-to-end Deep Learning minor projects built using **PyTorch**, demonstrating Artificial Neural Network (ANN) architectures for both **Regression** and **Multi-Class Classification** tasks.

---

## Repository Structure

```text
pytorch-ann-minor-projects/
├── Powerplant_Energy_Prediction/
│   ├── powerplant_ann.ipynb       # PyTorch ANN Regression notebook
│   └── powerplant_data.csv        # Combined Cycle Power Plant dataset
├── DateFruit_Classification/
│   ├── datefruit_ann.ipynb        # PyTorch ANN Classification notebook
│   └── DateFruit_Dataset.csv      # Morphological & color features of date fruits
└── README.md
```
## 🧠 Projects Overview

### 1. Powerplant Energy Output Prediction (Regression)
* **Objective:** Predict the net hourly electrical energy output (`PE`) of a Combined Cycle Power Plant based on ambient environmental conditions.
* **Dataset:** `powerplant_data.csv` (9,568 samples, 4 continuous features).
  * **Features:** Ambient Temperature (`AT`), Exhaust Vacuum (`V`), Ambient Pressure (`AP`), and Relative Humidity (`RH`).
  * **Target:** Produced Energy (`PE`).
* **Model Architecture:**
  * Input Layer (`4` features) $\rightarrow$ Linear (`6` units, ReLU) $\rightarrow$ Linear (`6` units, ReLU) $\rightarrow$ Output Layer (`1` unit).
* **Training & Performance:**
  * **Loss Function:** Mean Squared Error (`MSELoss`) | **Optimizer:** `Adam` | **Epochs:** `100`
  * **Test MSE:** `17.82`
  * **$R^2$ Score:** **`0.9377`** (~93.8% variance explained)

---

### 2. Date Fruit Multi-Class Classification
* **Objective:** Classify date fruits into 7 distinct varieties (`BERHI`, `DEGLET`, `DOKOL`, `IRAQI`, `ROTANA`, `SAFAVI`, `SOGAY`) using extracted physical and color attributes.
* **Dataset:** `DateFruit_Dataset.csv` (898 samples, 34 morphological, shape, and color features).
* **Model Architecture:**
  * Input Layer (`34` features) $\rightarrow$ Linear (`64` units, ReLU) $\rightarrow$ Linear (`64` units, ReLU) $\rightarrow$ Output Layer (`7` classes).
* **Training & Performance:**
  * **Loss Function:** `CrossEntropyLoss` | **Optimizer:** `Adam` | **Epochs:** `100`
  * **Test Accuracy:** **`93.89%`**

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **PyTorch** (`torch`, `torch.nn`, `torch.optim`, `DataLoader`)
* **Scikit-Learn** (`train_test_split`, `StandardScaler`, `LabelEncoder`, `r2_score`)
* **Pandas & NumPy** (Data manipulation and preprocessing)
* **Matplotlib** (Training and validation loss visualization)

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Vashurawat68444/pytorch-ann-minor-projects.git](https://github.com/Vashurawat68444/pytorch-ann-minor-projects.git)
   cd pytorch-ann-minor-projects
