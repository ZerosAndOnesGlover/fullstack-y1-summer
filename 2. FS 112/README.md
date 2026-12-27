# FS 112 · Node.js Backend

**Module:** FS 112 · Node.js Backend **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 5–7 **Dates:** Tue 1 Jun – Thu 17 Jun 2027 **Credits:** 3 **Prerequisites:** FS 111 **Source materials:** `2. FS 112 - Node.js Backend`

FS 112 builds *Applied*'s **HTTP API**, the server between the database and every client. The foundation comes first:

- **Week 5:** the API on Node's own `node:http`, with routing, parsing and errors by hand
- **Week 6:** the same API on **Express**, made fit to run: tests, logs, configuration, health checks and the security basics
- **Week 7:** **accounts**, with passwords stored properly, sessions, and every user seeing only their own applications

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [5](week5/README.md) | HTTP by Hand | L01 HTTP from the Server Side · L02 Designing a REST API · L03 Reading Requests Safely |
| [6](week6/README.md) | Express, and Running It for Real | L04 Express: What a Framework Automates · L05 Testing an API · L06 Logs, Configuration and Running for Real · L07 API Security Basics |
| [7](week7/README.md) | Accounts | L08 Passwords and Sessions · L09 Tokens and Authorisation |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (The API on `node:http`, 100 pts); T2 (The API on Express, tested, 100 pts); T3 (Fit to run, 100 pts); T4 (Accounts, 100 pts) | `week5/T1.md`, `week6/T2.md`, `week6/T3.md`, `week7/T4.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR Project (PR for the v0.3 release, 10 pts) | `week5/CR T1.md`, `week6/CR T2.md`, `week6/CR T3.md`, `week7/CR T4.md`, `week7/CR Project.md` |
| Checkpoint | 10% | Checkpoint (A small Express API, 90 minutes, 100 pts) | `week7/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Applied v0.3: the API with accounts, released, and a demo, 100 pts) | `week7/Project.md` |
| Labs | 0% | Lab 1 (A link shortener on `node:http`, 6 pts); Lab 2 (The shortener on Express, tested, logged and guarded, 6 pts); Lab 3 (Accounts for the shortener, 6 pts) | `week5/Lab 1.md`, `week6/Lab 2.md`, `week7/Lab 3.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 112.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | T1–T4, Project |
| `fs112-checkpoint` | Checkpoint (the delivery is a pull request) |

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
