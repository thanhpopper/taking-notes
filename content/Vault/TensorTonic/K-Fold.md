## The K-Fold Procedure

Given a dataset with NN samples and chosen kk value:

**Step 1 - Partition data into k folds**:

fold_size=⌊N/k⌋fold_size=⌊N/k⌋

Each fold contains approximately N/kN/k samples. If NN is not divisible by kk, some folds will have one extra sample.

**Step 2 - Iterate k times**:

- In iteration ii, fold ii becomes the validation set
- The remaining k−1k−1 folds form the training set
- Train the model on training set, evaluate on validation set
- Record the performance metric

**Step 3 - Aggregate results**:

CV_score=1k∑i=1kscoreiCV_score=k1​i=1∑k​scorei​

The final cross-validation score is the average across all folds.