# Talus `experimental/recalib_iter` Calibration/Rebase Investigation

Generated: 2026-06-15 16:37 PDT  
Request: `Read the changes in remote talus/experimental/recalib_iter, especially manual application of calibration coefficients read from TDF to apply to TOF and SCAN values to get MZ and IM (1/k0), and assess whether changes rebase cleanly onto upstream/main.`

## Executive Summary

- Rebase is not clean. `talus/experimental/recalib_iter` is 4 commits after merge-base `50d5c5c`, while `upstream/main` is 68 commits ahead and has been split into multi-crate workspace. Rebase stops on first branch commit with 20 unmerged files, mostly old top-level `src/*` files deleted/relocated upstream.
- Calibration changes are proof-of-concept, not integrated end-to-end. Branch reads `MzCalibration`, `TimsCalibration`, and per-frame `T1`/`T2`/`MzCalibration`, but normal spectrum output still uses old boundary-based converters. Manual user code must fetch calibration data and apply converter(s) itself.
- TOF→m/z formula is plausible for `MzCalibration.ModelType = 1`, but incomplete: it asserts model type 1, ignores `dC2`/frame `T2`, and cannot handle model type 2 seen in local data (`66/264` rows under `~/data`).
- SCAN→IM formula is riskier. It supports only `TimsCalibration.ModelType = 2`, but validation across local TDF files showed 62/268 rows producing negative/out-of-range values with branch formula, likely due missing sign/model/pressure/frame-calibration handling.
- Best path: do not rebase branch wholesale. Port concepts manually into current `crates/timsrust-tdf` + `crates/timsrust-core` architecture, with explicit model support, no panics, and tests against representative `.d` folders and/or Bruker SDK.

## Scope & Assumptions

- Scope: `talus/experimental/recalib_iter`, current `upstream/main`, local compatible `.d` folders under `~/data`.
- Depth: investigation / technical handoff.
- Assumptions: “manual application” means branch need not automatically calibrate every reader, but should expose enough data/formulas to apply TDF coefficients to raw TOF/scan indices.
- Non-goals: no source-code implementation in this pass; only report written.

## Evidence Reviewed

- `git fetch --all --prune` — refreshed `talus` and `upstream` refs.
- `git merge-base upstream/main talus/experimental/recalib_iter` — merge-base `50d5c5c`.
- `git log upstream/main..talus/experimental/recalib_iter --oneline --reverse` — branch has 4 unique commits: `db7fe3f`, `a05af52`, `5f50da4`, `1ae7621`.
- `git diff --name-status $(merge-base)..talus/experimental/recalib_iter` — 35 files changed, including calibration reader additions and frame metadata changes.
- `/tmp/timsrust-recalib-analysis` — detached worktree at `talus/experimental/recalib_iter` used for file inspection and branch tests.
- `/tmp/timsrust-rebase-analysis` — detached worktree used to attempt `git rebase upstream/main`.
- `cargo test -q` in `/tmp/timsrust-recalib-analysis` — branch tests pass: 3 + 3 + 5 tests, with warnings; no failing tests.
- `~/data/**/*.d/analysis.tdf` scan — 263 local TDF directories with `analysis.tdf_bin` found; calibration tables queried with Python/sqlite.

## Findings

### 1. Branch does not rebase cleanly onto `upstream/main`

- Severity/confidence: High / High
- Evidence:
  - `upstream/main = 7f32bbd`; branch `talus/experimental/recalib_iter = 1ae7621`; merge-base `50d5c5c`.
  - Branch commits: `db7fe3f experimental: initial branch commit`, `a05af52 chore: clippy+fmt`, `5f50da4 tweak: simplified ims calculation`, `1ae7621 chore: update parquet version`.
  - Rebase command in isolated worktree: `git rebase upstream/main`; result: `rebase_exit=1` on `db7fe3f`.
  - Unmerged files:
    - `Cargo.lock`, `Cargo.toml`
    - `crates/timsrust-tdf/src/spectrum_reader/dda.rs`
    - `crates/timsrust/src/errors.rs`
    - old deleted/modified paths: `src/domain_converters.rs`, `src/domain_converters/tof_to_mz.rs`, `src/io/readers.rs`, `src/io/readers/file_readers/sql_reader.rs`, `src/io/readers/file_readers/sql_reader/frames.rs`, `src/io/readers/file_readers/tdf_blob_reader.rs`, `src/io/readers/file_readers/tdf_blob_reader/tdf_blobs.rs`, `src/io/readers/frame_reader.rs`, `src/io/readers/precursor_reader/tdf/dda.rs`, `src/io/readers/precursor_reader/tdf/dia.rs`, `src/io/readers/spectrum_reader/tdf.rs`, `src/io/readers/spectrum_reader/tdf/dia.rs`, `src/io/readers/timstof.rs`, `src/lib.rs`, `src/ms_data/frames.rs`, `src/ms_data/metadata.rs`.
