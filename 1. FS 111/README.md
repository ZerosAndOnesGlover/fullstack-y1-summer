# FS 111 · SQL & PostgreSQL in Practice

**Module:** FS 111 · SQL & PostgreSQL in Practice **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 3–4 **Dates:** Mon 17 May – Fri 28 May 2027 **Credits:** 2 **Prerequisites:** FS 110 **Source materials:** `1. FS 111 - SQL and PostgreSQL in Practice`

At the end of FS 110, *Applied*'s data lives in one browser's `localStorage`. FS 111 moves it into **PostgreSQL**, in two weeks:

- design the schema, with keys and constraints
- query it, joins and aggregates included
- change it safely, in transactions
- reach it from Node
- evolve it with migrations
- make it fast with indexes you measure

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [3](week3/README.md) | The Relational Database | L01 Relational Databases and psql · L02 Querying One Table · L03 Designing Tables — Keys, Constraints and Relationships · L04 Joins and Aggregation Across Tables |
| [4](week4/README.md) | Changing Data, from Code, at Scale | L05 Changing Data Safely: Transactions · L06 SQL from JavaScript · L07 Migrations and Seeds · L08 Indexes and Query Performance |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (The schema, 100 pts); T2 (A query catalogue, 100 pts); T3 (A PostgreSQL data layer in Node, 100 pts); T4 (Indexes, measured, 100 pts) | `week3/T1.md`, `week3/T2.md`, `week4/T3.md`, `week4/T4.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR Project (PR for the v0.2 release, 10 pts) | `week3/CR T1.md`, `week3/CR T2.md`, `week4/CR T3.md`, `week4/CR T4.md`, `week4/CR Project.md` |
| Checkpoint | 10% | Checkpoint (SQL against an unseen schema, 90 minutes, 100 pts) | `week4/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Applied v0.2: the data layer, an import tool, released, and a demo, 100 pts) | `week4/Project.md` |
| Labs | 0% | Lab 1 (A shop database from scratch, 6 pts); Lab 2 (Transactions, code, migrations and speed, 6 pts) | `week3/Lab 1.md`, `week4/Lab 2.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 111.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | T1–T4, Project |

Each is its own GitHub repo, cloned in `4. Submissions/Repos/`; issues and pull requests are opened there, and the answer sheet links to them. Labs and checkpoints are committed here unless listed above.

---

## How each assessment is submitted

1. Ticket and project work follows the loop in TRACK POLICIES §5 in its own repo: a GitHub issue, a branch, a pull request, review, then a squash merge.
2. Lab and checkpoint code goes in the week folder (`labN/`, `checkpoint/`) unless the brief names a repo of its own.
3. The answer sheet's links are filled in (issue, pull request, deploy URL where the item is deployed, demo recording for projects), its checklist is ticked, and its frontmatter is set to `status: submitted`.
4. The sheet and any lab or checkpoint code are committed to `fullstack-y1-summer` and pushed.
5. After grading, the sheet's `score:` is filled in and its status set to `graded`; `python3 tools/gpa.py --sync --write`, run from `7. Track Registry/`, copies the score into the gradebook.

---

## What is ignored

- `.gitignore` at the repo root applies to every module: dependencies (`node_modules/`), build output (`dist/`, `build/`, `out/`, `target/`, `.gradle/`, `*.class`, `*.apk`, `*.aab`), editor and OS files (`.idea/`, `local.properties`, `.DS_Store`) and secrets (`.env`, `.env.*`; a `.env.example` is still committed).
- The rule `practice/` ignores every week's practice folder, so lecture try-its and experiments stay local. Anything meant for grading goes in `weekN/` itself.
- A folder that is a Git repository of its own (a Git exercise, a sandbox clone) is never committed here: it lives under `practice/` or is listed in `.gitignore` by the brief that creates it.
