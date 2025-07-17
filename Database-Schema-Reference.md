This file outlines the **starter models and columns** that ship with the challenge template.
Feel free to tweak ✏️, remove, or add columns / tables if your solution needs it—just capture changes in your migrations and README.

---

## `Election`

| Column                      | Type         | Notes                             |
| --------------------------- | ------------ | --------------------------------- |
| `id`                        | integer (PK) |                                   |
| `title`                     | string       | Display name shown to voters      |
| `status`                    | string       | Enum: `pending`, `open`, `closed` |
| `starts_at`                 | datetime     | Optional scheduling window        |
| `ends_at`                   | datetime     |                                   |
| `created_at` / `updated_at` | datetime     | Rails timestamps                  |

## `Question`

| Column                      | Type         | Notes                                  |
| --------------------------- | ------------ | -------------------------------------- |
| `id`                        | integer (PK) |                                        |
| `election_id`               | integer (FK) | Belongs to Election                    |
| `prompt`                    | string       | Question text                          |
| `question_type`             | string       | e.g., `single_choice`, `ranked_choice` |
| `position`                  | integer      | Order within the ballot                |
| `created_at` / `updated_at` | datetime     |                                        |

## `Answer`

| Column                      | Type         | Notes                    |
| --------------------------- | ------------ | ------------------------ |
| `id`                        | integer (PK) |                          |
| `question_id`               | integer (FK) | Belongs to Question      |
| `text`                      | string       | Candidate / option label |
| `position`                  | integer      | Order under the question |
| `created_at` / `updated_at` | datetime     |                          |

## `Voter`

| Column                      | Type         | Notes                           |
| --------------------------- | ------------ | ------------------------------- |
| `id`                        | integer (PK) |                                 |
| `election_id`               | integer (FK) | Belongs to Election             |
| `email`                     | string       | Contact—optional in sample data |
| `name`                      | string       | Display name                    |
| `access_token`              | string       | Unique token for ballot link    |
| `ballot_cast_at`            | datetime     | Null until voter submits        |
| `created_at` / `updated_at` | datetime     |                                 |

## `Ballot`

| Column                      | Type         | Notes                                   |
| --------------------------- | ------------ | --------------------------------------- |
| `id`                        | integer (PK) |                                         |
| `voter_id`                  | integer (FK) | One ballot per voter                    |
| `tally_payload`             | JSONB        | Stores selected answer IDs, ranks, etc. |
| `created_at` / `updated_at` | datetime     |                                         |

> **Why JSONB for `Ballot#tally_payload`?**  It keeps the starter schema simple and works for both single‑choice and ranked‑choice layers without extra join tables. Feel free to normalize differently if you prefer.

---

### Optional Join Table (if you normalize)

If you’d rather model answers relationally, introduce:

```text
ballot_answers (
  id          integer PK,
  ballot_id   FK → ballots,
  answer_id   FK → answers,
  rank        integer NULL      -- for ranked ballots
)
```

---

### Indexes & Constraints

* Add FK indexes for every `_id` column.
* Enforce uniqueness on `voter_id` in `ballots` and `access_token` in `voters`.
* Consider partial indexes, JSONB‑path indexes, or enums in Postgres for extras/performance layers.