- Impact: conflicts are architectural, not small textual conflicts. Upstream moved/split old monolithic `src` into `crates/timsrust-*`; rebasing whole branch will be slow and noisy.
- Recommendation: port calibration ideas manually. Do not resolve conflicts by keeping old `src/*` files.

### 2. Branch reads calibration tables from `analysis.tdf`, but default conversion still uses old metadata boundaries

- Severity/confidence: High / High
- Evidence:
  - New `MzCalibration` reads SQL: `SELECT Id, ModelType, DigitizerTimebase, DigitizerDelay, T1, T2, dC1, dC2, C0, C1, C2, C3, C4 from MzCalibration` (`/tmp/timsrust-recalib-analysis/src/io/readers/file_readers/sql_reader/calibrations.rs:19-39`).
  - New `TimsCalibration` reads SQL: `SELECT Id, ModelType, C0, C1, C2, C3, C4, C5, C6, C7, C8, C9 FROM TimsCalibration` (`calibrations.rs:129-135+`).
  - `SqlFrame` now reads per-frame `T1`, `T2`, `MzCalibration` from `Frames` (`src/io/readers/file_readers/sql_reader/frames.rs:13-21`, `34-36`).
  - `FrameMeta` now stores `FrameCalibration { calibration_id, t1, t2 }` (`src/ms_data/frames.rs:18-23`, `FrameReader` assignment at `src/io/readers/frame_reader.rs:477-481`).
  - `Metadata::get_calibration()` reads both calibration tables and returns wrappers (`src/ms_data/metadata.rs:110-117`).
  - But normal `Metadata::new()` still sets `mz_converter: get_mz_converter(&sql_metadata)?` and `im_converter: get_im_converter(...)` (`src/ms_data/metadata.rs:94-97`), and those functions build boundary converters from `GlobalMetadata` / `NumScans` (`metadata.rs:135-170`).
  - `TDFSpectrumReader` stores `mz_reader: Tof2MzConverter = metadata.mz_converter` (`src/io/readers/spectrum_reader/tdf.rs:21-37`), and `RawSpectrum::finalize()` maps TOF with that converter (`src/io/readers/spectrum_reader/tdf/raw_spectra.rs:62-73`).
- Impact: branch does not automatically apply TDF calibration coefficients to spectra. It exposes enough pieces for manual application, but default reader behavior remains boundary-based.
- Recommendation: if porting, decide explicit API: either calibrated converters are default for TDF, or exposed as opt-in methods with clear frame-context requirements.

### 3. TOF→m/z formula: useful, but model/temperature handling incomplete

- Severity/confidence: Medium / High
- Evidence:
  - `Tof2MzConverter2` fields: `c0`, `c1`, `digitizer_timebase`, `delay` (`src/domain_converters/tof_to_mz.rs:22-28`).
  - Convert formula (`tof_to_mz.rs:31-35`):
    - `time_of_flight = idx * digitizer_timebase + digitizer_delay`
    - `inner = time_of_flight - c0`
    - `mz = c1_corrected * inner^2 / 1e12`
  - Inverse formula (`tof_to_mz.rs:38-41`):
    - `tof = (sqrt(mz * 1e12 / c1_corrected) + c0 - delay) / digitizer_timebase`
  - Calibration constructor (`tof_to_mz.rs:44-85`):
    - requires `MzCalibration` and frame `real_t1`, `_real_t2`
    - `assert_eq!(*model_type, 1)` (`line 65`)
    - requires `C0` and `C1`
    - correction factor: `cf = 1.0 + dc1 * (t1 - real_t1) / 1e6`
    - ignores `dc2`, calibration `T2`, and frame `real_t2` despite comment showing intended formula with `dc2 * (T2_reference - real_t2)`.
  - Local data scan: `MzCalibration` model row counts under `~/data`: `{1: 198, 2: 66}`. Branch converter would panic for model 2 if used.
  - Numeric check on `/Users/dimaavtonomov/data/MSB60571.d` (model 1):
    - `tof 0`: old boundary `20.000000`, calibrated `20.009591` (~479 ppm delta at low end)
    - `tof 200690`: old boundary `410.622577`, calibrated `410.622945` (~0.9 ppm delta)
    - `tof 401379`: old boundary `1299.994326`, calibrated `1299.918317` (~-58.5 ppm delta)
