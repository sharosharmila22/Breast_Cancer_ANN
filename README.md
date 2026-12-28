# Breast Cancer Classification Using Artificial Neural Networks (ANN)

## Project Overview
This project focuses on classifying breast cancer tumors as **Malignant or Benign** using an Artificial Neural Network (ANN). The model is developed using TensorFlow and Scikit-learn with the Breast Cancer Wisconsin dataset.

## Objectives
- Load and explore the breast cancer dataset.
- Perform data preprocessing and feature scaling.
- Build and train an Artificial Neural Network.
- Predict whether a tumor is Malignant or Benign.
- Evaluate model performance using classification metrics.

## Technologies Used
- Python 3.11
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset
- **Source:** Scikit-learn built-in Breast Cancer Wisconsin dataset (`load_breast_cancer()`).
- Total records: 569
- Input features: 30
- Target classes: 2
  - Malignant (0)
  - Benign (1)

## ANN Architecture
The neural network consists of:
1. Input layer: 30 features
2. Hidden layer 1: 16 neurons with ReLU activation
3. Hidden layer 2: 8 neurons with ReLU activation
4. Output layer: 1 neuron with Sigmoid activation

**Model configuration:**
- Optimizer: Adam
- Loss function: Binary Crossentropy
- Epochs: 30
- Batch size: 16

## Model Performance

| Metric | Result |
|---|---:|
| Training Accuracy | 98.63% |
| Validation Accuracy | 98.90% |
| Testing Accuracy | **95.61%** |
| Testing Loss | 0.1182 |

### Evaluation Metrics
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

## Project Structure

```text
Breast_Cancer_ANN/
│
├── Breast_Cancer_ANN.ipynb
├── README.md
│
└── outputs/
    ├── breast_cancer_ann_model.keras
    ├── breast_cancer_scaler.pkl
    ├── classification_report.txt
    ├── confusion_matrix.png
    ├── training_accuracy.png
    └── model_performance.csv
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/sharosharmila22/Breast_Cancer_ANN.git
```

2. Navigate to the project folder:

```bash
cd Breast_Cancer_ANN
```

3. Install the required libraries:

```bash
pip install tensorflow numpy pandas matplotlib scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `
