## CSE 142 HW2 - Linear Classification Models

This assignment involves the binary classifications of spam emails and the Dutch from English language. 

# Included files
Alongside the Jupyter Lab script hw2.ipynb and this file, there are six text files, all of which pertain to language distinction: 

english.txt and dutch.txt are the training sets;
eng_val.txt and dutch_val.txt are the validation sets;
eng_test.txt and dutch_test.txt are the test sets. All are required to run the code.

# Running the code
hw2.ipynb is meant to be run from top to bottom. The first four cells should be run as is, while the fifth is the first of the classifier implementations. This is the Perceptron algorithm and has one tunable hyperparameter: Epochs. The default is 40, but any integer can be chosen for either call to perceptron_train. Commented out was my original test of 25 integer increments from 25 to 250 which can serve as a way to compare different epoch settings.

The next two cell blocks run pretty similarly in that there is some commented out code that can be run to optimize C within the respective classifier function call. The only differences in the C optimizer code are that one applies LinearSVC while the other does LogisticRegression. Since they define the same variables, one may rewrite the other, which is why I have them commented out for the time being. Once run, they will print an optimal C value, although any other float greater than one may be used for these. The actual classifier that will be referenced later outputs a confusion matrix, which can further be used in the tuning of C.

The cell blocks containing the models can be run in any order, but all three must be run before the next set of cell blocks. From there, the rest should be run as is in order. This first includes testing the data using the models trained on the training set and whose parameters were tuned using the validation set. After this, a table can be generated comparing the Accuracy, Precision, Recall, and False Positive Rate for each model and classification problem.