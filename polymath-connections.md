# Polymath Connections

Links between fields that turn up while learning. Each one names the fields, says what the link is, how far it goes, and where it could lead. Newest on top.

---

## 1 · Abacus math and low-level CPU / LLM inference arithmetic (2026-12-06)

**Fields:** Abacus Mathematics (Slow Spiral, Tier 0, Rows 11 and 12) and GPU programming and inference engineering (Fast Lane, Pillars 6 and 8).

**The link:**

- **Friends of 5 and Booth recoding:** "add 5, take away the friend" swaps a move you can't make for 2 moves you can. Hardware multipliers use a similar trick, called Booth recoding, to cut the work in each multiply.
- **Carrying into the next rod and the carry chain:** when a rod passes 9, you carry 1 to the left. An adder circuit does the same, bit by bit.
- **Place value and number formats:** each rod's worth depends on where it sits. Number formats like FP8 and FP4 are the same design question: which values can a few bits show, and how does a shared scale stretch them?

**How far it goes:**

- These tricks are already built into the silicon. Software can't change them.
- LLM decoding is often limited by memory bandwidth, not arithmetic speed ([source](https://www.datacamp.com/pl/tutorial/how-llm-inference-works)). So faster adding barely helps. Moving fewer bytes is where the wins are.
- The real lever is **number representation:** fewer bits per weight means fewer bytes moved, which means faster decoding.

**A twist worth keeping:** the soroban follows "one state per meaning" (Row 11 axiom). Hardware sometimes breaks that rule on purpose: carry-save adders let a number have several forms so carries don't have to ripple. So the redundancy that slows a human down can speed up a chip. Knowing when to break the rule is the research skill.

**Where it could lead:**

- Fast Lane Pillar 6 (GPU programming and kernels) and Pillar 8 (inference engineering): low-precision formats and quantization.
- X.4 seed (Row 12): a short note connecting the soroban's design to machine arithmetic.
