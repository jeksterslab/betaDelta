## Release summary

This is a minor update (1.0.7 -> 1.1.0).

- New functions: `RSqDelta()`, `SCorDelta()`, `SCorSqDelta()`, `PCorDelta()`, `DeltaRSqDelta()`, and `FSqDelta()`.
- Selective standardization through `std_y` and `std_x`.
- `DiffBetaDelta()` stops when the slopes are not fully standardized.
- betaSandwich, betaMC, and betaNB are removed from `Suggests`.
- No function was removed or renamed.

## Test environments

- Linux (x86_64, Apptainer image), R 4.6.2: `R CMD check --as-cran` (2026-12-07), Status: 1 NOTE (environment only, see below).
- win-builder (R-devel): TODO (the maintainer runs this before submission).
- GitHub Actions (2026-12-06), all pass: Ubuntu (R-devel, R-release, and the four releases before it; R-devel and R-release on arm64 too), Windows (R-release, also on arm64, and the release before it), and macOS (R-devel and R-release).
- R-hub containers (2026-12-06): ubuntu-clang, ubuntu-gcc16, ubuntu-next, ubuntu-release, nosuggests, donttest, atlas, blis, mkl, lto, nold, gcc16, vnu, clang23, and debian-clang; all pass.

## R CMD check results

Linux (R 4.6.2): 0 errors | 0 warnings | 1 note.

- HTML validation skipped: no `tidy` in the test environment.

TODO: the win-builder results.

## Reverse dependencies

betaMC, betaNB, betaSandwich, and cTMed Suggest betaDelta.
I checked the CRAN versions betaMC 1.3.4, betaNB 1.0.7, betaSandwich 1.0.9, and cTMed 1.0.10 with betaDelta 1.1.0 installed (`R CMD check`): Status OK for all four.
