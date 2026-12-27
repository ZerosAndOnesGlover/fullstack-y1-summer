# FS 119 · Summer Project I

**Module:** FS 119 · Summer Project I **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 13–15 **Dates:** Mon 26 Jul – Fri 13 Aug 2027 **Credits:** 3 **Prerequisites:** all of B1 **Source materials:** `5. FS 119 - Summer Project I`

For twelve weeks you built someone else's product. **FS 119 is your own.** You:

- choose a problem, for a real person
- write the proposal, the user stories and the plan
- ship it in three weeks, live, to users who aren't you
- run it the way a team runs a service people rely on

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [13](week13/README.md) | A Plan, a Contract, and a Skeleton | L01 From an Idea to a Plan · L02 The Contract · L03 Clients That Aren't Browsers |
| [14](week14/README.md) | The Core, and Running It Properly | L04 Deploys Nobody Notices · L05 Knowing It's Working · L06 Backups That Leave the Server |
| [15](week15/README.md) | Operable, in Front of People, and 1.0.0 | L07 Launch and Look Back |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Milestones | 30% | M1 (Proposal and walking skeleton, 100 pts); M2 (The core, 100 pts); M3 (Operable, 100 pts); M4 (Beta, 100 pts) | `week13/M1.md`, `week14/M2.md`, `week15/M3.md`, `week15/M4.md` |
| Final Product | 40% | Final Product (v1.0.0, live, with the launch checklist, 100 pts) | `week15/Final Product.md` |
| Demo + Code Review | 20% | Demo (The 5-minute recording on the live site, 100 pts); Code Review (The module's pull requests, as a set, 100 pts) | `week15/Demo.md`, `week15/Code Review.md` |
| Postmortem + Documentation | 10% | Postmortem (The postmortem, the contract, the runbook, the privacy page, the README, 100 pts) | `week15/Postmortem.md` |
| Labs | 0% | Lab 1 (The guestbook with a contract and paging, 3 pts); Lab 2 (The guestbook: unnoticed, watched and backed up, 6 pts) | `week13/Lab 1.md`, `week14/Lab 2.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 119.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| your FS 119 product's repo | M1–M4, Final Product, Demo, Code Review, Postmortem |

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
