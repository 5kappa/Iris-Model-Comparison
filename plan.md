# One-night homework plan

## Goal and scope

Complete **Comparative Performance Evaluation of Machine Learning Algorithms Using the Iris Dataset** in approximately seven focused hours. Follow `homework-requirements.md` and keep the implementation small enough to explain and reproduce.

Use one Jupyter notebook for data exploration, model fitting, metrics, and plots. Write one report using the required headings. No application, service, database, custom framework, or separate training pipeline is needed.

Skip prediction checks. Explain meaningful decisions briefly as we work, without turning each step into a quiz.

## Deliverables

- `iris_analysis.ipynb`: executable analysis with short explanations and visible outputs.
- `report.md`: a working draft with all required sections, actual results, figures, and references. The student will write and format the final report personally.
- `requirements.txt`: versions of the packages used, captured from the working environment.

Keep figures in the notebook; export only the figures needed for the report. Use scikit-learn's bundled Iris dataset so no separate download or data-cleaning pipeline is necessary. Use NumPy, pandas, Matplotlib, scikit-learn, and Jupyter only as needed.

## Resolve the task definitions

The requirements include linear regression and three classifiers, but do not specify a regression target. Use the following provisional interpretation unless course instructions say otherwise:

| Task | Inputs | Target | Model |
| --- | --- | --- | --- |
| Regression | Sepal length, sepal width, petal width | Petal length | Linear Regression |
| Classification | All four flower measurements | Species | SVM, Decision Tree, Naive Bayes |

Do not use species as a regression input. Explain in the report that regression and classification answer different questions. Compare classifier scores with each other; discuss regression separately. Do not rank R² against classification accuracy.

If the instructor explicitly requires regression on encoded species labels, revise this interpretation and discuss the artificial ordering and distances imposed by those labels. The regression target is the main assignment ambiguity to flag in the draft.

## Minimal evaluation procedure

1. State the question: how do the three classifiers perform on the same held-out Iris examples, and how well can linear regression predict petal length from the other measurements?
2. Inspect dataset shape, feature names and units, class counts, missing values, duplicate rows, and summary statistics. Record observations; do not silently remove duplicate rows.
3. Create one reproducible 80/20 split using `random_state=42` and stratification by species. Reuse the same row indices for both tasks. Note any exact duplicate measurements shared across the partitions as a limitation.
4. Fit ordinary `LinearRegression`, an SVM classifier with standard scaling, `DecisionTreeClassifier(random_state=42)`, and `GaussianNB`. Use default model settings otherwise and record the effective parameters.
5. Put `StandardScaler` and SVM in a scikit-learn pipeline so scaling is learned only from the training data. Fit every model using training rows only. Keep the test set out of model selection.
6. Evaluate regression with MAE, MSE, RMSE, and R². Evaluate each classifier with accuracy and macro-averaged precision, recall, and F1. State the averaging method and handle undefined precision explicitly.
7. Use one classifier comparison table, three confusion matrices displayed together, and a regression actual-versus-predicted plot. For exploration, use a class-count chart and a petal-length-versus-petal-width scatter plot.
8. Report results as observations from this particular split. Explain that the small test set makes scores sensitive to a few predictions. Accept ties and unexpected outcomes; do not tune to improve the reported test score.

Before fitting, record an expectation and one possible confounder in a short notebook note. Separate that expectation from measured findings. Record package versions, target definitions, split settings, and model parameters so the run can be reproduced.

## Report outline

### I. Introduction

1. **Background of the Study:** introduce supervised learning, Iris, and the two prediction tasks; cite reliable sources.
2. **Statement of the Problem:** ask how the classifiers compare and how accurately petal length can be predicted.
3. **Research Objectives:** implement the four models, calculate the specified metrics, and interpret their results.
4. **Significance of the Study:** explain the educational value of a reproducible comparison.
5. **Scope and Limitations:** identify the dataset, features, targets, single split, default model settings, and limited generalizability.

### II. Methodology

1. **Research Design:** quantitative comparative evaluation with a held-out test set.
2. **Dataset Description:** source, sample count, measurements, units, and species.
3. **Data Exploration and Preprocessing:** observed quality checks, descriptive statistics, plots, and SVM scaling.
4. **Data Splitting:** ratio, seed, stratification, and shared row indices.
5. **Machine Learning Model Implementation:** Linear Regression, SVM, Decision Tree, and Naive Bayes; explain each briefly and record settings.
6. **Model Evaluation Metrics:** define all four regression metrics and all four classification metrics, including macro averaging.
7. **Comparative Evaluation Procedure:** same classification inputs and partitions, training-only fitting, and separate regression interpretation.

### III. Results and Discussion

1. **Dataset Exploration and Analysis:** report observed distributions and relationships.
2. **Linear Regression Results and Evaluation:** metric table and actual-versus-predicted plot.
3. **SVM Classification Results and Evaluation:** scores and confusion matrix.
4. **Decision Tree Classification Results and Evaluation:** scores and confusion matrix.
5. **Naive Bayes Classification Results and Evaluation:** scores and confusion matrix.
6. **Comparative Performance Analysis:** classifier comparison table, including ties and error patterns.
7. **Discussion and Interpretation of Findings:** connect findings to model behavior while distinguishing evidence from plausible explanations.

### IV. Conclusion and Recommendations

1. **Summary of Findings:** summarize measured outcomes for both tasks.
2. **Conclusion:** answer the research questions within the study's scope.
3. **Recommendations for Future Research:** repeated stratified evaluation, training-only parameter tuning, and larger or more varied datasets.

Add references in the required citation style. Find and verify sources during drafting for the dataset, algorithms, and metrics; do not invent citations or results.

## Final submission checklist

- Every heading in the homework requirements is covered.
- Regression target and its provisional interpretation are explicit.
- All four models and all eight required metric types are present.
- Classifier scores use the same held-out rows and stated averaging method.
- No target column is included among its own predictors.
- No preprocessing or fitting uses test data.
- Notebook runs from a fresh kernel, in order, without manual state.
- Report tables and figures match the final notebook outputs.
- Figures have readable labels and appropriate units.
- Limitations, package versions, model settings, and sources are recorded.
- Final files open correctly and meet any supplied submission instructions.
