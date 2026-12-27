# FS 113 · React

**Module:** FS 113 · React **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 8–10 **Dates:** Mon 21 Jun – Fri 9 Jul 2027 **Credits:** 3 **Prerequisites:** FS 110, FS 112 **Source materials:** `3. FS 113 - React`

FS 113 rebuilds *Applied*'s front end in **React**, against the FS 112 API. You wrote the router, the store and the rendering by hand in FS 110, so every React feature replaces something you know:

- React Router replaces your router
- components and state replace your store and manual re-renders
- JSX replaces your `dom.js`

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [8](week8/README.md) | Components, State and Effects | L01 Why React: Components and JSX · L02 State and Events · L03 Effects and Data Fetching · L04 Lists, Composition and Lifting State |
| [9](week9/README.md) | Routes, Forms, Hooks and a Cache | L05 Routing with React Router · L06 Forms and Validation · L07 Custom Hooks · L08 Data Fetching Done Properly: TanStack Query |
| [10](week10/README.md) | Accounts, Tests, Everyone, and the Release | L09 Authentication in the Client · L10 Testing React · L11 Accessibility and Performance · L12 Building and Shipping a Front End |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (First components, 100 pts); T2 (The board, 100 pts); T3 (Routing and an application page, 100 pts); T4 (Data with TanStack Query, 100 pts); T5 (Sign-in, sign-up and sessions, 100 pts); T6 (Search, polish and accessibility, 100 pts) | `week8/T1.md`, `week8/T2.md`, `week9/T3.md`, `week9/T4.md`, `week10/T5.md`, `week10/T6.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR T5 (PR for T5, 10 pts); CR T6 (PR for T6, 10 pts); CR Project (PR for the v0.4 release, 10 pts) | `week8/CR T1.md`, `week8/CR T2.md`, `week9/CR T3.md`, `week9/CR T4.md`, `week10/CR T5.md`, `week10/CR T6.md`, `week10/CR Project.md` |
| Checkpoint | 10% | Checkpoint (A tag editor component with tests, 90 minutes, 100 pts) | `week10/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Applied v0.4: the React front end, released, and a demo, 100 pts) | `week10/Project.md` |
| Labs | 0% | Lab 1 (A reading list in React, 6 pts); Lab 2 (The reading list, routed, validated and cached, 6 pts); Lab 3 (The reading list: accounts, honest tests, and everyone, 6 pts) | `week8/Lab 1.md`, `week9/Lab 2.md`, `week10/Lab 3.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 113.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | T1–T6, Project |
| `fs113-checkpoint` | Checkpoint (the delivery is a pull request) |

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
