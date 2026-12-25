# Training and Evaluation

[← Back to the learning roadmap](../README.md)

## 17. Training, Validation & Test Data

**In simple words:** Training data is used to fit the model; validation data helps choose settings; test data estimates final performance on held-out examples.

**Everyday example / mental model:** Study materials, practice exam, final exam.

**Key takeaway:** Keep test data separate from model selection.

---

## 18. What is Cross-Validation?

**In simple words:** Cross-validation repeatedly fits and evaluates a model on different partitions to obtain a more informative assessment.

**Everyday example / mental model:** Rotate which subset is used for checking.

**Key takeaway:** The validation procedure should avoid data leakage.

---

## 19. What is K-Fold Cross-Validation?

**In simple words:** In K-fold cross-validation, data is split into K folds; each fold serves once as validation while the other folds serve as training.

**Everyday example / mental model:** With five folds, run five training/validation rounds.

**Key takeaway:** Every fold gets a turn as validation data.

---

## 20. What is Stratified K-Fold?

**In simple words:** Stratified K-fold attempts to preserve class proportions within each fold.

**Everyday example / mental model:** Keep similar proportions of green and red apples in each group.

**Key takeaway:** Stratification is useful for imbalanced classification labels.

---

## 21. Bias vs. Variance

**In simple words:** In statistical learning, bias reflects systematic error from simplifying assumptions; variance reflects sensitivity to differences in training data.

**Everyday example / mental model:** Overly rigid method versus memorizing every example.

**Key takeaway:** Finding a balance can support generalization.

---

## 22. What is a Confusion Matrix?

**In simple words:** A confusion matrix counts predicted versus actual classes, showing true positives, true negatives, false positives, and false negatives.

**Everyday example / mental model:** Predict whether a student is present or absent; each prediction falls into a correct or incorrect category.

**Key takeaway:** It shows the kinds of classification errors.

---

## 23. Accuracy, Precision, Recall & F1 Score

**In simple words:** Accuracy is the fraction of all predictions that are correct. Precision is TP/(TP+FP). Recall is TP/(TP+FN). F1 is the harmonic mean of precision and recall.

**Everyday example / mental model:** For detecting red apples: precision asks how many selected apples are truly red; recall asks how many red apples were found.

**Key takeaway:** Different metrics highlight different trade-offs.

---

## 24. Why Can Accuracy Be Misleading?

**In simple words:** When classes are imbalanced, a majority-class-only model can show high accuracy while failing on the minority class.

**Everyday example / mental model:** Of 100 products, 95 are good and 5 defective. Predicting every product as good gives 95% accuracy but finds zero defects.

**Key takeaway:** Examine class-specific performance and metrics such as recall and precision.

---

*Illustrations for these concepts will be added as original images are prepared and verified.*
