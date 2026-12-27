# FS 110 · JavaScript in Depth

**Module:** FS 110 · JavaScript in Depth **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 0–2 **Dates:** Mon 26 Apr – Fri 14 May 2027 **Credits:** 3 **Prerequisites:** FS 101; CSE PROG 102, CS 102 **Source materials:** `0. FS 110 - JavaScript in Depth`

FS 101 taught enough JavaScript to make a page behave. FS 110 teaches enough to **build software in it**: code that's organised, tested, linted, built and shipped, the way a team expects.

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [0](week0/README.md) | The Language Underneath | L01 Node.js, npm and the JavaScript Toolchain · L02 Scope, Closures and `this` · L03 Prototypes and Classes · L04 Iterators, Generators and Working with Collections |
| [1](week1/README.md) | Correctness | L05 Testing with Vitest · L06 The Event Loop in Depth · L07 Promise Patterns — Composition, Cancellation, Retries · L08 Code Quality — ESLint, Prettier and JSDoc |
| [2](week2/README.md) | Building an Application | L09 Vite and the Front-End Build · L10 Client-Side Routing · L11 State Management by Hand · L12 Single-Page App Quality — Accessibility, Errors, Security and Release |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (The Applied domain model, 100 pts); T2 (Queries, reports and a CLI, 100 pts); T3 (A test suite for the domain, 100 pts); T4 (An async repository with retries and autosave, 100 pts); T5 (The single-page app shell and router, 100 pts); T6 (Views, state and persistence, 100 pts) | `week0/T1.md`, `week0/T2.md`, `week1/T3.md`, `week1/T4.md`, `week2/T5.md`, `week2/T6.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR T5 (PR for T5, 10 pts); CR T6 (PR for T6, 10 pts); CR Project (PR for the v0.1 release, 10 pts) | `week0/CR T1.md`, `week0/CR T2.md`, `week1/CR T3.md`, `week1/CR T4.md`, `week2/CR T5.md`, `week2/CR T6.md`, `week2/CR Project.md` |
| Checkpoint | 10% | Checkpoint (A tested cache module, 90 minutes, 100 pts) | `week2/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Applied v0.1 live on GitHub Pages, and a demo, 100 pts) | `week2/Project.md` |
| Labs | 0% | Lab 1 (The toolchain and the language underneath, 6 pts); Lab 2 (Tests, the event loop and promises, 6 pts); Lab 3 (Build, route and store by hand, 6 pts) | `week0/Lab 1.md`, `week1/Lab 2.md`, `week2/Lab 3.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 110.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | T1–T6, Project |
| `fs110-checkpoint` | Checkpoint (the delivery is a pull request) |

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
