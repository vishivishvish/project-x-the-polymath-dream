# Pillar 4: Pretraining and Data

Data, tokenization, synthetic data, and the next-word game.

**Progress: 10%.** Strong intuition on why next-word prediction teaches so much. Still missing: cross-entropy math, tokenization, data pipelines and data quality.

---

## Q4 · The next-word game (2026-12-06)

**Question:** A language model is trained only to guess the next word. (a) How do we score a guess? (b) Why does such a simple game teach grammar, facts and even some reasoning?

**My answer:**

- (a) The real next word gets a probability of 1 and all other words get 0. The surprise for each word is the difference between the real and the predicted probability. Training pushes this surprise toward zero. It's brute-force top-down prediction training.
- (b) The simple objective gains huge power when repeated across trillions of words of internet text. To reduce its surprise, the model is forced to pick up all the grammar, knowledge and reasoning present in that text.

**Grade: 7/10.** Part (b) is strong. Part (a) is close.

**ELI5 notes:**

- **Target: right.** The real word gets 1 and the rest get 0. This is a **one-hot** target.
- **Scoring: not the difference.** The loss is **cross-entropy** = −log(probability the model gave the right word). Surprise grows fast as the model gets more wrong:
  - right word at 90% → loss 0.1
  - right word at 1% → loss 4.6
  - right word at 0.0001% → loss 13.8
  - So being confidently wrong gets punished very hard.
- **Nice twist:** the "difference" idea is the *gradient*. The gradient of cross-entropy through softmax is (predicted − actual) for each word. So my answer described the push the model gets, not the score.
- **Loss never reaches zero, and shouldn't.** After "I ate a ___," many words fit. Language has built-in randomness, so the best possible loss sits above zero. This floor is the **irreducible loss**.
- **Why it learns so much: prediction = compression.** The model has far fewer parameters than the text has words, so it can't memorize everything. The cheapest way to guess well is to learn the rules that made the text: grammar, facts, logic.
- **Name:** this is **self-supervised learning**, because the text labels itself. "Brute-force top-down" isn't a standard term.

**Gap left open:** derive why the gradient of softmax + cross-entropy is (predicted − actual).
