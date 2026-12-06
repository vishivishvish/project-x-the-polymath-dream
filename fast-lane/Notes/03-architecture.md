# Pillar 3: Architecture

Neural nets, then transformers. How a model reads text.

**Progress: 20%.** The core intuitions are there: context changes meaning, attention is a weighted blend, position has to be added, scale matters. Still missing: modern parts (residual stream, LayerNorm, the MLP as memory, KV cache, GQA, MoE, FlashAttention) and building one from scratch.

---

## Q1 · How does "bank" know it's a river bank? (2026-12-06)

**Question:** Explain like I'm 10 what happens inside a transformer when it reads "bank" in "I sat by the river bank." How does it know this isn't a money bank?

**My answer:** The model was trained on a huge corpus and learned word co-occurrences. When "river" and "bank" appear close together, "bank" means the land by the water. It does this through the Key-Query-Value mechanism, but I couldn't explain KQV in ELI5 terms.

**Grade: 4/10.** Right big idea (context decides meaning, learned from data). But "co-occurrence" is the old word2vec way. A transformer works it out live, for each sentence.

**ELI5 notes:**

- "Bank" starts as one blurry vector that means both kinds of bank. Layer by layer, it pulls in information from nearby words, and its vector shifts toward the right meaning.
- Every word makes three things:
  - **Query:** "What am I looking for?"
  - **Key:** a name tag saying "Here's what I offer."
  - **Value:** the actual information it hands over.
- "Bank" sends out the query "Is there a word that tells me which bank I am?" The key from "river" matches well. So "bank" takes a big share of river's value, mixes it in, and now leans toward "riverbank."
- Match score = query · key (a dot product). Softmax turns the scores into percentages that add up to 100. Attention is just a weighted blend of values.

**Gap left open:** explain KQV from memory, then write it in about 20 lines of NumPy.

---

## Q2 · How does word order get in? (2026-12-06)

**Question:** Attention only compares words with each other. So how does the model tell "dog bites man" from "man bites dog"?

**My answer:** Word order matters, and the transformer has a way to include it. Sine and cosine functions are applied to each word's position number, and the result is appended to the word's embedding as input. My information may be outdated.

**Grade: 6/10.** Knows the core idea and the original method.

**ELI5 notes:**

- **Added, not appended.** In the 2017 paper, the sine/cosine position vector is the same size as the word vector, and the two are added together.
- **Not just in training.** Position information goes in every time the model reads text, both in training and in use.
- **Yes, it's outdated.** Most modern open models (Llama, Qwen, Mistral) use **RoPE** (rotary position embeddings).
- **RoPE, ELI5:** picture each query and key as a clock hand. A word's position turns its hand by some angle. When "bites" checks "dog," the match score depends on the angle *between* their hands, meaning how far apart the words are. So the model learns "who is near whom," not just "who is at slot 5."

**Gap left open:** why does a relative position (RoPE) work better than an absolute one?

---

## Q3 · Why divide attention scores by √d? (2026-12-06)

**Question:** The match score is (query · key) / √d, where d is the size of the key vector. Why divide at all? What goes wrong without it?

**My answer:** We want to standardize the scores into a ratio between 0 and 1. As vectors get longer, the dot product keeps getting bigger, so we divide to force it into a ratio.

**Grade: 5/10.** Right that dot products grow with d. But the 0-to-1 job belongs to softmax, not to √d.

**ELI5 notes:**

- **Dividing doesn't give a 0-to-1 number.** After dividing, scores can still be -3 or +7. Softmax is the step that makes percentages.
- **Spread is the problem, not size.** If each number in q and k is random with an average around 0, the dot product adds up d small products. Some are positive and some negative, so they partly cancel. The typical size grows like √d, not d. That's why we divide by √d: it brings the spread back to about 1.
- **Without it:** with d = 128, raw scores sit at ±11 instead of ±1. Softmax gives one word 99.99% and every other word about 0.
- **Why that kills learning:** once softmax locks up like this, nudging the scores barely changes the output. Gradients go to about zero and the model stops learning. This is **softmax saturation**.

**Follow-up I asked:** so √d dampens the differences, so softmax isn't dominated by one outlier?

**Answer:** Almost. Three tweaks:

- It shrinks every score by the same amount. The ranking stays the same, and the top word still wins, just by a smaller gap.
- The goal isn't fairness. Sharp attention is fine when the model *learned* it (like "bank" looking at "river"). The problem is sharpness that comes from vector length alone, before any learning.
- This knob is called **temperature**. Dividing by a bigger number gives a softer, flatter spread. Dividing by a smaller number gives a sharper, winner-take-all one. It's the same "temperature" setting used when a chatbot generates text.

**One-line takeaway:** √d keeps the scores at a steady scale, so softmax stays in its sensitive zone and gradients keep flowing.

**Gap left open:** show with a quick NumPy test how the spread of q · k grows with d.
