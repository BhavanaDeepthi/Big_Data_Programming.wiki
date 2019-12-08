### Name:-Bhavana Deepthi Kota
### Class ID:-16
### Github link:-https://github.com/BhavanaDeepthi/Big_Data_Programming/tree/master/ICP14/ICP14/Code

### Apache SparkMLIB:-
MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

## Task 1:-Classification
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/labelpropogationoutput1.PNG)
## Result:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/resultoutput1.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/third.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/fourth.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/fifth.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/sixth.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/seventh.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/eight.PNG)

### Decision tree:-
Decision trees and their ensembles are popular methods for the machine learning tasks of classification and regression. Decision trees are widely used since they are easy to interpret, handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions. Tree ensemble algorithms such as random forests and boosting are among the top performers for classification and regression tasks.

The decision tree is a greedy algorithm that performs a recursive binary partitioning of the feature space. The tree predicts the same label for each bottommost (leaf) partition. Each partition is chosen greedily by selecting the best split from a set of possible splits, in order to maximize the information gain at a tree node. In other words, the split chosen at each tree node is chosen from the set argmaxsIG(D,s) where IG(D,s) is the information gain when a split s is applied to a dataset D.

## code:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/nine.PNG)
## Result:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/ten.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/eleven.PNG)

### Random Forest:-
Random forests are ensembles of decision trees. Random forests are one of the most successful machine learning models for classification and regression. They combine many decision trees in order to reduce the risk of overfitting. Like decision trees, random forests handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions.

Basic algorithm Random forests train a set of decision trees separately, so the training can be done in parallel. The algorithm injects randomness into the training process so that each decision tree is a bit different. Combining the predictions from each tree reduces the variance of the predictions, improving the performance on test data.

Training The randomness injected into the training process includes:

Subsampling the original dataset on each iteration to get a different training set (a.k.a. bootstrapping). Considering different random subsets of features to split on at each tree node. Apart from these randomizations, decision tree training is done in the same way as for individual decision trees.

## code:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/twelve.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/thirteen.PNG)
result:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/fourteen.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/sixteen.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/sixteen.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/eightteen.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/ninteen.PNG)

### Clustering:-
## A.K means clustering:-
## code:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/twenty.PNG)
## Result:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/twentyone.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/22.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/23.PNG)

## B.Logistic Regression:-
Logistic regression is a popular method to predict a categorical response. It is a special case of Generalized Linear models that predicts the probability of the outcomes. In spark.ml logistic regression can be used to predict a binary outcome by using binomial logistic regression, or it can be used to predict a multiclass outcome by using multinomial logistic regression. Use the family parameter to select between these two algorithms, or leave it unset and Spark will infer the correct variant.

code:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/24.PNG)
Result:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/25.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP14/ICP14/Code/26.PNG)