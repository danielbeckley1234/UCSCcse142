## CSE 142 HW4 - K-Means Clustering and Guassian Mixed Models

This assignment involves the clustering of animals given their weight and length measurements, alongside news documents based on similarity of their bag-of-words representations.

# Included files
The Jupyter Lab script `hw4.ipynb` houses all the model implementation. 

The report `hw4.pdf` explains all the code written and findings from the results.

This `README.md`.

# Running the code
The zip file will not contain the newsgroup dataset due to its size. Make sure it is put next to the notebook to reflect this layout:

```
hw4/
├── hw4.ipynb
├── hw4_dataset.csv
├── Cse142_HW4_Report.pdf
├── README.md
└── twenty+newsgroups/
    └── 20_newsgroups/
        └── 20_newsgroups/        
            ├── alt.atheism/
            └── ...
```
You can also edit the NEWSGROUP_DIR line in the first cell to point to the folder that contains the 20 newsgroup folders.

Cell blocks should be run in order. Both the full Newsgroups and mini directories are loaded in and the code can be run on either by passing in the desired one when running `load_posts` in the second cell block. 

The third cell block is not meant to be touched as it is purely the K Means Clustering Class implementation, although the hyperparameters of the models actually run in this notebook can be tuned in the fourth cell block. My K Means implementation can take in any number of clusters and maximum iterations, while I have currently set sklearn's models to those two alongside n_init (just for animals, not newsgroups since that took a while to run) and random_state. Additionally tunable in this cell block is the truncation of the count and tfidf vectorizers into a specified number of features for efficiency and can additionally be ommitted, but will be computationally expensive and time-consuming. 

Otherwise the final cells should be run as is and will return visuals of the clusters and a table describing the average majority label share as an indication of the model's effectiveness. 