# Year 1 · Summer Break · Submissions

**Student:** Adebayo Glover **Track:** Full-Stack Engineer (Web, Mobile, and Desktop), Year 1 (Freshman) **Break:** B1 · Summer Break 1: Mon 26 Apr – Fri 13 Aug 2027 · 16 weeks · 77 days · ~462 hours **Repository:** `fullstack-y1-summer`

This repository holds everything submitted for B1 that does not need a repo of its own: one answer sheet per graded or checked item, and the code written for each lab and checkpoint. Ticket and project code lives in its own repos (see **Repositories**).

---

## Modules

| Folder | Module | Weeks | Dates | Sheets |
|---|---|---|---|---|
| [`0. FS 110/`](0.%20FS%20110/README.md) | JavaScript in Depth | `week0/` – `week2/` | Mon 26 Apr – Fri 14 May 2027 | 18 |
| [`1. FS 111/`](1.%20FS%20111/README.md) | SQL & PostgreSQL in Practice | `week3/` – `week4/` | Mon 17 May – Fri 28 May 2027 | 13 |
| [`2. FS 112/`](2.%20FS%20112/README.md) | Node.js Backend | `week5/` – `week7/` | Tue 1 Jun – Thu 17 Jun 2027 | 14 |
| [`3. FS 113/`](3.%20FS%20113/README.md) | React | `week8/` – `week10/` | Mon 21 Jun – Fri 9 Jul 2027 | 18 |
| [`4. FS 114/`](4.%20FS%20114/README.md) | Shipping to Production | `week11/` – `week12/` | Mon 12 Jul – Fri 23 Jul 2027 | 13 |
| [`5. FS 119/`](5.%20FS%20119/README.md) | Summer Project I | `week13/` – `week15/` | Mon 26 Jul – Fri 13 Aug 2027 | 10 |

Each module folder has a README listing its topics week by week, and each `weekN/` folder has one listing that week's schedule and answer sheets. Weeks are numbered across the break, `week0/` to `week15/`, so each module's folder starts where the previous one ended: FS 111 starts at `week3/`, FS 119 at `week13/`.

Every `weekN/` also has a `practice/` folder for lecture try-its and experiments. It is ignored by Git and never submitted, so anything meant for grading goes in `weekN/` itself.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | FS 110: T1–T6, Project; FS 111: T1–T4, Project; FS 112: T1–T4, Project; FS 113: T1–T6, Project; FS 114: T1–T4, Project |
| `fs110-checkpoint` | FS 110: Checkpoint (the delivery is a pull request) |
| `fs112-checkpoint` | FS 112: Checkpoint (the delivery is a pull request) |
| `fs113-checkpoint` | FS 113: Checkpoint (the delivery is a pull request) |
| `fs114-lab2` | FS 114: Lab 2, kept in `lab2/` of its week folder (Part 3 runs on GitHub Actions) |
| `fs114-checkpoint` | FS 114: Checkpoint (the delivery is a pull request) |
| your FS 119 product's repo | FS 119: M1–M4, Final Product, Demo, Code Review, Postmortem |

These are separate GitHub repos, cloned side by side in `4. Submissions/Repos/`. A repo that carries on across modules collects each module's tickets and project as further pull requests.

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
- Folders that are Git repos of their own, created by a lab: `4. FS 114/week11/lab1/`, `4. FS 114/week12/lab2/`.

---

## Key dates

| Date | |
|---|---|
| Mon 26 Apr | FS 110 begins |
| Thu 13 May | FS 110 Checkpoint 09:00–10:30 |
| Fri 14 May | FS 110 ends: Project PR, `v0.1.0`, demo |
| Mon 17 May | FS 111 begins |
| Thu 27 May | FS 111 Checkpoint 09:00–10:30 |
| Fri 28 May | FS 111 ends: T4 PR, Project PR, `v0.2.0`, demo |
| Mon 31 May | Memorial Day (no classes) |
| Tue 1 Jun | FS 112 begins |
| Wed 16 Jun | FS 112 Checkpoint 09:00–10:30 |
| Thu 17 Jun | FS 112 ends: Project PR, `v0.3.0`, demo |
| Fri 18 Jun | Juneteenth, observed (no classes) |
| Mon 21 Jun | FS 113 begins |
| Mon 5 Jul | Independence Day, observed (no classes) |
| Thu 8 Jul | FS 113 Checkpoint 09:00–10:30 |
| Fri 9 Jul | FS 113 ends: T6 PR, Project PR, `v0.4.0`, demo |
| Mon 12 Jul | FS 114 begins |
| Thu 22 Jul | FS 114 Checkpoint 09:00–10:30 |
| Fri 23 Jul | FS 114 ends: T4 PR, Project PR, `v0.5.0` deployed, demo |
| Mon 26 Jul | FS 119 begins |
| Fri 13 Aug | FS 119 ends: Final Product, Demo, Postmortem |
