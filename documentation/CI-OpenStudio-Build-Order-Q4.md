# CI: build SAM_OpenStudio before SAM_UI (2026-Q4)

- **Status:** PR into `sow/2026-Q4`, awaiting owner review.
- **Problem:** the workflow built `SAM_UI` without `SAM_OpenStudio`, so it failed with
  `SAM_OpenStudio\build\openstudiolib.dll is missing` (run 52492628024, head `24fafda`).
- **Change:** `.github/workflows/build.yml` clones and builds `SAM_SQLite` and `SAM_OpenStudio` (x64) before
  `SAM_Tas`, in the order `SAM_UI` CI uses. No product code changed.
- **Validation:** hosted `Build (Windows)` on the PR head; see the PR description for the result.
- **Next:** merge, then confirm the build on `sow/2026-Q4`.
