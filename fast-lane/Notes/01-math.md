# Pillar 1: Math

Linear algebra, probability and calculus: the language for everything else.

**Progress: 9%.** Week 1 Q&A is done (vectors, dot products, matrix multiply); the reading and build are left. Dot products, cosine similarity, matrix multiply and shape rules are solid. Weak spot: seeing matrices as actions (transformations). Still to come: L1 and L2 norms, eigenvectors and SVD, probability, calculus.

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

**Gap left open:** L1 and L2 norms (xlsx Row 4). Cosine similarity is covered in the deep dive below.

---

## Deep dive · Cosine similarity and the dot product (2026-12-07)

**Two formulas for the same number:**

- **Algebra:** a · b = a₁b₁ + a₂b₂ + … + aₙbₙ
- **Geometry:** a · b = |a| × |b| × cos θ
  - |a| is the length of a: |a| = √(a₁² + a₂² + … + aₙ²).
  - θ is the angle between the two arrows.
  - cos θ is the "agreement dial": +1 means the same way, 0 means a right angle, −1 means opposite.

**Cosine similarity is the geometry formula solved for the dial:**

cos θ = (a · b) / (|a| × |b|)

- **ELI5:** the dot product mixes two things: how long the arrows are, and how much they agree. Dividing by both lengths removes the length part, so only the agreement part is left.
- **Worked example:** a = [1, 2, 3] and b = [4, 0, −1]. a · b = 1, |a| = √14 ≈ 3.74, |b| = √17 ≈ 4.12. So cos θ = 1 / 15.43 ≈ 0.065, and θ ≈ 86°.
- **Length doesn't count:** double a to [2, 4, 6]. The dot product doubles to 2, but cosine similarity stays at 0.065.

**The shadow picture:**

