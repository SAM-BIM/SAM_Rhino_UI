# Project progress: SAM_Rhino_UI (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show 807b7e15e406635b530b0bf27b2ed5ed77bd50fe:PROJECT_PROGRESS.md`.

## Closeout: SAM_Rhino_UI#18 (Rhino 9 plug-in load failure) - 2026-12-30

- **PR/status:** [SAM_Rhino_UI#18](https://github.com/SAM-BIM/SAM_Rhino_UI/pull/18) merged into `sow/2027-Q1` at `6afd7f19c7a91bfb34e6cf9ae1c36926c8ffd3f8` on the owner's instruction. Tested head `06bd678748032cffa62f4fbbe35529811f3f0423` (code at `c17ebfe2`). Fix branch deleted.
- **Work:** `NetOffice`, `ExcelApi`, `OfficeApi` and `VBIDEApi` are no longer in the Rhino package; `NetOffice` is .NET Framework only and Rhino 9 rejected both plug-ins.
- **Files:** the two plug-in `.csproj` files; `documentation/Agent-Continuity-Rhino9-NetOffice-Q1.md`.
- **Validation:** PR checks and [post-merge build](https://github.com/SAM-BIM/SAM_Rhino_UI/actions/runs/52727388831) passed. Installer `v20261229.2` (tester report): both plug-ins load in Rhino 9.1 and 8.37; upgrade over `v20261229.1` removed the old files; Grasshopper `PrintRDS` wrote three PDFs after a template and printer workaround.
- **Remaining gaps:** no review was posted. Revit not tested.
- **Next:** promote to `master` with SAM_Deploy#71 (owner approval).

## Closeout: SAM_Rhino_UI#17 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Rhino_UI#17](https://github.com/SAM-BIM/SAM_Rhino_UI/pull/17) merged into `sow/2027-Q1` at `e175ab0b6b25b9e533539e4bce382880aa5e0fdd` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 0 deferred internal files removed (lists in the PR).
- **Validation:** PR checks passed; post-merge runs: [Build (Windows) success](https://github.com/SAM-BIM/SAM_Rhino_UI/actions/runs/52581172271).
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `807b7e15e406635b530b0bf27b2ed5ed77bd50fe`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `d40655eaeb39f156c7d02bdefa6bb085291fd9e8` after [SAM-BIM/SAM_Rhino_UI#16](https://github.com/SAM-BIM/SAM_Rhino_UI/pull/16) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- No open item is named in the Q4 release entry. Check open PRs and the frozen Q4 record before starting 2027-Q1 work.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
