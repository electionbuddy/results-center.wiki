# Plurality Tallying Reference

This document formalizes the **simple‑plurality (first‑past‑the‑post)** algorithm used in the challenge and enumerates edge cases you should consider when writing tests.

---

## Formal Algorithm Specification

### Notation

* Let **E** be an election.
* Let **q** be a particular question belonging to *E*.
* Let **B** = { *b₁, …, bₙ* } be the set of ballots cast in *E*.
* Each ballot *b* contains a payload `answer_id = b[q]` (possibly `null`).
* Let **A** be the set of all answer IDs available for *q*.

### Algorithm 1 — `PLURALITY‑TALLY(E, q)`

```
Input : Election E, Question q
Output: (W, C, P)
        W — set of winner answer_ids ( ≥ 1 )
        C — map answer_id → integer vote count
        P — map answer_id → float proportion (0 ≤ p ≤ 1)

1  C ← empty map
2  for each ballot b in B do
3      a ← b[q]                          ▷ lookup chosen answer for q
4      if a ≠ null then                  ▷ ignore blank ballots
5          C[a] ← C.get(a, 0) + 1
6
7  N ← Σ_{a∈C} C[a]                      ▷ total valid votes
8  if N = 0 then                         ▷ no ballots case
9      return (∅, {}, {})
10
11 P ← empty map
12 for each a in C do
13     P[a] ← C[a] / N                   ▷ fraction in [0,1]
14
15 maxVotes ← max_{a∈C} C[a]
16 W ← { a | C[a] = maxVotes }           ▷ possibly >1 (tie)
17
18 return (W, C, P)
```

**Time Complexity:** O(|B|) — linear in the number of ballots.
**Space Complexity:** O(|A|) — one counter per distinct answer.

---

## Example JSON Response (`GET /results/:election_id`)

```json
{
  "election_id": 42,
  "questions": [
    {
      "id": 7,
      "prompt": "Who should be chair?",
      "totals": { "31": 6, "32": 4 },
      "percentages": { "31": 0.6, "32": 0.4 },
      "winner_ids": ["31"]
    }
  ]
}
```

---

## Edge‑Case Checklist

* **No ballots cast:** *B = ∅* → return empty winners and counts.
* **Tie:** multiple answers share `maxVotes`; document your tie‑break (e.g., alphabetical, earliest created, random).
* **Blank ballot for q:** ignore ballots with `a = null` for that question; still count their other questions.
* **Invalid answer ID:** if `a` is not in *A*, treat as blank or raise—state your choice.
* **Large N:** algorithm should scale linearly; consider memory impact for high‑volume stress layer.

Use this specification to guide both your implementation and your test suite.
