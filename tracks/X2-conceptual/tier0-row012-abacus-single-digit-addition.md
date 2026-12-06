# Tier 0 · Row 12 · Conceptual: Single-Digit Addition on the Abacus

**Slow Spiral row:** 12, Abacus Mathematics: single-digit addition on the abacus. Beginner (survey).
**Date:** 2026-12-06. **Progress: page 1 of 2 done (friends of 5). Page 2 (friends of 10) is next.**

## ELI5 notes

- **Direct adding:** if the rod has enough free beads, push them in. 2 + 1 means pushing one more earth bead up.
- **The catch:** each rod has only 4 earth beads, so sometimes there aren't enough free ones.
- **Friends of 5:** pairs that add up to 5 (1 and 4, 2 and 3).
- **The trick:** to add a number, add 5 (heaven bead down), then take away its friend (earth beads down).
  - 3 + 4: heaven down (+5), one earth down (−1). Result 7.
  - 2 + 3: heaven down (+5), two earth down (−2). Result 5.
- **Why it matters:** experts never count beads. Each pair is one fixed finger pattern, done by reflex.

---

## Q2 · Add 3 to a rod showing 2 (2026-12-06)

**Question:** (a) Can you add 3 directly? (b) If not, which friend-of-5 move do you use? Bonus: what goes wrong at 8 + 4?

**My answer:**

- (a) No. Only 4 earth beads exist, and 2 are already touching, so only 2 are free.
- (b) Bring the heaven bead down (+5) and send the two earth beads back down (−2).
- (Bonus) To add 4 we'd need the heaven bead plus taking one earth bead away, but at 8 the only heaven bead is already touching the beam. There's no other heaven bead to use.

**Grade: 9/10.** (a) and (b) are exactly right. The bonus spots a real problem, but not the root problem.

**Bonus, sharpened:**

- 8 + 4 = 12. One rod can only show 0 to 9, so **12 can't fit on one rod at all**, whatever beads are left.
- The real fix is to **carry into the next rod** on the left (the tens rod). That's the "friends of 10" trick on page 2.

**Gap left open:** friends of 10 (pairs that add up to 10) and carrying into the next rod.

## Axioms

- **Complements turn hard moves into fixed patterns:** "add 5, take away the friend" swaps a move you can't make for two you can.

## Seedlings

- **X.3 seed:** when an update can't be applied directly (out of range), apply a bigger fixed step and subtract the complement, instead of failing.
- **X.4 seed:** complement tricks are how CPUs subtract too (two's complement). A short note could connect the soroban's design to machine arithmetic.
- **X.5 seed:** when a position limit blocks an order size, reach the same net exposure with one large order plus one offsetting order.
- **X.6 seed:** turn often-used multi-step moves into one learned reflex (a cached macro), the way soroban users learn friend pairs.
