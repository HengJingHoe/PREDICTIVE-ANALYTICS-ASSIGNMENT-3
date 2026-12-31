# Employee churn predictor

A web app that predicts if an employee will stay or leave. It was made for STISK2133 Predictive Analytics, Assignment 03, Section B.

## How it works

- `STISK2133_Assignment03_SectionB.ipynb` explores the HR data, trains the Multilayer Perceptron models and saves the best one to `model.js`.
- `index.html` reads `model.js` and makes the prediction in the browser. No server is needed, and nothing you type is sent anywhere.

## Model

- scikit-learn `MLPClassifier`, hidden layers (100, 50), ReLU, Adam, learning rate 0.001, inputs scaled with `StandardScaler`
- Trained on 11,999 employees and tested on 3,000 others
- Test accuracy: 98.57%

## Run it on your computer

Download all the files, then open `index.html` in a browser.

## Limits

The model has only seen employees with 2 to 7 projects, 96 to 310 monthly hours and 2 to 10 years at the company. The app shows a warning outside these ranges. Use the result to start a conversation, not to make a decision about someone.
