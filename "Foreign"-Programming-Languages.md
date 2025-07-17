# Alternative Languages & Frameworks

> **Audience:** Candidates who are stronger in Go, Python, JavaScript/Node, Elixir, Kotlin, C#, etc., and have limited Ruby experience.
>
> **TL;DR:** You *may* implement the challenge in a language other than Ruby **if** you compensate by making your solution easy for us to build, run, and understand. Clear communication becomes part of the assessment.

---

## Why We Default to Ruby

ElectionBuddy’s core platform is a large Ruby on Rails monolith plus a few service components. We default the challenge to Ruby so you can show how quickly you ramp up in our primary stack.

However, we realise great engineers come from many ecosystems. If building in Ruby would mask your actual skills, you can use your strongest language **provided you meet the guidelines below**.

---

## Guidelines for Non‑Ruby Submissions

| # | Requirement                                                                                                                                             | Rationale                               |
| - | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| 1 | **Self‑Contained Environment** – Provide a `Dockerfile` or `docker‑compose.yml` that builds & runs the app with one command (e.g. `docker compose up`). | Removes host‑machine surprises.         |
| 2 | **Clear Startup Docs** – Your README must include exact commands to seed the DB and hit the `/results/:id` endpoint.                                    | We need to reproduce your demo quickly. |
| 3 | **Language‑Specific Tests** – Include unit tests equivalent to the Ruby RSpec spec in the starter kit.                                                  | We measure test discipline.             |
| 4 | **Explainer Section** – Add a short “Bridging to Rails” note: how would you port or integrate this into our Ruby codebase later?                        | Shows architectural empathy.            |
| 5 | **Conform to JSON Contract** – Your endpoint’s response format must exactly match the example in `PLURALITY_TALLY_REFERENCE.md`.                                  | Keeps comparison apples‑to‑apples.      |
| 6 | **Schema Compatibility** – Use the same data model (or documented mapping) so we can reuse seeds or migrate data easily.                                | Ensures fairness across submissions.    |
| 7 | **English Comments & Commits** – If your code/comments use another spoken language, provide English equivalents.                                        | Review efficiency.                      |

Meeting all seven greatly increases reviewability; missing multiple items will weigh against the submission.

---

## Extra Credit

* **Dual‑Stack Demo** – A thin Ruby wrapper (`rack` app) that proxies to your service.
* **CI Script** – GitHub Actions or similar running tests + linter + Docker build.
* **Benchmark** – Compare performance with the reference Ruby implementation.

---

## FAQ

**“Can I mix languages?”** Sure—e.g. keep migrations in Ruby + ActiveRecord but write services in Go. Document the boundaries.

**“Do you accept frameworks like FastAPI, Spring Boot, or ASP.NET?”** Yes, as long as you containerise and follow the response contract.

**“Will a non‑Ruby submission hurt my chances?”** Not if the solution is well‑executed and the guidelines above are met. We may ask extra questions in later interview stages about your plan to work in Ruby day‑to‑day.

---

If in doubt, ask the recruiter for clarification before investing significant time. Happy coding!
