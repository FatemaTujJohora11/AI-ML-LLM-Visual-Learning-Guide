# How Models Learn

[← Back to the learning roadmap](../README.md)

## 11. What is a Loss Function?

![What is a Loss Function? infographic](../images/11-loss.png)

**In simple words:** A loss function quantifies how poorly a prediction matches the target according to a chosen objective.

**Everyday example / mental model:** Target = 10, prediction = 6; a suitable loss assigns a penalty to the mismatch.

**Key takeaway:** Lower training loss indicates better fit to that training objective, not necessarily better real-world performance.

---

## 12. What is Gradient Descent?

![What is Gradient Descent? infographic](../images/12-gradient-descent.png)

**In simple words:** Gradient descent is an optimization method that updates parameters in a direction intended to reduce a loss function.

**Everyday example / mental model:** Imagine taking steps downhill to seek a lower point.

**Key takeaway:** Gradients guide weight updates.

---

## 13. What is a Learning Rate?

![What is a Learning Rate? infographic](../images/13-learning-rate.png)

**In simple words:** The learning rate scales the size of each optimizer update.

**Everyday example / mental model:** Tiny downhill steps may take longer; excessively large steps may overshoot.

**Key takeaway:** The learning rate controls update size.

---

## 14. What is Backpropagation?

![What is Backpropagation? infographic](../images/14-backpropagation.png)

**In simple words:** Backpropagation efficiently computes derivatives of a neural network's loss with respect to its parameters using the chain rule.

**Everyday example / mental model:** A student checks which earlier steps contributed to an error.

**Key takeaway:** Backpropagation computes gradients; an optimizer uses them to update weights.

---

## 15. Epoch, Batch & Batch Size

![Epoch, Batch & Batch Size infographic](../images/15-epoch-batch.png)

**In simple words:** An epoch is one pass over the training dataset. A batch is a subset processed together. Batch size is the number of examples in that subset.

**Everyday example / mental model:** Read the whole book once (epoch), several pages at a time (batch), with a chosen number of pages (batch size).

**Key takeaway:** One epoch usually contains multiple batches.

---

## 16. Underfitting, Overfitting & Good Fit

![Underfitting, Overfitting & Good Fit infographic](../images/16-model-fit.png)

**In simple words:** Underfitting means a model cannot capture important patterns; overfitting means it adapts too closely to training data and may generalize poorly.

**Everyday example / mental model:** Not studying enough vs. memorizing practice answers vs. learning principles that transfer to new exam questions.

**Key takeaway:** Aim for generalization to unseen examples.

---

*Original learning illustrations are included where available. Refer to the written explanations for precise definitions.*