- Impact: formula likely improves/changes m/z mapping, especially edges, but cannot be production default without model 2 and full temperature correction.
- Recommendation: port formula behind explicit model enum. Implement model 1 and model 2 or return typed error. Use `dc2/T2` if valid. Never panic on unsupported calibration in library code.

### 4. SCAN→IM formula is not safe enough yet

- Severity/confidence: High / Medium
- Evidence:
  - Formula source comment (`src/io/readers/file_readers/sql_reader/calibrations.rs:74-78`): `Mobility[1/k0] = 1/(c6+c7/(c2+((c3-c2)/c1)*(scanno-c4-c0)))`.
  - Branch implementation precomputes (`calibrations.rs:122-125`):
    - `slope = (c3 - c2) / c1`
    - `offset = c2 - slope * (c4 + c0)`
    - `im = 1.0 / (c6 + c7 / (offset + slope * scan_no))`
  - Branch supports only `TimsCalibration.ModelType = 2`; missing coefficients or other models panic (`calibrations.rs:96-114`).
  - Local data scan: `TimsCalibration` model row counts under `~/data`: `{2: 268}`.
  - Validation across local `.d` folders using branch formula: 206 rows near `GlobalMetadata` IM bounds; 62 rows negative/outside expected range.
  - Examples producing negative IM:
    - `/Users/dimaavtonomov/data/MSB60571.d`, global IM range `(0.45, 1.45)`, computed at scans `[1, mid, max]`: `[-1.653738, -1.047905, -0.464247]`.
    - `/Users/dimaavtonomov/data/MSB54865.d`, global IM range `(0.45, 1.45)`, computed: `[-1.656768, -1.049305, -0.464510]`.
- Impact: IM conversion as implemented can be physically impossible on real data. It may need sign convention handling, frame `TimsCalibration` reference, pressure/ramp parameters, or separate model behavior.
- Recommendation: treat IM logic as experimental. Validate against Bruker SDK `one_over_k0_to_scan_number` / `scan_num_to_one_over_k0` or known-good outputs before porting as default.

### 5. Current `upstream/main` already has better extension points, but frame-specific calibration clashes with current converter API

- Severity/confidence: Medium / High
- Evidence:
  - Current `crates/timsrust-tdf/src/calibration.rs` has `Tof2MzConverter::Uncalibrated` only (`lines 61-64`) and builds from `GlobalMetadata` `MzAcqRangeLower`, `MzAcqRangeUpper`, `DigitizerNumSamples` (`lines 24-39`, `68-86`).
  - Current `Scan2ImConverter` similarly uses `GlobalMetadata` IM bounds and max `NumScans` (`crates/timsrust-tdf/src/calibration.rs:109-160`).
  - Current `SqlFrame` lacks `T1`, `T2`, `MzCalibration`, `TimsCalibration` (`crates/timsrust-tdf/src/file_readers/sql_reader/frames.rs:5-23`).
  - Current `FrameInfo` has no calibration fields (`crates/timsrust-core/src/frames.rs:130-176`).
  - Facade converter selection already has `sdk`, `patched`, default TDF backends for MZ (`crates/timsrust/src/converters.rs:7-39`) and IM (`converters.rs:82-113`).
- Impact: m/z calibration needs frame temperature (`T1/T2`) and calibration id. Current `Converter<TofIndex, Mz>` has no frame context. Spectrum readers often aggregate TOF indices across multiple frames before m/z conversion, losing frame-specific calibration context.
- Recommendation: model calibrated TDF conversion as frame-aware, e.g. `convert(frame_info, tof)` or apply m/z before grouping raw peaks. Avoid pretending one global `TofIndex -> Mz` converter is fully calibrated when coefficients vary per frame.

## Timeline / Recent Work

