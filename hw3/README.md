## CSE 142 HW3 - Naive Bayes and Decision Tree Models

This assignment involves the categorical classifications of mushrooms (poisonous vs. not) and US House of Representative Congressmen political affiliation (Democrat vs. Republican).

# Included files
The Jupyter Lab script `hw3.ipynb` houses all the model implementation. 

The report `hw3.pdf` explains all the code written and findings from the results.

This `README.md`.

# Running the code
Cell blocks should be run in order. The Naive Bayes cell block only has a tunable hyperparameter in alpha, which smooths the probabilities to account for events not seen before (not particularly useful here since not many events in the first place). For the models ending in '_smoothed', the alphas can be changed to any float value. The cell will print the accuracy and confusion matrix of both the smoothed and unsmoothed models. 

As for the Decision Tree cell block, I let the model run over a list of possible max depth and minimum samples per leaf hyperparameters. An unpruned and pruned tree undergo each combination and the cell block will again print the accuracy and confusion matrix of each. This list can be altered to see the effects of the changes. 

The final choice of hyperparameters for the test set are located in the final cell block and should be chosen as a result of the tuning in the previous blocks. 