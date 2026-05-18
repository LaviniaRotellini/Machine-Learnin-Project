# Machine-Learnin-Project
Repository for the project due for the **Machine Learning** course at University of Pisa. The project aim is to compare models available through libraries while understanding differences in application and background.  

**Task and dataset:**
- Classification task carried out on the MONK benchmark: 3 tasks of binary classification on artificial datasets with six features. The aim is achieving high accuracy with small, simple models.
- Regression task: 3 target variables (coordinates x, y, z in a 3D space), with 250 training examples and 12 continuous input variables. The evaluation metric is the Mean Euclidean Error (MEE). The blind test set contains 500 patterns without target.

**General experimentation and validation information:**
- Model selection using grid search in the hyperparameters space.
- Validation schema explained in the report (e.g. cross-validation, hold-out).
- Reporting on training error, validation error and internal test error in MEE, without penalty term.
- Learning curves and analysis of the effects of different hyperparameters.
