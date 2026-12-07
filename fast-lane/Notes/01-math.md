# Pillar 1: Math

Linear algebra, probability and calculus: the language for everything else.

**Progress: 5%.** Week 1 has started (vectors, dot products, matrix multiply). Dot products and shape rules are solid. Still to come: norms and cosine similarity, eigenvectors and SVD, probability, calculus.

---

## Week 1 · Vectors, dot products, matrix multiply (2026-12-07)

**ELI5 notes:**

- **A vector is a list of numbers.** [3, 1] is also an arrow: 3 steps right, 1 step up. In an LLM, every token is a vector of thousands of numbers, called its embedding.
- **The dot product** multiplies matching numbers and adds them up: [1, 2] · [3, 4] = 1×3 + 2×4 = 11.
- **What it means:** big and positive means the arrows point the same way. Zero means they're at right angles. Negative means they point opposite ways. It's the query-key match score in attention.
- **A matrix is a stack of vectors**, set out in rows and columns.
- **A matrix multiply is many dot products at once.** Each output cell is one row of A dotted with one column of B.
- **The shape rule:** (m × n) times (n × p) gives (m × p). The inside numbers must match.
- **Why ML cares:** a neural-net layer is mostly one matrix multiply, and GPUs are matrix-multiply machines.

**History:**

- James Joseph Sylvester coined the word "matrix" in 1850 ([Higham, Manchester](https://eprints.maths.manchester.ac.uk/863/1/cay_syl_07.pdf)).
- Arthur Cayley's 1858 *Memoir on the Theory of Matrices* gave the first abstract definition of a matrix ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/HistTopics/Matrices_and_determinants.html)).
- Grid methods for solving equations go back to China's *Nine Chapters on the Mathematical Art*, around 150 BC ([Oxford history of maths lecture](https://courses.maths.ox.ac.uk/mod/resource/view.php?id=40782)).

---

## Q6 · Dot product, direction, and attention shapes (2026-12-07)

**Question:** a = [1, 2, 3], b = [4, 0, −1]. (a) Work out a · b. (b) Same way, right angles, or opposite, and how can you tell? (c) Q is 5 × 64 and K is 5 × 64. What do you multiply to get every match score, and what's the result's shape?

**My answer:**

- (a) The sum of products of matching entries: 1×4 + 0 + 3×(−1) = 1.
- (b) Weakly the same direction.
- (c) Multiply Q (5 × 64) by the transpose of K (64 × 5). The match scores come out 5 × 5.

**Grade: 8/10.** (a) and (c) are exactly right. (b) is the right answer, but it's missing *how* to tell.

**ELI5 notes on (b):**

- **A raw dot product of 1 doesn't say much on its own,** because it also grows with how long the arrows are. Two long arrows can have a big dot product even when they barely agree.
- **The fix is to divide by both lengths.** This is called **cosine similarity**: cos = a · b / (|a| × |b|).
- **Length** = √(sum of squares). |a| = √14 ≈ 3.74 and |b| = √17 ≈ 4.12.
- **So** cos = 1 / 15.43 ≈ 0.065, which is an angle of about **86°**. That's almost a right angle, leaning only very slightly the same way. "Weakly the same direction" is right, and cosine similarity is how you prove it.
- **Link to Q3:** this is why attention divides by √d. Bigger vectors give bigger dot products, so the scores get scaled back down.

**On (c):** each of the 25 cells is one query dotted with one key. Row i, column j means "how much token i looks at token j."

**Gap left open:** norms (L1, L2) and cosine similarity in more depth (xlsx Row 4).
