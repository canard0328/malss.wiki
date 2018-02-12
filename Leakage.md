Leakage (data leakage) represents the situation where information from outside the training dataset is used to create the model. This causes to overestimate the performance of the model.

## Examples
We will use a dataset about users of a web service, and build a model predicting which user sign up for a paid plan.

## Types of leakage
* Leaking test data into the training data.
* Leaking the correct prediction or ground truth into the test data.
* Leaking of information from the future into the past.
* Retaining proxies for removed variables a model is restricted from knowing.
* Reversing of intentional obfuscation, randomization or anonymization.
* Inclusion of data not present in the model's operational environment.
* Distorting information from samples outside of scope of the model's intended use.
* Any of the above present in third party data joined to the training set.

## References
1. [kaggle wiki: Leakage](https://www.kaggle.com/wiki/Leakage)
2. https://machinelearningmastery.com/data-leakage-machine-learning/
