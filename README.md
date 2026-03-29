# Spaceship Titanic Logistic Regression Deployment

This project builds a Logistic Regression model for the Spaceship Titanic dataset using:

- scikit-learn Pipeline
- ColumnTransformer
- OrdinalEncoder
- Streamlit app deployment

## Project Structure

```text
SPACESHIP-TITANIC-LOGREG/
├── data/
│   ├── train.csv
│   └── test.csv
├── models/
├── src/
│   ├── __init__.py
│   ├── ingest.py
│   ├── features.py
│   ├── preprocess.py
│   ├── train.py
│   ├── evaluate.py
│   └── pipeline.py
├── app.py
├── requirements.txt
└── README.md