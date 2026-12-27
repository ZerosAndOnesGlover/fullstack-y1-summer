# FS 114 · Week 12 · Containers and Pipelines

**Module:** FS 114 · Shipping to Production **Break:** B1 · Summer Break 1 **Dates:** Mon 19 Jul – Fri 23 Jul 2027 **Repository:** `fullstack-y1-summer` **Source materials:** `FS114 Week12` in `4. FS 114 - Shipping to Production`

This folder holds Week 12's answer sheets and the code for its labs and checkpoint. The schedule below is the day-by-day plan; the lectures and briefs are in the source materials.

---

## Schedule

| Day | Morning | Afternoon | Due by 16:00 |
|---|---|---|---|
| Mon 19 Jul | L05 Containers and Docker · Lab 2 Part 1 | T3 | Lab 2 ✅ 1–2 |
| Tue 20 Jul | L06 Compose · Lab 2 Part 2 | T3 | **T3 PR**; Lab 2 ✅ 3 |
| Wed 21 Jul | L07 Continuous Integration · Lab 2 Part 3 | T4 | Lab 2 ✅ 4–5 |
| Thu 22 Jul | **Checkpoint 09:00–10:30** · L08 Continuous Delivery | T4 · Lab 2 Part 4 | **Checkpoint**; Lab 2 ✅ 6 |
| Fri 23 Jul | Project: v0.5 through the pipeline | Project: drills, evidence, release, demo | **T4 PR**, **Project PR**, `v0.5.0` deployed, demo |

---

## Lectures

| # | Lecture |
|---|---|
| L05 | Containers and Docker |
| L06 | Compose |
| L07 | Continuous Integration |
| L08 | Continuous Delivery |

---

## Activities and answer sheets

| Activity | Component | Points | Answer sheet | Code |
|---|---|---|---|---|
| Lab 2: hello-ops in containers | Labs (formative) | 6 | `Lab 2.md` | `lab2/` (its own repo) |
| T3: Applied in containers | Tickets | 100 | `T3.md` | `applied` repo |
| T4: The pipeline | Tickets | 100 | `T4.md` | `applied` repo |
| Checkpoint: Containerise a small service, 90 minutes | Checkpoint | 100 | `Checkpoint.md` | `fs114-checkpoint` repo |
| Project: Applied v0.5: live, released by the pipeline, and a demo | Module Project + Demo | 100 | `Project.md` | `applied` repo |
| Code review: PR for T3 | Code Review | 10 | `CR T3.md` | `applied` repo |
| Code review: PR for T4 | Code Review | 10 | `CR T4.md` | `applied` repo |
| Code review: PR for the v0.5 release | Code Review | 10 | `CR Project.md` | `applied` repo |

Each sheet's header names the brief it is graded against. Labs are formative: their sheet records the ✅ CHECKPOINTs, and the points count toward nothing.

---

## Folders

- `practice/`: lecture try-its and experiments. Ignored by Git, never submitted.
- `lab2/`: Lab 2's code, a Git repo of its own, pushed to GitHub as `fs114-lab2`: Part 3 runs on GitHub Actions. The break repo's `.gitignore` leaves it out; `Lab 2.md` is committed here as usual.
- The Checkpoint is done in its own repo, `fs114-checkpoint`, in `4. Submissions/Repos/`, because the delivery is a pull request. `Checkpoint.md` here links to it.
- Ticket and project code lives in its own repo, cloned in `4. Submissions/Repos/`: `applied`. The answer sheet links to its issue and pull request.

To submit, follow [How each assessment is submitted](../README.md#how-each-assessment-is-submitted) in the module README.
