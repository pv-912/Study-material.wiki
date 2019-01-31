- To reduce dimensionality, we can separate the numerical and categorical variables and remove the correlated variables. For numerical variables, we’ll use correlation. For categorical variables, we’ll use the chi-square test.

- R-squared is the proportion of variance explained, meaning the proportion of variance in the observed data that is explained by the model, or the reduction in error over the null model.

- Ensemble learning (or "ensembling") is simply the process of combining several models to solve a prediction problem, with the goal of producing a combined model that is more accurate than any individual model. For classification problems, the combination is often done by majority vote. For regression problems, the combination is often done by taking an average of the predictions.For ensembling to work well, the individual models must meet two conditions:<br/>
  - Models should be accurate (they must outperform random guessing)
  - Models should be independent (their predictions are not correlated with one another)
- Random Forests is a slight variation of bagged trees that has even better performance! Here's how it works:<br/>
  - Exactly like bagging, we create an ensemble of decision trees using bootstrapped samples of the training set.
  - However, when building each tree, each time a split is considered, a random sample of m predictors is chosen as split candidates from the full set of p predictors. The split is only allowed to use one of those m predictors.


##### Autoencoder
For higher dimensional data, autoencoders are capable of learning a complex representation of the data (manifold) which can be used to describe observations in a lower dimensionality and correspondingly decoded into the original input space.
##### Tolerance
Tolerance (1 / VIF) is used as an indicator of multicollinearity. It is an indicator of the percent of the variance in a predictor which cannot be accounted by other predictors. Large values of tolerance are desirable.