- Shine a light straight down onto b. a casts a **shadow** on b of length |a| cos θ.
- **a · b = |b| × (the length of a's shadow).**
- Tilt a toward b and the shadow grows, so the dot product grows. Turn a to a right angle and the shadow is gone, so the dot product is 0. Point a backwards and the shadow falls behind the start, so the dot product is negative.

**Where each one shows up in ML:**

- **Cosine similarity:** search, RAG and embedding comparison, where you want meaning, not length.
- **Raw dot product, divided by √d:** attention, where length is allowed to matter, because the model can learn to make important vectors longer.

---

## Q7 · When the dot product and cosine similarity disagree (2026-12-08)

**History note:**

- In the 1840s, Hamilton found a commutative "scalar product" hidden inside the multiplication of quaternion vector parts. That's the ancestor of the dot product ([arXiv 2003.10728](https://arxiv.org/pdf/2003.10728)).
- In 1878, Clifford split the quaternion product into two separate vector products ([McGill history of vectors](https://math.mcgill.ca/labute/courses/133f03/VectorHistory.html)). Around 1880, Gibbs and Heaviside pulled 3D vector calculus out of quaternions, and the dot became its own operation ([arXiv 2003.10728](https://arxiv.org/pdf/2003.10728)).
- Heaviside defended Gibbs's vectors against the quaternionists, and the fight even played out in *Nature* ([arXiv 2010.09679](https://ar5iv.labs.arxiv.org/html/2010.09679)).
- In 1975, Salton, Wong and Yang compared documents by the inner product or by the angle between their vectors, the root of cosine-similarity search ([Salton et al. 1975, CACM](https://www.cs.umd.edu/class/fall2009/cmsc828r/PAPERS/VSM_salton-2.pdf)).
- A myth: the often-cited 1975 overview "A Vector Space Model for Information Retrieval" does not exist; citations to it mix up two other 1975 articles ([ProQuest](https://www.proquest.com/docview/220454097)).

**Question:** q = [1, 1], A = [3, 3], B = [0, 10]. (a) Dot products, and which ranks higher? (b) Cosine similarities, and which ranks higher? (c) Why do they disagree, and which document is closer in meaning? (d) Bonus: when would you want the dot product's ranking?

**My answer:** Doc B ranks higher on the dot product (10) because it has one large number. Doc A ranks higher on cosine similarity, because cosine divides the dot product by both lengths. That's why they disagree. Cosine similarity is the true test of direction, whatever the lengths, and q and A point in exactly the same direction.

**Grade: 8/10.** The reasoning is exactly right. Points lost: not all the numbers were worked out, and the bonus was skipped.

**The full numbers:**

- **Dot products:** q · A = 1×3 + 1×3 = **6**. q · B = 1×0 + 1×10 = **10**. B wins.
- **Lengths:** |q| = √2 ≈ 1.41, |A| = √18 ≈ 4.24, |B| = 10.
- **Cosine similarities:** q with A = 6 / (1.41 × 4.24) = 6 / 6 = **1.0**, the same direction exactly. q with B = 10 / (1.41 × 10) ≈ **0.71**, an angle of 45°. A wins.

**Bonus, explained (when length should count):**

- Sometimes length carries real meaning. In recommender systems, an item's vector often grows longer when it's more popular or more confidently rated. Ranking by dot product then favours items that fit the query *and* are strong overall.
- Attention uses the dot product (divided by √d) for the same reason: the model can learn to make important vectors longer so they win more attention.
- **Rule of thumb:** use cosine when you only care about meaning. Use the dot product when "how much" matters as well as "which way".

**Gap left open:** L1 and L2 norms (xlsx Row 4).

---

## Q8 · Order and shapes in matrix multiply (2026-12-08)

**History note:**

- Binet is recognized as the first to derive the rule for multiplying matrices, in 1812, at the same time as Cauchy ([Knill, Harvard](https://people.math.harvard.edu/~knill/history/matrix/)). Both read proofs of the multiplication theorem at the same meeting of the Institut de France ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/HistTopics/Matrices_and_determinants/)).
- Eisenstein, in his 1844 paper, was the first to think of linear substitutions as forming an algebra ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/HistTopics/Matrices_and_determinants.html)).
- Cayley's 1858 *Memoir on the Theory of Matrices* defined multiplication as "composition" and noted that matrices "are not in general convertible", meaning AB and BA usually differ ([Cayley 1858, CORE](https://core.ac.uk/download/14513002.pdf)).

**ELI5 notes:**

- Each output cell is one dot product: row i of A with column j of B.
- Shape rule: (m × n)(n × p) gives (m × p). The inside numbers must match.
- A matrix is an action on arrows. **AB means "do B first, then A"**, like socks then shoes. So usually AB ≠ BA.

**Question:** A = [[1, 2], [0, 1]], B = [[0, 1], [1, 0]]. (a) Work out AB and BA. (b) B swaps x and y, A shears (slides x by twice y). Why does "swap, then shear" differ from "shear, then swap"? (c) X is 32 × 768, W is 768 × 3072. Shape of XW? Can you compute WX?

**My answer:**

- (a) AB = [[2, 1], [1, 0]]. For example, the 2 is 1×0 + 2×1: row 1 of A with column 1 of B, and the same for each row-column pair. BA = [[0, 1], [1, 2]]. They're clearly not the same.
- (b) I didn't fully understand the question. I got that B swaps the x and y, but not the effect of A or the final answer.
- (c) XW is 32 × 3072. WX can't be computed, because the inside sizes don't match, and they must match to multiply.

**Grade: 7/10.** (a) and (c) are exactly right. (b) was the "matrix as an action" part, and it was missed.

**(b), explained with one arrow:**

- Start with the arrow v = [1, 0]: one step right, zero up.
- **Shear (A)** turns [x, y] into [x + 2y, y]. It slides an arrow sideways by twice its height. A flat arrow (height 0) doesn't move.
- **Swap (B)** turns [x, y] into [y, x].
- **Swap, then shear (that's AB):** swap makes [1, 0] into [0, 1], so now it's standing up. Shear then slides it: [0 + 2×1, 1] = **[2, 1]**.
- **Shear, then swap (that's BA):** shear finds a flat arrow, so [1, 0] stays [1, 0]. Swap then makes it **[0, 1]**.
- **Different endings: [2, 1] versus [0, 1].** These are exactly the first columns of AB and BA from part (a).
- **The idea:** the shear only grabs arrows that have height. Swap first and you *give* the arrow height for the shear to grab. Shear first and there's nothing to grab. That's why order matters.

**On (c):** in a transformer, X (tokens × features) always goes on the left. Each token's row gets dotted with each column of W, giving 3,072 new features per token.

**Gap left open:** seeing matrices as transformations of space (3Blue1Brown chapters 3 and 4 cover this).

---

## Q9 · What matrix multiply costs (2026-12-09)

**The idea:**

- The three-loop method picks one cell (i, j) of the answer, walks k along the shared size, multiplies the pairs, and adds them up. That's one dot product per cell.
- So the cost is easy to count: one multiply for every (i, j, k) combination.
- In attention, Q·Kᵀ compares every token with every other token. So its cost grows with the number of tokens *times itself*. This is the root of why long context is expensive.

**History:** for 2×2 matrices, the school method needs 8 multiplications; Strassen (1969) found a way with 7. In 2022, DeepMind's AlphaTensor (Nature, built on AlphaZero) used reinforcement learning to search for new methods. It rediscovered Strassen's trick and then beat the human records for some sizes: a 4×5 times 5×5 multiply takes 100 multiplications at school, 80 with the best human method, and 76 with AlphaTensor's. Sources: [DeepMind blog](https://deepmind.google/discover/blog/discovering-novel-algorithms-with-alphatensor/), [Nature paper (open access)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9534758).

**Question:** (a) With the three-loop method, how many multiplications does an n × m matrix times an m × p matrix take? (b) In attention, Q and K are each T × d (T tokens, d features). How many multiplications does Q·Kᵀ take? (c) If the context doubles from T to 2T tokens, what happens to that cost, and why does it matter for long-context models?

**Hint:** count the cells in the answer, then count the multiplies inside one cell.

**My answer:** *Pending.*

---

## Week 2 · Eigenvectors, SVD, projections (2026-12-13)

**Status of Week 1:** Q&A done (Q6 to Q8 graded 8, 8, 7, so an average of 7.67). The reading and the matrix multiply build did not happen, so they carry over. Q9 is still open.

**Update (2026-12-14):** the plan moved one week later. Week 1 now runs Dec 7 to Dec 20, and Week 2 starts Dec 21. Q10 below stays as the Week 1 gate re-check and the Week 2 opener.

**Update (2026-12-28):** the plan was reset. Week 1 restarts on Mon, Jan 4, 2027, to finish Q9, the Q10 gate re-check, the reading and the build. Week 2 starts Jan 11.

**ELI5 notes:**

- **A matrix is an action** that moves arrows. Most arrows get turned to point a new way.
- **An eigenvector is a special arrow that doesn't turn.** The action only stretches or squishes it along its own line.
- **The eigenvalue is the stretch amount.** 2 means twice as long. 0.5 means half. −1 means flipped backwards.
- **SVD** says any matrix is three simple steps: turn, stretch along the axes, turn again. Keep only the biggest stretches and you get a small copy that is almost as good. That is how SVD compresses an image.

**History:**

- Hilbert used the words *Eigenfunktion* and *Eigenwert* in his first paper on integral equations in 1904, maybe following Helmholtz's *Eigentöne*. Earlier, Sylvester (1883) called them "latent roots", and Cauchy (1840) gave us "characteristic equation" ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/Miller/mathword/e/)).
- The SVD was first published by Beltrami in 1873. Jordan found it on his own a year later, in 1874 ([Stewart 1993, SIAM Review](https://jontalle.web.engr.illinois.edu/uploads/493/Stewart-SVD-History.93.pdf)).
- Eckart and Young (1936) rediscovered the "keep the biggest stretches" result. It is often called the Eckart-Young theorem, but Schmidt proved it first, in 1907 ([Stewart 1993, SIAM Review](https://jontalle.web.engr.illinois.edu/uploads/493/Stewart-SVD-History.93.pdf)).

**More history (added 2026-12-20):**

- Around 1660, de Witt turned the axes to bring a conic's equation to a simple form. That is diagonalising a symmetric matrix, though he never thought of it that way ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/HistTopics/Matrices_and_determinants.html)).
- In 1826, Cauchy, working on quadratic forms, found the eigenvalues and proved that every real symmetric matrix can be diagonalised ([MacTutor, St Andrews](https://mathshistory.st-andrews.ac.uk/HistTopics/Matrices_and_determinants.html)).

**Check-in (2026-12-20):** Week 1 ended with Q9, Q10, the reading and the matrix multiply build still open. They carry into Week 2. Plan: answer Q10 first (it is also the gate re-check), then Q9, and do the matrix multiply build in the same NumPy session as the SVD build.

**Resources:** 3Blue1Brown's *Essence of Linear Algebra* chapters 3 and 4 (matrices as actions, the Week 1 weak spot) and chapter 14 (eigenvectors). *Mathematics for Machine Learning* chapter 4 (matrix decompositions).

---

## Q10 · Arrows that don't turn (2026-12-13)

**Why this question:** Week 1 averaged 7.67, just under the gate's 8. The weak spot was seeing a matrix as an action. Eigenvectors are that same idea, so this one question is both the re-check and the Week 2 opener.

**Question:** (a) S = [[2, 0], [0, 1]] stretches arrows sideways by 2. Which arrows keep pointing the same way, and how much does each one get stretched? (b) The shear A = [[1, 2], [0, 1]] from Q8 slides an arrow sideways by twice its height. Which arrows does it leave on their own line? (c) In one sentence: why is it useful to know a matrix's eigenvectors?

**Hint:** try the flat arrow [1, 0] and the standing arrow [0, 1] first. In Q8, which arrow did the shear leave alone?

**My answer:** *Pending.*
