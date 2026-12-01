# Archive Timeline

Part of the lab [Data Management Policy](../README.md). This document tracks where the archive cutoffs of [Section 4A](../README.md#a-sequential-rolling-archive-general-experiments) currently stand: what is already read-only or in cold storage, what is being moved now, and what is planned next. It is updated whenever a step is carried out or a cutoff changes.

**Last updated:** 1 December 2026

## 1. Current Status

| | Policy cutoff | Status |
|---|---|---|
| Read-only archive | ID < 6500 (up to `Experiments_006400`) | Done (1 December 2026) |
| Cold storage | ID < 4800 (up to `Experiments_004700`) | Done up to `Experiments_004600`; `Experiments_004700` is moved in Step 1 below |

Cutoffs exclude the ID itself: "< 6500" means experiments up to 6499, so `Experiments_006500` stays writable.

## 2. Planned Steps

Group storage is nearly full. Instead of moving experiments one at a time, old experiment folders are moved to cold storage in whole parent folders (`Experiments_00XX00`). Restoring a folder from cold storage goes through IT and takes about a day.

### Step 1, starting 1 December 2026: experiments older than 6 years (29.1 TB)

`Experiments_004700` to `Experiments_005000` (July 2019 to December 2020). The policy already says experiments go to cold storage after 6 years, so this step only catches up.

| Folder | Experiments from | TB |
|---|---|---|
| `Experiments_004700` | Jul 2019 | 6.4 |
| `Experiments_004800` | Nov 2019 | 4.5 |
| `Experiments_004900` | Feb 2020 | 12.9 |
| `Experiments_005000` | Sep 2020 | 5.3 |
| **Total** | | **29.1** |

* Current members: Claudia (14 experiments, 1.3 TB), Fede (45, 1.1 TB), Zsuzsanna (23, 0.1 TB).
* Former members only: 26.6 TB.

When Step 1 is done, the cold storage cutoff becomes **ID < 5100**.

### Step 2, optional, on the data cleanup day (18 December 2026): experiments 4 to 6 years old (35.3 TB)

`Experiments_005100` to `Experiments_005600` (December 2020 to November 2022). This goes beyond what the policy requires. Many of the people who did these experiments have since left the lab, and more than 70% of this data belongs to former members, so moving everything older than 4 years is possible now.

| Folder | Experiments from | TB |
|---|---|---|
| `Experiments_005100` | Dec 2020 | 3.4 |
| `Experiments_005200` | May 2021 | 11.9 |
| `Experiments_005300` | Sep 2021 | 6.0 |
| `Experiments_005400` | Jan 2022 | 2.7 |
| `Experiments_005500` | Apr 2022 | 3.9 |
| `Experiments_005600` | Aug 2022 | 7.3 |
| **Total** | | **35.3** |

* Current members: Fede (59 experiments, 6.5 TB), Dmitry (2, 1.7 TB, shared with Michael Mitter), Zsuzsanna (96, 0.9 TB), Claudia (14, 0.8 TB), Thomas (5, 0.1 TB).
* Former members only: 25.4 TB.

If Step 2 is adopted, the cold storage cutoff becomes **ID < 5700**, and the policy (Section 4A) is changed from "older than 6 years" accordingly.

Steps 1 and 2 together free about 64 TB.

## 3. If Your Experiments Are Affected

* Check that everything you still need from these folders is either not needed on active storage or is copied into a current experiment (see Section 4A of the policy: point your analysis to the old experiment rather than duplicating raw data).
* Tell the cold storage manager before the step starts if a folder must stay on active storage, and why.
* After the move, data can be restored through IT (about one day).

## 4. History

| Date | Change |
|---|---|
| November 2026 | Read-only move of experiments < 6500 started. |
| 1 December 2026 | Read-only move of experiments < 6500 completed: links created in `experiments/` for `Experiments_005900`–`006400`. |
| 1 December 2026 | Step 1 starts (`Experiments_004700`–`005000`); upload of `Experiments_004700` started. |
