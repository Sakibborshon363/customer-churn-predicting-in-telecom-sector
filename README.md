# Telecom Customer Churn Prediction using an Artificial Neural Network (ANN)

ML 2 (Deep Learning) lab project by Sakib Ahmed Borshon (ID 232-35-363).

Predicts whether a telecom customer will leave the company (binary classification) with a Keras neural network.

- **Dataset:** Iranian Churn Dataset, UCI Machine Learning Repository (https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset)
- **Model:** ANN built with TensorFlow/Keras (ReLU hidden layers, sigmoid output, Adam, binary cross-entropy, class weights, early stopping)
- **Best network (ANN-2, 2 hidden layers):** accuracy 0.926, precision 0.724, recall 0.854, F1 0.784, ROC-AUC 0.977
- **Live website:** <paste Netlify link>
- **Colab notebook:** <paste Colab link>

## Files
| File | What it is |
|---|---|
| `ML2_ANN_Churn_Lab.ipynb` | Notebook with all code and outputs |
| `Customer_Churn.csv` | Dataset |
| `ML2_Lab_Report_ANN_Churn.docx` | Lab report |
| `ann_model.json` / `churn_ann_model.keras` | Trained network (JSON is used by the website) |
| `website/index.html` | Single-page website with live prediction |
| `figures/` | Plots used in the report |
