# Spaced Review

Learning something once is not enough. Memory fades fast unless you pull it back out at growing gaps. So the Fast Lane keeps testing **everything learned so far**, not just the latest week.

## How it works

- **Boxes.** Every graded idea sits in a box. The box sets how long until it's tested again.

  | Box | Test again after |
  |---|---|
  | 1 | Next session |
  | 2 | 1 week |
  | 3 | 2 weeks |
  | 4 | 1 month |
  | 5 | 3 months |
  | Retired | Final review in Q8 |

- **Moving between boxes.** After any graded answer on an idea, new or review: 8/10 or more moves it **up** one box. Below 8 sends it **back to Box 1**. Next due date = date graded + that box's gap.
- **In every Q&A session,** at least 1 in 3 questions is a review question, drawn from the "Due now" rows below. Lowest box first, then the oldest due date. Where possible, one review question mixes ideas from different weeks, so the past gets tested together rather than one topic at a time.
- **Every Sunday check-in** ends with a 3-question cumulative quiz from the due rows.
- **Every quarter ends** with a full cumulative quiz over everything that quarter taught (in Q1, that's Week 14).
- **No peeking.** Review questions get no re-teaching first. Pulling the answer out of memory is the exercise. The teaching comes after, in the feedback.
- **The gate rule** (see [PLAN.md](PLAN.md)) counts only the week's new questions. Review grades move ideas between boxes and update their status in [LINEAGE.md](LINEAGE.md).

## Review queue

| Idea | LINEAGE # | Last asked | Last grade | Box | Next due |
|---|---|---|---|---|---|
| Queries, keys, values (context changes meaning) | 71 | Q5, 2026-12-15 | 5/10 | 1 | Due now |
| Scaling by √d, and softmax's own job | 72, 16 | Q5, 2026-12-15 | 4/10 | 1 | Due now |
| Cross-entropy with one-hot targets | 15 | Q5, 2026-12-15 | 0/10 | 1 | Due now |
| Rotary position embeddings (RoPE) | 70 | Q2, 2026-12-06 | 6/10 | 1 | Due now |
| Matrix multiply: order and shapes | 2, 3 | Q8, 2026-12-08 | 7/10 | 1 | Due now |
| Dot product: what its sign and size mean | 4 | Q6, 2026-12-07 | 8/10 | 2 | 2026-12-14 (due now) |
| Cosine similarity vs dot product | 5 | Q7, 2026-12-08 | 8/10 | 2 | 2026-12-15 (due now) |
| Why positions are needed (sinusoidal encodings) | 69 | Q5, 2026-12-15 | 9/10 | 2 | 2026-12-22 |

## Review log

### Q5 · Cumulative review: Q1 to Q4 (2026-12-15)

The first review question. It covers the four oldest and weakest ideas in one scene.

**Question:** A tiny transformer reads "I sat by the river bank." Each key and query has 64 numbers.

- **(a)** In one or two sentences: what do the query of "bank" and the keys of the other words do, and why does "bank" end up with a different vector here than in "I put money in the bank"?
- **(b)** A raw dot product of two 64-number vectors is often around ±8. What goes wrong in softmax if we don't divide by √64 = 8? And what is softmax's own job?
- **(c)** If we deleted the positional encodings, what could the model no longer tell apart? Give one example.
- **(d)** At the end, the model gives the true next word a probability of 0.25. Write the loss using the one-hot target, and say roughly what number it is. (Natural log: ln 4 ≈ 1.39.)

**My answer:**

- (a) A dot product is computed between the query and each key. "Bank" has a different vector here because it's surrounded by different words here than in the other sentence.
- (b) Raw dot products will simply be influenced by the magnitudes of the component scalars. Softmax's job is to make sure the differences among the dot products are dampened, as a ratio of the exponential of each one to the sum of exponentials.
- (c) We lose the ability to tell apart "The dog chased the cat" and "The cat chased the dog."
- (d) Don't remember the formula.

**Grade: 4.5/10 overall** ((a) 5, (b) 4, (c) 9, (d) 0). Strong on why positions matter. The other three ideas faded since Q1 to Q4, which is exactly what spaced review is for. They all go back to Box 1.

**Feedback:**

- **(a) 5/10.** The dot product of query and keys is right. The answer stops halfway. The full chain: the dot products become scores, softmax turns them into weights that add up to 1, and "bank" takes a **weighted blend of the other words' values**. "River" gets a big weight, so the blend pulls "bank" toward the land meaning. With "money", the blend pulls it the other way. Memory hook: **the query asks, the keys answer, softmax decides how much, the values get blended.**
- **(b) 4/10.** The softmax formula is right (e to each score, divided by the sum of all of them). But two parts were missed, the same ones as in Q3.
  - **What goes wrong without √d:** scores around ±8 go into e^score, and e^8 is about 3,000 while e^(−8) is about 0.0003. One word grabs almost 100% of the weight. Softmax saturates, its gradients go nearly flat, and learning stalls.
  - **Softmax's own job is not to dampen.** Exponentials actually make gaps bigger. Its job is to turn any scores into positive weights that add up to 1. The dampening is √d's job, done before softmax.
  - Memory hook: **√d is the volume knob. Softmax is the vote counter that turns scores into shares of 100%.**
- **(c) 9/10.** Exactly right, with a perfect example. Without positions, attention sees a bag of words: dot products don't care about order.
- **(d) 0/10.** The formula: loss = −Σ (target × log prediction). With a one-hot target, every term is zero except the true word's, so loss = −log p(true word) = −ln 0.25 = ln 4 ≈ **1.39**. Memory hook: **loss = surprise = minus the log of the chance you gave the right answer.** If you gave it 1, the loss is 0. If you gave it 0.25, the loss is 1.39.

### Q11 · Review: the volume knob and the vote counter (2026-12-15)

Re-test of LINEAGE 72 (scaling by √d) and 16 (softmax), straight after Q5.

**Question:** One word's query is compared with three keys, and d_k = 64. The raw dot products are **[16, 8, 0]**.

- **(a)** What do you do to these scores before softmax, and what numbers do you get?
- **(b)** Put your numbers from (a) through softmax. Roughly what weights come out? (Use e² ≈ 7.4, e¹ ≈ 2.7, e⁰ = 1.)
- **(c)** Now skip step (a) and put [16, 8, 0] straight into softmax. Do the weights come out fairly spread, or does one word take almost everything? Why is that bad for learning?
- **(d)** Does softmax make the gaps between scores bigger or smaller? And name the two things every set of softmax weights always has, whatever scores go in.

**My answer:** *Pending.*

### Q12 · Review: clock hands and dot products (2026-12-20)

Sunday quiz. Tests LINEAGE 70 (RoPE, Week 13) and 4 (dot product, Week 1) together.

**Question:** With RoPE, each word's query or key is a clock hand, and each position turns it 10° more. "dog" is at position 1 and "bites" is at position 2.

- **(a)** What is the angle between the hands of "bites" and "dog" that comes from position alone?
- **(b)** Now the same two words sit at positions 101 and 102. What happens to that angle, and so to their dot product?
- **(c)** In one sentence: why is this better than adding a fixed "slot number" vector to each word?

**My answer:** *Pending.*

### Q13 · Review: order, shapes, and who asks whom (2026-12-20)

Sunday quiz. Tests LINEAGE 2 and 3 (matrix multiply, Week 1) and 71 (queries, keys and values, Week 13) together.

**Question:** X holds 5 tokens, each with 64 numbers (5 × 64). W_Q is 64 × 64.

- **(a)** Which works, X·W_Q or W_Q·X? What shape is the result Q?
- **(b)** R turns an arrow 90° to the left. S doubles its sideways part. Start with [1, 0]. Do "R then S" and "S then R" end in the same place?
- **(c)** In one line each: what does a query do, what does a key do, and what does a value do?

**My answer:** *Pending.*

### Q14 · Review: the loss is the surprise (2026-12-20)

Sunday quiz. Tests LINEAGE 15 (cross-entropy with one-hot targets, Week 3).

**Question:** Two models guess the next word. Model A gives the true word a probability of 0.5. Model B gives it 0.01.

- **(a)** Write the loss with a one-hot target.
- **(b)** Roughly what is the loss for each model? (Use ln 2 ≈ 0.69 and ln 100 ≈ 4.6.)
- **(c)** What is the loss if a model gives the true word a probability of 1?

**My answer:** *Pending.*
