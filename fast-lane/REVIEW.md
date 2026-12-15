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
| Queries, keys, values (context changes meaning) | 71 | Q1, 2026-12-06 | 4/10 | 1 | Due now |
| Positional encodings | 69, 70 | Q2, 2026-12-06 | 6/10 | 1 | Due now |
| Scaling by √d, and softmax's own job | 72, 16 | Q3, 2026-12-06 | 5/10 | 1 | Due now |
| Cross-entropy with one-hot targets | 15 | Q4, 2026-12-06 | 7/10 | 1 | Due now |
| Dot product: what its sign and size mean | 4 | Q6, 2026-12-07 | 8/10 | 2 | 2026-12-14 (due now) |
| Cosine similarity vs dot product | 5 | Q7, 2026-12-08 | 8/10 | 2 | 2026-12-15 (due now) |
| Matrix multiply: order and shapes | 2, 3 | Q8, 2026-12-08 | 7/10 | 1 | Due now |

## Review log

### Q5 · Cumulative review: Q1 to Q4 (2026-12-15)

The first review question. It covers the four oldest and weakest ideas in one scene.

**Question:** A tiny transformer reads "I sat by the river bank." Each key and query has 64 numbers.

- **(a)** In one or two sentences: what do the query of "bank" and the keys of the other words do, and why does "bank" end up with a different vector here than in "I put money in the bank"?
- **(b)** A raw dot product of two 64-number vectors is often around ±8. What goes wrong in softmax if we don't divide by √64 = 8? And what is softmax's own job?
- **(c)** If we deleted the positional encodings, what could the model no longer tell apart? Give one example.
- **(d)** At the end, the model gives the true next word a probability of 0.25. Write the loss using the one-hot target, and say roughly what number it is. (Natural log: ln 4 ≈ 1.39.)

**My answer:** *Pending.*
