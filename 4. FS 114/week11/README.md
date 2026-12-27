# FS 114 · Week 11 · A Server by Hand

**Module:** FS 114 · Shipping to Production **Break:** B1 · Summer Break 1 **Dates:** Mon 12 Jul – Fri 16 Jul 2027 **Repository:** `fullstack-y1-summer` **Source materials:** `FS114 Week11` in `4. FS 114 - Shipping to Production`

This folder holds Week 11's answer sheets and the code for its labs and checkpoint. The schedule below is the day-by-day plan; the lectures and briefs are in the source materials.

---

## Schedule

| Day | Morning | Afternoon | Due by 16:00 |
|---|---|---|---|
| Mon 12 Jul | Syllabus · L01 A Server of Your Own · Lab 1 Part 1 | T1 | Lab 1 ✅ 1–2 |
| Tue 13 Jul | L02 Running the API as a Service · Lab 1 Part 2 | T1 | **T1 PR**; Lab 1 ✅ 3 |
| Wed 14 Jul | L03 nginx and HTTPS · Lab 1 Part 3 | T2 | Lab 1 ✅ 4–5 |
| Thu 15 Jul | L04 Deploying and Operating · Lab 1 Part 4 | T2 | Lab 1 ✅ 6 |
| Fri 16 Jul | T2 | T2 | **T2 PR** |

---

## Lectures

| # | Lecture |
|---|---|
| L01 | A Server of Your Own |
| L02 | Running the API as a Service |
| L03 | nginx and HTTPS |
| L04 | Deploying and Operating |

---

## Activities and answer sheets

| Activity | Component | Points | Answer sheet | Code |
|---|---|---|---|---|
| Lab 1: hello-ops: a service on your own server | Labs (formative) | 6 | `Lab 1.md` | `lab1/` (its own repo) |
| T1: A server for Applied | Tickets | 100 | `T1.md` | `applied` repo |
| T2: One origin over HTTPS, and a deploy script | Tickets | 100 | `T2.md` | `applied` repo |
| Code review: PR for T1 | Code Review | 10 | `CR T1.md` | `applied` repo |
| Code review: PR for T2 | Code Review | 10 | `CR T2.md` | `applied` repo |

Each sheet's header names the brief it is graded against. Labs are formative: their sheet records the ✅ CHECKPOINTs, and the points count toward nothing.

---

## Folders

- `practice/`: lecture try-its and experiments. Ignored by Git, never submitted.
- `lab1/`: Lab 1's code, a Git repo of its own: it deploys with `git archive`, which packs a whole repository, and it is never pushed. The break repo's `.gitignore` leaves it out; `Lab 1.md` is committed here as usual.
- Ticket and project code lives in its own repo, cloned in `4. Submissions/Repos/`: `applied`. The answer sheet links to its issue and pull request.

To submit, follow [How each assessment is submitted](../README.md#how-each-assessment-is-submitted) in the module README.
