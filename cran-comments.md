## Release summary

This is a minor update (1.0.7 -> 1.1.0).

- New functions: `RSqDelta()`, `SCorDelta()`, `SCorSqDelta()`, `PCorDelta()`, `DeltaRSqDelta()`, and `FSqDelta()`.
- Selective standardization through `std_y` and `std_x`.
- `DiffBetaDelta()` stops when the slopes are not fully standardized.
- betaSandwich, betaMC, and betaNB are removed from `Suggests`.
- No function was removed or renamed.

## Test environments

- Linux (x86_64-pc-linux-gnu, Apptainer image), R 4.6.2: `R CMD check --as-cran` of a local build of the source (2026-12-13), Status: 1 NOTE (see below).
- win-builder (2026-12-13): R-devel (2026-12-12 r91071), R 4.6.2, and R 4.5.3: Status: 1 NOTE (see below).
- GitHub Actions (builds of 2026-12-13): Ubuntu (R-devel, R-release, and the four releases before it; R-devel and R-release on arm64 too), Windows (R-release, also on arm64, and the release before it), and macOS (R-devel and R-release): all pass.
- R-hub containers (2026-12-13): ubuntu-release, ubuntu-next, ubuntu-gcc16, ubuntu-clang, nosuggests, donttest; atlas, blis, mkl; clang23, lto, vnu, gcc16, nold, debian-clang: all pass (the memory group does not run: no compiled code).

## R CMD check results

Linux (above): 0 errors | 0 warnings | 1 note.

- HTML validation skipped: no `tidy` in the test environment.

win-builder: 1 NOTE.

- Possibly misspelled words in DESCRIPTION: "semipartial". The spelling is correct.

## Reverse dependencies

betaMC, betaNB, betaSandwich, and cTMed Suggest betaDelta (`tools::package_dependencies(reverse = TRUE)`, 2026-12-09).
I checked their CRAN versions betaMC 1.3.4, betaNB 1.0.7, betaSandwich 1.0.9, and cTMed 1.0.10 with betaDelta 1.1.0 installed (`R CMD check`, 2026-12-13): Status OK for all four.
