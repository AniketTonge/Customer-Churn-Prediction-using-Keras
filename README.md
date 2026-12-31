# Customer Churn Prediction using Keras

Binary classification project that predicts whether a customer of the telecom company "Leo" will churn.

## Files

| File | Description |
|---|---|
| `Customer_Churn_Project.ipynb` | Analysis, charts, models and conclusions |
| `customer_churn.csv` | Dataset: 7,043 customers, 21 columns |
| `README.md` | Project overview |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Files Git should not track |

## Setup

```bash
pip install -r requirements.txt
jupyter notebook Customer_Churn_Project.ipynb
```

Keep the CSV in the same folder as the notebook, then run all cells.

## Tasks covered

1. **Data manipulation:** counting and filtering customers
2. **Data visualization:** churn pie chart and Internet Service bar plot
3. **Model building:** three Keras sequential models

## Method

- Target: `Churn` (Yes = 1, No = 0)
- Blank `TotalCharges` values (11) set to 0
- 80/20 stratified train/test split, random seed 42
- Features standardized using the training set only
- Layers: Dense 12 (ReLU), Dense 8 (ReLU), Dense 1 (sigmoid)
- Adam optimizer, binary cross-entropy loss, 150 epochs, batch size 32

## Results

| Model | Features | Dropout | Test accuracy | Churn recall |
|---|---|---|---|---|
| 1 | tenure | None | 76.4% | 36% |
| 2 | tenure | 0.3 and 0.2 | 73.5% | 0% |
| 3 | tenure, MonthlyCharges, TotalCharges | None | 78.8% | 46% |

Model 3 performs best. Model 2 predicts "No" for every customer, so it identifies no churners.

## Key insights

| Group | Churn rate |
|---|---|
| Month-to-month contract | 42.7% |
| Two-year contract | 2.8% |
| Fiber optic internet | 41.9% |
| Electronic check payment | 45.3% |
| No tech support (internet users) | 41.6% |

These are associations, not proof of cause. Retention offers such as longer-contract incentives or bundled tech support are worth testing.

## Possible improvements

- Use more features, such as contract type and payment method
- Handle class imbalance with class weights
- Tune the decision threshold to catch more churners
- Use a validation set to check for overfitting
