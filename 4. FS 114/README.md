# FS 114 · Shipping to Production

**Module:** FS 114 · Shipping to Production **Break:** B1 · Summer Break 1, Year 1 (Freshman), Weeks 11–12 **Dates:** Mon 12 Jul – Fri 23 Jul 2027 **Credits:** 2 **Prerequisites:** FS 112, FS 113 **Source materials:** `4. FS 114 - Shipping to Production`

FS 114 puts *Applied* on the internet. The two weeks do the same job two ways:

- **Week 11, by hand.** A Linux server you lock down yourself, PostgreSQL, the API as a `systemd` service, nginx with a real TLS certificate, and a deploy script with rollback.
- **Week 12, automated.** The same again with Docker, Compose and GitHub Actions, so a pushed tag ships the next version.

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [11](week11/README.md) | A Server by Hand | L01 A Server of Your Own · L02 Running the API as a Service · L03 nginx and HTTPS · L04 Deploying and Operating |
| [12](week12/README.md) | Containers and Pipelines | L05 Containers and Docker · L06 Compose · L07 Continuous Integration · L08 Continuous Delivery |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (A server for Applied, 100 pts); T2 (One origin over HTTPS, and a deploy script, 100 pts); T3 (Applied in containers, 100 pts); T4 (The pipeline, 100 pts) | `week11/T1.md`, `week11/T2.md`, `week12/T3.md`, `week12/T4.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR Project (PR for the v0.5 release, 10 pts) | `week11/CR T1.md`, `week11/CR T2.md`, `week12/CR T3.md`, `week12/CR T4.md`, `week12/CR Project.md` |
| Checkpoint | 10% | Checkpoint (Containerise a small service, 90 minutes, 100 pts) | `week12/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Applied v0.5: live, released by the pipeline, and a demo, 100 pts) | `week12/Project.md` |
| Labs | 0% | Lab 1 (hello-ops: a service on your own server, 6 pts); Lab 2 (hello-ops in containers, 6 pts) | `week11/Lab 1.md`, `week12/Lab 2.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year1 Freshman/1 Summer/FS 114.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied` | T1–T4, Project |
| `fs114-lab2` | Lab 2, kept in `lab2/` of its week folder (Part 3 runs on GitHub Actions) |
| `fs114-checkpoint` | Checkpoint (the delivery is a pull request) |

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
