# Rhino 9 plug-in load failure (NetOffice)

Internal continuity record: do not promote to `master`.

PR: SAM-BIM/SAM_Rhino_UI#18 into `sow/2027-Q1`. Tested content SHA: `c17ebfe21dc4809af324c491a7b8b4627c7b0a3b`.

## Status
Fix implemented and verified locally; awaiting CI and owner review.

## Work completed
Installer test build `v20261229.1` (`SAM_Deploy` `master` `5a4d884c`): both SAM `.rhp` plug-ins failed to load in
Rhino 9.1.26315.13001. Rhino's report names `NetOffice 1.9.7.0` (`net462` only), pulled in via
`SAM.Analytical.UI` -> `SAM.Core.Excel`. Both projects now keep `NetOffice`, `ExcelApi`, `OfficeApi` and `VBIDEApi`
out of the output and delete copies left by earlier builds.

## Decisions and assumptions
- No Rhino command prints to Excel. Grasshopper print components load these libraries from `%APPDATA%\SAM`.
- Excel printing was checked by JIT-compiling the methods only; no Excel file was printed.

## Files changed
- `SAM_Rhino_UI/SAM.Analytical.Rhino.UI/SAM.Analytical.Rhino.UI.csproj`
- `SAM_Rhino_UI/SAM.Analytical.Rhino.Solver.UI/SAM.Analytical.Rhino.Solver.UI.csproj`

## Validation
- Rhino 9.1, compatibility cache cleared, installed `v20261229.1` package: both plug-ins fail; with the four DLLs
  moved out of `packages\9.0\SAM\1.0.0`: both load. Rhino 8.37.26307.15001, DLLs moved out: both load.
- Release build (dependencies from the local sibling `build` folders, output and `APPDATA` redirected):
  `dotnet build SAM.Analytical.Rhino.UI.csproj -c Release -p:Platform=AnyCPU -p:OutputPath=<dir> -p:APPDATA=<dir>`
  -> 0 errors, none of the excluded DLLs in output or copied package.
- Retest note: Rhino caches the verdict in `%LOCALAPPDATA%\McNeel\Rhinoceros\9.0\compat_cache_netcore`.
  An unchanged `.rhp` replays the old result.

## Unresolved
Not yet verified in an installer build. Upgrades need the `SAM_Deploy` `InstallDelete` change.

## Next step
Owner merges this PR (merge commit), then the matching `SAM_Deploy` PR. A release needs both on `master` with the
`SAM_Rhino_UI` pin moved, and owner approval.
