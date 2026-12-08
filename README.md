# ScoreMe

A web app that predicts a student's exam score.

## Overview

ScoreMe predicts student exam scores with a linear regression model trained on a Kaggle student performance dataset. A Flask API serves predictions to a React front end and reports 98.8% accuracy on the dataset.

## Features

- Data analysis and visualization of student performance data
- Scikit-learn linear regression model with 98.8% reported accuracy
- Model saved with Pickle and loaded by the Flask API
- Real-time predictions between 0 and 100
- React front end for input and score feedback

## Tech Stack

- **Language:** Python, JavaScript
- **Framework:** Flask, React
- **Tools:** scikit-learn, Pandas, Matplotlib, Seaborn, Pickle

## Architecture

`scikit.ipynb` explores the data and builds the model. `backend/stud.py` is a Flask API with CORS that trains and serializes the model to `backend/model.pkl` and returns predictions. The React code is in `src/`, and the dataset is `Student_Performance.csv`.

## Getting Started

### Prerequisites

- Python 3 and pip
- Jupyter for the notebook
- pandas, scikit-learn, flask, flask-cors, matplotlib, seaborn

### Installation

```sh
git clone https://github.com/aprameyak/ScoreMe.git
cd ScoreMe
pip install jupyter pandas numpy scikit-learn flask flask-cors matplotlib seaborn
```

### Usage

Explore the model in the notebook:

```sh
jupyter notebook scikit.ipynb
```

Run the API:

```sh
python backend/stud.py
```

## License

MIT. See [LICENSE](LICENSE).
