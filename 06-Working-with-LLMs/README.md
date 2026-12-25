# Working with LLMs

[← Back to the learning roadmap](../README.md)

## 31. What is a Prompt?

**In simple words:** A prompt is input supplied to an AI model to guide its response.

**Everyday example / mental model:** `Explain Canadian winters in three simple sentences.`

**Key takeaway:** Clear, specific prompts can yield more useful responses.

---

## 32. System Prompt vs. User Prompt

**In simple words:** System instructions guide an assistant's overall behavior; a user prompt usually supplies the immediate request.

**Everyday example / mental model:** System: `Explain simply.` User: `Explain fractions.`

**Key takeaway:** Instructions have different roles and priority levels.

---

## 33. What is Prompt Engineering?

**In simple words:** Prompt engineering means designing and refining inputs to help obtain outputs suited to a task.

**Everyday example / mental model:** Improve `Explain AI` to `Explain AI to a 10-year-old using an everyday example in three sentences.`

**Key takeaway:** Specify task, audience, context, and output format.

---

## 34. Zero-shot vs. Few-shot Prompting

**In simple words:** Zero-shot prompts supply no examples; few-shot prompts give a few examples to demonstrate the desired pattern.

**Everyday example / mental model:** `I love this movie → positive; I hate this weather → negative. Classify: I love this book.`

**Key takeaway:** Examples can guide the desired response format.

---

## 35. What is Temperature?

**In simple words:** Temperature is a sampling parameter controlling how sharply output token probabilities are weighted. Lower values generally produce more predictable text; higher values encourage more variety.

**Everyday example / mental model:** Coffee-shop name: `Morning Coffee` versus `Moonlight Beans & Dreams`.

**Key takeaway:** Temperature controls randomness, not factual correctness.

---

## 36. What are Top-k and Top-p?

**In simple words:** Top-k restricts selection to a fixed number of most probable tokens. Top-p includes the smallest set whose cumulative probability reaches a threshold.

**Everyday example / mental model:** Top-k = 5 considers five candidates; Top-p = 0.9 retains tokens totaling at least 90% probability.

**Key takeaway:** Both are sampling controls.

---

## 37. What is an API?

**In simple words:** An application programming interface specifies how software components exchange requests and responses. An AI API lets an application ask an AI service to process input.

**Everyday example / mental model:** A restaurant waiter carries an order to the kitchen and brings back the result.

**Key takeaway:** Application → API request → AI service → API response.

---

*Illustrations for these concepts will be added as original images are prepared and verified.*
