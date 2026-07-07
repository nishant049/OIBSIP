# Wine Quality Prediction

This project predicts wine quality from chemical features using simple machine learning models.

## Dataset

- File: `data/WineQT.csv`
- Target column: `quality`

## Project Files

- `notebooks/WineQ.ipynb` - main notebook
- `data/WineQT.csv` - dataset used for training and testing

## Methods Used

- Pandas for data handling
- Matplotlib and Seaborn for visualization
- Random Forest Classifier
- SGD Classifier
- Support Vector Classifier

## How to Run

1. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the notebook:
   ```bash
   jupyter notebook
   ```
3. Run the cells inside `notebooks/WineQ.ipynb`

## Notes

- The `Id` column is removed because it does not help in prediction.
- The notebook uses simple and easy-to-understand code.
