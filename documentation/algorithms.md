# Federated Analysis Algorithms

The MIP federated analysis algorithms are implemented in Exaflow. This catalog
links to the version used by MIP 9.3.0. [Exaflow 1.4.0 algorithm documentation](https://github.com/madgik/exaflow/tree/1.4.0/documentation/algorithms)

The linked Exaflow documentation describes each algorithm's inputs, parameters,
statistical or machine-learning method, federated computation, outputs,
validation reference, and limitations.

## Summary and Visualization

| Algorithm | Description | Documentation |
|---|---|---|
| Descriptive Statistics | Summarizes selected numerical and nominal variables with per-dataset and combined summaries. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/Describe.md) |
| Histogram | Computes counts for one numerical or categorical variable, optionally split by categorical grouping variables. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/Histogram.md) |
| Outlier Report | Reports outlier bounds, counts, and percentages for numerical variables using Gaussian, IQR, MAD, or quantile rules. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/outlier_report.md) |
| Quartiles | Estimates Q1, the median, and Q3 for a numerical variable using iterative federated histogram refinement. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/quartiles.md) |

## Statistical Tests

| Algorithm | Description | Documentation |
|---|---|---|
| One-way ANOVA | Tests whether a numerical outcome has the same mean across levels of one categorical grouping variable. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/ANOVAOneWay.md) |
| Two-way ANOVA | Tests whether a numerical outcome differs across two categorical factors, including main effects and interaction. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/ANOVATwoWay.md) |
| Chi-squared Test | Evaluates whether two categorical variables are independent using a contingency table. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/ChiSquared.md) |
| Fisher's Exact Test | Evaluates association between two binary categorical variables using exact 2 by 2 table probabilities. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/FisherExact.md) |
| Independent t-test | Compares the mean of a numerical variable between two independent groups using the pooled-variance Student t-test. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/TtestIndependent.md) |
| One-sample t-test | Compares the mean of a numerical variable with a reference mean. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/TtestOneSample.md) |
| Paired t-test | Compares two related numerical measurements by testing whether the mean paired difference is zero. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/TtestPaired.md) |
| Pearson Correlation | Measures linear association between numerical variables and reports correlations, p-values, and confidence intervals. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/Pearson.md) |
| Binned Mann-Whitney U Test | Compares a numerical variable across two independent groups using approximate ranks from histogram bins. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/binned_mann_whitney_u_test.md) |
| Standardized Mean Difference | Reports pairwise Cohen's d effect sizes across categories of a grouping variable. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/standardized_mean_difference.md) |

MIP 9.3.0 includes corrected t-test confidence intervals for the selected
significance level and the one-sided or two-sided alternative hypothesis.

## Regression and Survival Analysis

| Algorithm | Description | Documentation |
|---|---|---|
| Linear Regression | Fits an ordinary least squares model for a numerical outcome using numerical and/or categorical covariates. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/LinearRegression.md) |
| Logistic Regression | Models a binary outcome as a function of numerical and/or categorical covariates. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/LogisticRegression.md) |
| Cox Proportional Hazards Regression | Models time-to-event data with a partial likelihood Cox model and an unspecified baseline hazard. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/cox_regression_classical.md) |
| Stacked Cox Regression | Approximates time-to-event modeling by expanding survival data into risk-set rows and fitting logistic regression with time-bin indicators. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/cox_regression_stacked.md) |

## Machine Learning

| Algorithm | Description | Documentation |
|---|---|---|
| K-means | Partitions observations into clusters using numerical variables and squared Euclidean distance. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/k-means.md) |
| Principal Component Analysis | Computes principal components using global standardization and eigendecomposition of the aggregated covariance matrix. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/PCA.md) |
| Gaussian Naive Bayes | Classifies observations with numerical features by modeling each feature as Gaussian within each class. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/NaiveBayesGaussian.md) |
| Gaussian Naive Bayes K-fold Cross-validation | Evaluates Gaussian Naive Bayes with K-fold cross-validation and returns confusion-matrix and fold-level metrics. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/NaiveBayesGaussianCV.md) |
| Categorical Naive Bayes | Classifies observations with nominal features by estimating class-conditional category probabilities. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/NaiveBayesCategorical.md) |
| Categorical Naive Bayes K-fold Cross-validation | Evaluates categorical Naive Bayes with K-fold cross-validation and returns confusion-matrix and fold-level metrics. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/NaiveBayesCategoricalCV.md) |
| Linear SVM | Fits linear support vector classifiers at each site and averages learned coefficients and intercepts. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/SVM.md) |
| Federated Averaging | Combines model parameters learned separately at multiple sites by averaging each named parameter array. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/FederatedAveraging.md) |

## Preprocessing

| Step | Description | Documentation |
|---|---|---|
| Preprocessing Steps | Covers missing-value handling, outlier winsorization, longitudinal transformations, and categorical column creation. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/PreprocessingSteps.md) |
| Outlier Winsorizer | Clips selected numerical variables to bounds computed from Gaussian, IQR, MAD, or quantile rules. | [Documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/outlier_winsorizer.md) |
| PCA Column Creator | Creates numerical principal component score columns for downstream analyses. Fit PCA on selected numerical variables or reuse a fitted PCA result. | [PCA documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/PCA.md#application-integration) |
| K-means Column Creator | Creates a categorical cluster column for downstream analyses. Fit K-means on selected numerical variables or reuse fitted cluster centers. | [K-means documentation](https://github.com/madgik/exaflow/blob/1.4.0/documentation/algorithms/k-means.md#k-means-as-preprocessing) |

In the Analysis Studio, add PCA or K-means columns in the Transformation panel,
then select those columns as inputs to a downstream algorithm. The panel also
supports categorical columns defined by filter-based rules. To prepare variables
before running PCA, configure the applicable preprocessing steps and select the
standard PCA algorithm. See the [notebook guide](notebooks.md) for using
preprocessing in Python.
