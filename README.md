# Heart Disease Diagnosis

A logistic regression model for the Heart Disease UCI table. The notebook `heart_disease_model.ipynb` was executed with seed 42. A view link is in `COLAB_LINK.txt`.

## Data

`heart.csv` has 303 patients and one duplicate, which is removed. There are no blank cells. A vessel count of 4 and a thallium code of 0 are the old missing codes. In this file, `target` 1 is the group with the higher peak heart rate, less angina, and fewer colored vessels. Heart disease is coded as `target` 0: 138 disease cases and 164 without disease after the duplicate is removed.

Patients with disease average 56.6 years, blood pressure 134.4, cholesterol 251.1, peak heart rate 139.1, and ST depression 1.59. The disease rate is 55.3 percent for men and 25.0 percent for women. It rises from 25.7 percent with no colored vessels to 85.0 percent with three.

## Test result

On 61 held-out patients:

- Accuracy 0.8197, against 0.5410 for always predicting no disease.
- Confusion matrix: 28 true negatives, 5 false alarms, 6 missed cases, 22 detected cases.
- Precision 0.8148, recall 0.7857, F1 0.8000, ROC AUC 0.9351.

These scores describe this Cleveland sample. They are not a clinical device.

## Technology stack

- Python 3
- Pandas
- scikit-learn
- Matplotlib

## Run

```bash
pip install pandas scikit-learn matplotlib
```

Open `heart_disease_model.ipynb` from this folder.
