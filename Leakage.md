Leakage (data leakage) represents the situation where information from outside the training dataset is used to create the model. This causes to overestimate the performance of the model.

## Examples
We will use a dataset about users of a web service, and build a model predicting which user sign up for a paid plan.

If the dataset has the variable which represents whether users registered their credit card information, the model might achieve unrealistically good predictions because almost only paid plan users registered their credit card information.

However the model is useless for making predictions on new users because new users don't register their credit card information yet. 

## References
1. [kaggle wiki: Leakage](https://www.kaggle.com/wiki/Leakage)
2. [Machine Learning Mastery: Data Leakage in Machine Learning](https://machinelearningmastery.com/data-leakage-machine-learning/)
