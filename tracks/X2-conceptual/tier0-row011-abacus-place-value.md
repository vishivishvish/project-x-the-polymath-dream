# Tier 0 · Row 11 · Conceptual: Abacus Place Value

**Slow Spiral row:** 11, Abacus Mathematics: bead representation of place value. Beginner (survey).
**Date:** 2026-12-06. **Progress: 1 of 2 abacus rows started.**

## History in 4 lines

- The Chinese **suanpan** has 2 beads above the bar and 5 below (2:5).
- It reached Japan through trade, around the 14th century by one account (others say about 1600, via Korea).
- Japan simplified it, ending with the modern **soroban** (1 bead above, 4 below), which appeared around 1930.
- In a famous contest, soroban expert Kiyoshi Matsuzaki beat an electric calculator in 4 of 5 rounds.

Sources: [Computer History Museum](https://www.computerhistory.org/revolution/calculators/1/1), [Toronto Metropolitan University abacus history](https://www.ecb.torontomu.ca/~elf/abacus/history.html), [Physics Forums intro](https://www.physicsforums.com/insights/?p=23309).

## ELI5 notes

- **Each rod is one digit.** From right to left: ones, tens, hundreds, thousands.
- **The beam** is the bar across the middle. A bead counts only when it's pushed toward the beam.
- **The heaven bead** (top) is worth 5. **The earth beads** (bottom, 4 of them) are worth 1 each.
- **Rod value** = (5 if the heaven bead is down) + (the number of earth beads up). That covers 0 to 9.
- **Zero** means nothing touches the beam. The rod still holds its place.
- **Example:** 704 = hundreds rod (heaven down + 2 earth up), tens rod (empty), ones rod (4 earth up).

---

## Q1 · Show 2,026 on a 4-rod soroban (2026-12-06)

**Question:** Describe each rod from left to right: heaven bead up or down, and how many earth beads up? Bonus: why 4 earth beads per rod, not 5?

**My answer:** Rod 1: two earth beads up. Rod 2: no bead touching. Rod 3: two earth beads up. Rod 4: heaven bead touching and one earth bead touching.

**Grade: 8/10.** All four rods are exactly right. The only point lost was for skipping the bonus.

**Bonus, explained:**

- With 5 earth beads, the number 5 could be shown 2 ways: 5 earth beads up, or the heaven bead down. Two ways to show the same digit means wasted moves and more room for mistakes.
- With 4 earth beads, every digit from 0 to 9 has **exactly one** bead pattern. That means fewer beads to move, faster hands, and fewer errors.
- The idea: **one state per meaning.** Remove anything redundant.

**Gap left open:** single-digit addition on the soroban, especially what happens when a rod "overflows" past 9 (Row 12).

## Axioms

- **Place value:** a symbol's worth depends on where it sits.
- **One state per meaning:** a good representation gives each value exactly one form.

## Seedlings

- **X.3 seed:** give the agent's state a fixed place-value layout, so the same token always lands in the same slot.
- **X.4 seed:** the same number costs different numbers of moves on a 2:5 versus a 1:4 abacus. Representation choice sets the cost of computing, which is a possible follow-up angle to Paper #1.
- **X.5 seed:** one canonical encoding per trading signal, so the agent can't double count the same signal in two forms.
- **X.6 seed:** prune redundant internal states. If two states mean the same thing, merge them, the way Japan cut the suanpan's spare beads.