| Time | Source | Summary |
| --- | --- | --- |
| branch after `50d5c5c` | `db7fe3f` | Initial recalibration branch. Adds calibration SQL reader, per-frame calibration metadata, `Tof2MzConverter2`, Tims IM formula, reader changes. |
| branch after `db7fe3f` | `a05af52` | Clippy/fmt cleanup. |
| branch after `a05af52` | `5f50da4` | Simplifies IM calculation constants. |
| branch tip | `1ae7621` | Updates parquet version. |
| upstream after `50d5c5c` | 68 commits | Workspace refactor into `crates/*`, current converter facade, SDK/patched hooks. |

## Recommendations / Next Steps

1. Do manual port, not rebase. Start from `upstream/main`; copy concepts into current crate locations.
2. Add calibration table readers under `crates/timsrust-tdf/src/file_readers/sql_reader/calibrations.rs`; keep serde/table-reader style used by current `SqlFrame`.
3. Extend frame metadata carefully:
   - Add `T1`, `T2`, `MzCalibration`, maybe `TimsCalibration`, and possibly `Pressure` to `SqlFrame`.
   - Decide whether `timsrust_core::FrameInfo` should carry calibration metadata, or whether TDF reader keeps side maps keyed by `FrameIndex`.
4. Redesign calibrated TOF conversion as frame-aware:
   - `TofIndex + FrameCalibration -> Mz`, not only `TofIndex -> Mz`.
   - For spectra built from multiple frames, convert before grouping or preserve frame id per peak.
5. Harden formulas:
   - Support `MzCalibration.ModelType = 2` or return typed unsupported error.
   - Use `dC2/T2` if intended by Bruker model.
   - Do not panic on missing coefficients/model mismatch.
   - Validate IM formula with SDK/known data; current branch formula fails on 62 local calibration rows.
6. Add tests using representative local `.d` folders:
   - model 1 m/z (`MSB60571.d`)
   - model 2 m/z (`MSB54865.d`, `MSB51833.d`)
   - positive and negative-sign TimsCalibration cases
   - one file with multiple `TimsCalibration` frame refs (`missing-fgs/MSB69800.d` or listed equivalents).

## Risks, Gaps, Open Questions

- No Bruker SDK comparison was run in this investigation, so formula correctness is inferred from code, metadata bounds, and local table values only.
- `MzCalibration.ModelType = 2` semantics need implementation/research.
- IM formula may need polarity/sign convention, pressure, ramp time, or SDK-style model handling.
- Current facade `patched`/`sdk` hooks may be useful, but full frame-aware calibration likely needs deeper reader changes.
- Existing branch `Metadata::get_calibration()` public API is awkward because it exposes calibration table structs through old private module paths; current workspace lints/API may reject similar shape.

## Appendix: Commands Run

```bash
git status --short --branch
git remote -v
git fetch --all --prune
git merge-base upstream/main talus/experimental/recalib_iter
git rev-list --count $(git merge-base upstream/main talus/experimental/recalib_iter)..talus/experimental/recalib_iter
git rev-list --count $(git merge-base upstream/main talus/experimental/recalib_iter)..upstream/main
git log --oneline --decorate --reverse upstream/main..talus/experimental/recalib_iter
git diff --name-status $(git merge-base upstream/main talus/experimental/recalib_iter)..talus/experimental/recalib_iter
git worktree add --detach /tmp/timsrust-recalib-analysis talus/experimental/recalib_iter
(cd /tmp/timsrust-recalib-analysis && cargo test -q)
git worktree add --detach /tmp/timsrust-rebase-analysis talus/experimental/recalib_iter
(cd /tmp/timsrust-rebase-analysis && git rebase upstream/main)
(cd /tmp/timsrust-rebase-analysis && git diff --name-only --diff-filter=U)
rg -n "Tof2MzConverter2|TimsCalibration|MzCalibration|convert_im|calibration_id|mz_calibration|t1|t2|FrameCalibration|calibrations" /tmp/timsrust-recalib-analysis/src /tmp/timsrust-recalib-analysis/tests -g '!*.ipynb'
rg -n "struct .*Converter|MzCalibration|TimsCalibration|Calibration|tof|scan|one_over|k0|Bruker|sdk|patched|Convert" crates clis README.md -g '!*.ipynb'
python3 scripts/snippets used in-session to enumerate ~/data/**/*.d, inspect sqlite tables, and validate formulas across 263 TDF directories
/Users/dimaavtonomov/.pi/agent/skills/agent-request-report/scripts/new-report-path.sh "investigate talus experimental recalib iter calibration rebase"
```
