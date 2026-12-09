# Seedling Log

One row per module, with its four one-liners from the X.2 write-up. Reviewed at the end of every tier (X.6). A promoted seed moves into its track folder as real work.

- **Agent (X.3):** if this idea touched the agent's learning code, it would look like ___.
- **Paper (X.4):** if this became a paper angle, the hook would be ___.
- **Trading (X.5):** if this changed how the agent trades, it would be ___.
- **Recursive (X.6):** if this changed how the agent learns to learn, it would be ___.

| Module | Agent (X.3) | Paper (X.4) | Trading (X.5) | Recursive (X.6) |
|---|---|---|---|---|
| Tier0-Row11 Abacus place value | Give the agent's state a fixed place-value layout, so the same token always lands in the same slot. | Representation choice sets the cost of computing (2:5 vs 1:4 abacus moves); a possible follow-up angle to Paper #1. | One canonical encoding per trading signal, so the agent can't double count the same signal in two forms. | Prune redundant internal states: if two states mean the same thing, merge them, the way Japan cut the suanpan's spare beads. |
| Tier0-Row12 Abacus single-digit addition | When an update can't be applied directly (out of range), apply a bigger fixed step and subtract the complement, instead of failing. | Complement tricks are how CPUs subtract too (two's complement); a short note could connect the soroban's design to machine arithmetic. | When a position limit blocks an order size, reach the same net exposure with one large order plus one offsetting order. | Turn often-used multi-step moves into one learned reflex (a cached macro), the way soroban users learn friend pairs. |
