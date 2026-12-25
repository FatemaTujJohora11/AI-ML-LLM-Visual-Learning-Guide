# LLM Foundations

[← Back to the learning roadmap](../README.md)

## 1. How does an LLM generate an answer?

![How does an LLM generate an answer? infographic](../images/Next-Token%20Prediction%20Explained.png)

**Note:** The illustration shows greedy decoding as a simplified example. During generation, a model may instead sample from the predicted probability distribution; it does not always select the highest-probability token.

**In simple words:** A text-generating LLM generally predicts the next token from the preceding context, appends it, and repeats until the response ends.

**Everyday example / mental model:** Prompt → next-token probabilities → selected token → repeat

**Key takeaway:** Next-token prediction generates the output incrementally.

---

## 2. What is a Token?

![What is a Token? infographic](../images/02-token.png)

**In simple words:** A tokenizer splits text into units such as whole words, parts of words, or punctuation. The units depend on the tokenizer.

**Everyday example / mental model:** The phrase `I love AI` might be represented by separate tokens for `I`, `love`, and `AI`.

**Key takeaway:** Tokens are the units processed by language models.

---

## 3. What is an Embedding?

![What is an Embedding? infographic](../images/03-embedding.png)

**In simple words:** An embedding is a learned numerical vector representation of a token or another item that lets a model work with it mathematically.

**Everyday example / mental model:** A token may be mapped to a vector such as `[0.12, 0.45, ...]`.

**Key takeaway:** Embeddings represent inputs as numbers.

---

## 4. What is Attention?

![What is Attention? infographic](../images/04-attention.png)

**In simple words:** Attention helps a Transformer combine information from relevant positions in an input sequence.

**Everyday example / mental model:** In `The ball rolled because it was round`, relevant words can inform how `it` is processed.

**Key takeaway:** Attention links related information across a sequence.

---

## 5. What is a Transformer?

![What is a Transformer? infographic](../images/05-transformer.png)

**In simple words:** A Transformer is a neural-network architecture built around attention and other computational layers. Many modern LLMs use Transformer-based architectures.

**Everyday example / mental model:** Text → token representations → Transformer layers → output

**Key takeaway:** Transformers provide a powerful architecture for language modeling.

---

## 6. Encoder vs. Decoder

![Encoder vs. Decoder infographic](../images/06-encoder-decoder.png)

**In simple words:** In the original Transformer architecture, the encoder builds contextual representations of input tokens; the decoder generates output tokens using prior outputs and, in encoder–decoder models, encoded input.

**Everyday example / mental model:** For translation, an encoder can process `Hello` while a decoder generates `Bonjour`.

**Key takeaway:** Encoder: represent input. Decoder: generate output.

---

## 7. Three Types of Transformer Models

![Three Types of Transformer Models infographic](../images/07-transformer-types.png)

**In simple words:** Encoder-only models primarily produce contextual representations; decoder-only models are commonly used for autoregressive generation; encoder–decoder models process input and generate outputs.

**Everyday example / mental model:** BERT: encoder-only. GPT-style: decoder-only. T5: encoder–decoder.

**Key takeaway:** Transformer designs serve different purposes.

---

## 8. Training vs. Inference

![Training vs. Inference infographic](../images/08-training-inference.png)

**In simple words:** Training adjusts model parameters using examples and an objective. Inference uses the trained parameters to generate outputs or predictions.

**Everyday example / mental model:** Training = studying examples; inference = answering new questions.

**Key takeaway:** In ordinary inference, the model does not automatically retrain from each question.

---

## 9. What is a Context Window?

![What is a Context Window? infographic](../images/09-context-window.png)

**In simple words:** A context window bounds the tokens available to a model for a given operation. Long conversations may exceed that capacity.

**Everyday example / mental model:** A desk can only hold so many notes at once.

**Key takeaway:** A larger context window can accommodate more tokens, but does not guarantee perfect recall or reasoning.

---

## 10. What are Model Weights?

![What are Model Weights? infographic](../images/10-model-weights.png)

**In simple words:** Weights are learned numerical parameters of a neural network. Optimization changes them during training.

**Everyday example / mental model:** Think of adjustable knobs that change the model's behavior.

**Key takeaway:** Training optimizes numerical parameters.

---

*Original learning illustrations are included where available. Refer to the written explanations for precise definitions.*
