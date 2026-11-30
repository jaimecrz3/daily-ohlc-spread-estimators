# Original reproducibility bundle recovery audit

Created **2026-11-02**. **CURRENT AUDIT - NOT A HISTORICAL RUN ARTIFACT.**

Status: **ORIGINAL_REPRODUCTION_BUNDLE_AUDITED**.

No research, replay, estimation, fitting, source reconstruction, raw modification, Git-history change, push or Drive copy was performed. Only this document and the companion CSV are new project artifacts. Temporary bare repositories outside this project were used solely for read-only backup inspection.

## Finding and exact original locations

Repository: C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1

Current branch: main. Current HEAD: 06a35629f8c4fe52504fb4566939417aee041cc0. This later presentation/administrative commit is NOT asserted to be the historical run commit. Initial working tree: clean.

Replay script: C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1\src\reproduce_final_results.py; SHA-256: 57196b3639dd9f8dc6d16ca4ff81dfab5aed868452fd32773f5f9aa974e61b0d.

All **209 required files** survive at expected local paths; missing required files: **0**. Applicable historical replay hash-gate discrepancies: **0**. Total inventory: **490 files**, including optional archive/model/exhibit evidence.

The companion professor_reproduction_recovery_inventory.csv is the complete file-level dependency table. It includes exact absolute/relative paths, filename, role, requirement, category, size, UTC mtime, current SHA-256, separately identified original hashes and their source, verification, Git status, provenance, private-copy recommendation and Parquet schema/count. Filesystem mtime is NOT an execution timestamp.

| Original file / relative project path | Rows | Bytes | Status | Current SHA-256 |
|---|---:|---:|---|---|
| outputs/diagnostics/provider_run/run_manifest.json |  | 13205 | ORIGINAL_PRESENT_LOCAL | 289658ba5dedb8e7446d2cd8752aea02017c91937caf4b38942558e7a81e5084 |
| data/analytic/primary_provider_panel.parquet | 38232 | 38596689 | ORIGINAL_PRESENT_LOCAL | 792817001bb30b95c9fd65ac61ba9a55de7d4db360a1b998f88bef439f83c27f |
| data/analytic/primary_horse_race_common.parquet | 24377 | 5862539 | ORIGINAL_PRESENT_LOCAL | ccc9193f78565e9dde3efcd4fbf6f5dab3f4a24b647a802384134506db494445 |
| data/analytic/primary_bias_hac_inputs.parquet | 70719 | 703067 | ORIGINAL_PRESENT_LOCAL | f3e8d773d25c25f619bce9307bc6295963109ef5b5982ea5bd47ee337ff6673d |
| data/analytic/robustness/coverage.parquet | 38232 | 172561 | ORIGINAL_PRESENT_LOCAL | a47398d2d5d47d4dbee06d3db1a1eaa8a18d4fd0649c27a9bcb19bcbf2d57cbf |
| data/analytic/robustness/unadjusted_design_outcomes.parquet | 23148 | 21840665 | ORIGINAL_PRESENT_LOCAL | bcd4ef506c7c38ba2ea23c4952f3933d084a6874a4491aaac3f870ef04692f95 |
| data/analytic/cross_fitted_error_predictions.parquet | 292524 | 4504518 | ORIGINAL_PRESENT_LOCAL | 2d91f7783ac7ee3f9ec117b0cff67022ca9a9597e7e333fac5379bb93fb909ab |
| data/analytic/error_model/aligned_features.parquet | 24377 | 1358562 | ORIGINAL_PRESENT_LOCAL | 28ce1addd1252cbc406b389481e2b18e82c953c02119d5a0efd77dc999b379fc |
| data/analytic/error_model/lag1_features.parquet | 24377 | 1397937 | ORIGINAL_PRESENT_LOCAL | 98d08cf34c6ca43517575ce41caae69c5240b29bee6ff475da22d04c0445a3bc |
| data/analytic/error_model/train_test_membership.parquet | 731310 | 2437353 | ORIGINAL_PRESENT_LOCAL | 16f749dda0c2d744e9e323e8d9498a9e94c2505a3b171bb5b7bed4cc00163a63 |

Every path above resolves under the exact repository root. Absolute locations are recorded individually in the CSV. All critical manifest/Parquet files are Git ignored and remain the original existing bytes.

## Actual script dependencies and operational requirements

The full replay script and transitive verification functions were read. Runtime source imports were traced from full source ASTs without executing project modules. Direct calculation inputs are the provider/common panels, coverage, unadjusted outcomes, saved predictions, saved fold importance, and 26 comparison CSVs (8 primary, 10 robustness, 8 error-model). No saved fitted model is loaded by default replay.

The unmodified script also requires hash-only prerequisites: original provider/Step18/Step19 manifests and all applicable protected/source/code/output/analytic targets; design/estimator/statistical freeze manifests and protected outputs; global frozen-spec references; design-eligible keys; benchmark manifest for normalized interface verification; earlier unadjusted-input and boundary manifests; all 11 Bloomberg files and the original raw hash list. Files in Step18/19 diagnostic/result directories are dynamically fingerprinted by snapshot_primary/prior_lock before and after replay. These are real operational dependencies even when their rows enter no calculation.

Requirement labels distinguish REQUIRED_READ, REQUIRED_CODE, REQUIRED_HASH_GATE, REQUIRED_DYNAMIC_LOCK, REQUIRED_COMPARISON and optional archive/provenance. Step20 own manifest/models/features/membership are original provenance, not direct inputs to default replay; their saved hashes were nevertheless checked. data/analytic/reproduction_staging is an OUTPUT directory. Existing staged duplicates were never substituted for originals.

Optional --ingest-bloomberg-to-staging reads the two finalized daily VALUES workbooks and selected_stocks_etfs.csv. It compares normalized daily reference Parquets only if present. Some are independently mandatory hash prerequisites in default replay; the stronger requirement is retained in the CSV. Required scientific packages are imported even where fitting is unused.

## Workspace, Drive and backup search

Recursively inventoried 3962 workspace files, including ignored/untracked/relevant hidden files. Git internals, virtual environment and bytecode caches were skipped. Exact filename matches, including alternate locations, are recorded in the CSV. All required files were found at their expected locations; no broad unrelated-drive scan was needed. Related parent project entries and packaging backup locations were inspected.

Private Drive was checked READ-ONLY at G:\.shortcut-targets-by-id\13PTO0aUPEI1FS54VFNyoccpMW-Usfbxg\MMF2026\student_workspaces\corzo_galdo_jaime\Project_1\Project_1\ .

Current Drive inventory: **251 files, 0 Parquet files, 0 run_manifest.json files**. Its DELIVERY_MANIFEST explicitly says interim/analytic/provider-row/prediction/model panels were intentionally absent. This confirms a packaging omission, not loss of local originals. Historical Step24 validation reported 252 files; current count differs by one. This targeted audit does not claim full Drive-byte reconciliation.

Both external original Git bundles were inspected without changing them or the main repository:
- C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1_before_final_cleanup.bundle; 9,378,958 bytes; current SHA-256 4f340481e6691990bf21a09126264afb396bb4f5ce9ce95430f57d6576438c27.
- C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1_working_tree_before_cleanup.bundle; 11,489,251 bytes; current SHA-256 2876046aec58e7aac5eaf43215414dd2ad230546c8d195a0cc9bc6b04a73b6b7.

Temporary bare inspection repositories: C:\Users\Usuario\AppData\Local\Temp\project1_bundle_audit_7vgjkve_\project_1_before_final_cleanup.git and project_1_working_tree_before_cleanup.git in the same directory. All reachable object paths were inspected. Neither bundle contains the requested provider manifest, coverage, unadjusted outcomes, predictions, aligned features or provider panel. Both contain a DIFFERENT legacy outputs/diagnostics/run_manifest.json; it was not substituted. No recovery extraction was necessary. Bundle absence cannot establish that ignored files were never saved.

## Original provider-run manifest

Classification **A. ORIGINAL_PRESENT_LOCAL**. Its current hash equals the original Step18 prior_manifest_sha256. No replacement manifest was created.

It records status PROVIDER_RUN_VALIDATED_FOR_HORSE_RACE, 59 protected hashes, 19 daily-source hashes, 5 code hashes, 11 output hashes, provider-panel hash and tests.

Run timestamp: **NOT RECORDED**. Git run commit: **NOT RECORDED**. Python/package versions: **NOT RECORDED in this manifest**. Execution command: **NOT RECORDED**. Configuration is evidenced by protected/frozen-spec hashes. Separate surviving environment records are listed below. No absent field was added or inferred from mtime.

## Original predictions, features and membership

The original prediction file has **292,524 rows**, **4,504,518 bytes**, SHA-256 **2d91f7783ac7ee3f9ec117b0cff67022ca9a9597e7e333fac5379bb93fb909ab**. It matches original Step20 analytic_sha256. Parquet metadata/schema was read; predictions were not recomputed.

Prediction columns: asset_class, asset, target_date, liquidity_tier, row_id, actual_target, cross_fitted_prediction, baseline_prediction, fold, estimator, target_type, variant, fit_status, failure_reason.

292,524 saved rows span three methods, two targets and aligned/placebo variants. The exact bytes, rather than predictions reconstructed from summary metrics, survive. All original Step20 analytic hashes match.

- data/analytic/error_model/aligned_features.parquet: 24,377 rows; 1,358,562 bytes; SHA-256 28ce1addd1252cbc406b389481e2b18e82c953c02119d5a0efd77dc999b379fc.
- data/analytic/error_model/lag1_features.parquet: 24,377 rows; 1,397,937 bytes; SHA-256 98d08cf34c6ca43517575ce41caae69c5240b29bee6ff475da22d04c0445a3bc.
- data/analytic/error_model/train_test_membership.parquet: 731,310 rows; 2,437,353 bytes; SHA-256 16f749dda0c2d744e9e323e8d9498a9e94c2505a3b171bb5b7bed4cc00163a63.

60 original fitted fold-model joblib files, exact date assignments and preprocessing records survive in data/analytic/error_model/. They were hashed only, never unpickled/loaded/refitted. Original Step20 review/spec/validation survive. Model: HistGradientBoostingRegressor, not XGBoost.

## Historical code/configuration version

Historical run commit: **NOT RECORDED** in the original provider/Step18/19/20 manifests or validations examined. Exact analytical source fingerprints and frozen configuration hashes survive and match. Do not call current HEAD the original run version.

Corresponding preserved CODE SNAPSHOT: project_1_working_tree_before_cleanup.bundle commit **56ae95cb30511bae2ed6599bcbfbb8f20ae0cb2f**, 2026-10-19 safety checkpoint; rewritten counterpart 723a12a6c5590cfb36e7d754d5659dad1eee4797. Eight scripts were independently compared byte-for-byte and match: reproduce_final_results, provider_run, provider_run_io, primary_horse_race, primary_robustness, cross_fitted_error_model, spread_estimators, estimator_windows. This later archival snapshot is not evidence of a run-time commit.

All encountered benchmark/daily-input/universe/calendar/estimator/statistical/weighting/HAC/error-model specs and source scripts appear in the CSV with provenance hashes. Restore original diagnostic paths; public config/frozen mirrors alone do not supply all manifests and licensed daily inputs.

One expanded provenance discrepancy: tests/test_global_design_freeze.py was subsequently changed for explicitly authorized documentation tests. Its old Step14 hash is preserved byte-for-byte in outputs/reproducibility/historical_test_global_design_freeze.py.txt: c42bac7cb940d23b511c97c9d0003c5994f210f410fb4bd0efacffe75147975f. The current test hash differs, as recorded in the inventory. The old code_sha256 entry is NOT checked by default source.verify_frozen (which checks output/protected hashes). This is not an analytic-formula discrepancy and was not repaired or bypassed.

## Historical environment evidence

Original evidence: Step18 run_manifest environment; Step20 step20_cross_fitted_error_model_spec.yaml environment; Step21 saved environment.json and environment_requirements.txt. The saved Step21 full environment is not proof of every package version at every earlier run. Step18/20 explicitly record Python/numpy/pandas; Step20 also records sklearn. Current pip freeze was NOT run.

| Package | Exact saved version | Evidence scope |
|---|---|---|
| Python | 3.12.10 (tags/v3.12.10:0cc8128, Apr  8 2025, 12:21:36) [MSC v.1943 64 bit (AMD64)] | Step18/20 and Step21 |
| pandas | 3.0.6 | Step18/20 and Step21 |
| numpy | 2.5.3 | Step18/20 and Step21 |
| scipy | 1.18.1 | Saved Step21 package list |
| scikit-learn | 1.9.1 | Step20 and Step21 |
| statsmodels | 0.14.6 | Saved Step21 package list |
| pyarrow | 25.0.1 | Saved Step21 package list |
| joblib | 1.6.0 | Saved Step21 package list |
| threadpoolctl | 3.7.0 | Saved Step21 package list |
| PyYAML | 6.0.3 | Saved Step21 package list |
| openpyxl | 3.1.5 | Saved Step21 package list |
| matplotlib | 3.11.2 | Saved Step21 package list |
| tzdata | 2026.4 | Saved Step21 package list |
| RiskLabAI | 3.1.0 | Saved Step21 package list |

No XGBoost model/dependency was inferred. A full exact Step17 package snapshot was NOT RECORDED in its manifest; do not fabricate one from current packages.

## Original execution command evidence

Exact historical shell invocation for provider/replay: **HISTORICAL COMMAND NOT RECORDED** in inspected original manifests/validation artifacts. Documented canonical commands, not shell execution receipts:

- Provider: .venv/Scripts/python.exe -B src/provider_run.py --run-tests (final reproduction guide).
- Saved-result replay: .venv/Scripts/python.exe -B src/reproduce_final_results.py (final reproduction guide).
- Step20 model fit, NOT run today: .venv/Scripts/python.exe -B src/cross_fitted_error_model.py --run-tests (original review).

Original final-artifact validation records 26 frozen-derived replay tables reconciled. This is historical success evidence, not a newly executed replay or exact shell log.

## Original input hashes and saved submitted outputs

All **11 original Bloomberg acquisition hashes** match current local files. The original SHA manifest was read, never regenerated. Original relative paths remain unchanged; historical recorded and current recomputed values are separate CSV columns.

First Rate fingerprints survive in data/analytic/provider_run/source_scan_audit.csv: **74 source-file rows**, **2,331,082,185 bytes** historically scanned. It records source filenames/class/asset, full SHA-256, size, mtime_ns, scanned/retained rows. roll_*.json preserve cache keys and scans. These are ORIGINAL RECORDED fingerprints; First Rate raw files were NOT reread/rehashed today.

Expanded original-manifest comparisons: **494 references**, **493 match**, **1 differ** (the preserved historical test noted above). Actual default-replay hash prerequisites: **0 discrepancies**. Standalone Step18 prior-manifest/provider-panel links also match.

Saved output inventory: **62 aggregate/exhibit files**. **62 have historical hashes** in inspected manifests and all match. Other files have current verification hashes only where no original hash was located. Nothing was regenerated.

- outputs/results/primary/ : 8 files.
- outputs/results/robustness/ : 10 files.
- outputs/results/error_model/ : 9 files.
- outputs/tables/ : 21 files.
- outputs/figures/ : 13 files.

Step21 master outputs/results/final_results_master.csv is included. Original validation records 26,630 reconciled numeric values, 32 source tables, 331 tests passed / 0 failed. These are HISTORICAL tests; no tests or analysis were rerun in this recovery audit.

## Sufficiency, missing evidence and recommended private copy set

Located inputs and matching applicable hash prerequisites are sufficient for the saved-derived default replay in a separately authorized, licensed, repository-shaped replica with the recorded environment and compatible Git ignore rules. Execution was expressly forbidden: **runtime success is not newly certified**. Full-from-raw reconstruction separately needs official First Rate access and is not newly certified.

No required manifest/analytic/prediction file is NOT_FOUND. Nothing is classified CONFIRMED_NEVER_SAVED. Missing provenance fields are exact run commit and historical shell invocation; the provider manifest itself also lacks timestamp/environment fields. Do not fill those gaps with current HEAD/mtime/current packages.

Recommended PRIVATE-only copy set - recommendation ONLY; nothing copied:

1. Every REQUIRED_* inventory row at its exact relative path: original manifests, protected diagnostics, source daily panels, analytics, code/config/test prerequisites, raw hash list/targets and saved comparison results. Existing Bloomberg files in Drive should be verified rather than duplicated.
2. Original outputs/diagnostics/error_model/ and data/analytic/error_model/ plus data/analytic/cross_fitted_error_predictions.parquet, preserving Step20 manifest, features, membership, preprocessing and models. Models are archival support, not replay inputs.
3. Original Step17 source_scan_audit.csv and roll_*.json metadata plus historical environment/guide records. Optional provider cache Parquets/raw-to-final captures are separately labelled OPTIONAL_ARCHIVE; these licensed observations are not needed for saved-metric replay. Include only if required for an authorized full source/hand audit.
4. Existing source/tests, frozen specs/calendars and saved aggregate outputs already delivered. Preserve relative paths and hashes. Do not replace manifests or publish observation rows.

Do NOT duplicate shared First Rate raw archives, copy Git recovery bundles containing legacy licensed excerpts, include the executed raw-output notebook, .venv/caches or unrelated packaging snapshots. These current audit files can accompany a later authorized PRIVATE transfer but must never be presented as historical run artifacts.

The Drive submission remains unchanged. Review this inventory before authorizing any transfer.

## Complete required dependency index

Full metadata, current and historical SHA-256 values and original absolute paths are in the companion CSV.

| Expected relative path | Category | Requirement | Role |
|---|---|---|---|
| data/analytic/cross_fitted_error_predictions.parquet | prediction | REQUIRED_READ | Original held-out predictions; no refitting |
| data/analytic/primary_bias_hac_inputs.parquet | analytic | REQUIRED_READ | Original HAC daily panel protected by snapshot |
| data/analytic/primary_horse_race_common.parquet | analytic | REQUIRED_READ | Original common sample |
| data/analytic/primary_horse_race_extremes.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/primary_horse_race_reproductions.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/primary_provider_panel.parquet | analytic | REQUIRED_READ | Provider outcomes for primary/robustness replay |
| data/analytic/robustness/coverage.parquet | analytic | REQUIRED_READ | Saved R25/R50 coverage classifications |
| data/analytic/robustness/edge_abs_common_errors.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/extreme_observation_details.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_common_errors.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_common_sample_audit.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_design_outcomes.parquet | analytic | REQUIRED_READ | Original unadjusted outcomes |
| data/analytic/robustness/unadjusted_etfs_AAA.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_AAA.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_FSMD.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_FSMD.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_JSML.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_JSML.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_MCHI.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_MCHI.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_PGJ.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_PGJ.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_PJAN.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_PJAN.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SCHM.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SCHM.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SDCI.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SDCI.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SPBO.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_etfs_SPBO.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_source_boundary_audit.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_AIRG.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_AIRG.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_ANGO.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_ANGO.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_BIDU.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_BIDU.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_CCBG.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_CCBG.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_FCPT.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_FCPT.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_FDS.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_FDS.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_IMDX.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_IMDX.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_SNDL.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_SNDL.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_XPO.json | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/analytic/robustness/unadjusted_stocks_XPO.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/interim/bloomberg/daily_adjusted.parquet | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/interim/bloomberg/daily_unadjusted.parquet | analytic | REQUIRED_READ | Unadjusted source hash prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_daily_adjusted_raw.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_daily_adjusted_raw_values.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_daily_unadjusted_raw.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_daily_unadjusted_raw_values.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_reference_raw.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_reference_raw_values.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/bloomberg_source_log.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/13-10-2026/field_validation_notes.txt | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/bloomberg_pilot_AAPL_SPY_20241104_20241115.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/bloomberg_pilot_AAPL_SPY_20241104_20241115_STATIC.sha256.txt | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/bloomberg_pilot_AAPL_SPY_20241104_20241115_STATIC.xlsx | provider/raw | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| data/raw_bloomberg/sha256_manifest.csv | provider/raw | REQUIRED_READ | Original eleven-file raw verification list |
| docs/project_1.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| docs/project_1_details.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/benchmark_freeze/benchmark_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/benchmark_freeze/run_manifest.json | manifest | REQUIRED_READ | Read by normalized benchmark-interface verification |
| outputs/diagnostics/bloomberg_validation/ocx_reference_comparison.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/bloomberg_validation/run_manifest.json | manifest | REQUIRED_READ | Original manifest read by verification |
| outputs/diagnostics/daily_input_freeze/corporate_action_boundaries.csv | metadata | REQUIRED_READ | Boundary hash prerequisite |
| outputs/diagnostics/daily_input_freeze/daily_input_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/daily_input_freeze/run_manifest.json | manifest | REQUIRED_READ | Original manifest read by verification |
| outputs/diagnostics/design_freeze/class_calendar_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/comparison_sample_policy.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/crypto_primary_calendar.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/design_eligible_asset_days.csv | metadata | REQUIRED_READ | Frozen design keys read by validation |
| outputs/diagnostics/design_freeze/etfs_primary_calendar.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/futures_primary_calendar.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/global_design_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/individual_source_coverage.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/output_validation.json | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/remaining_pre_estimation_decisions.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/run_manifest.json | manifest | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/source_availability_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/source_calendar_date_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/step14_global_design_freeze_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/stocks_primary_calendar.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/design_freeze/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/estimator_daily_alignment_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/estimator_formula_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/estimator_method_review.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/negative_output_policy.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/official_replication_validation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/output_validation.json | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/run_manifest.json | manifest | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/step15_estimator_freeze_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/synthetic_formula_validation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/estimator_freeze/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/crypto_final_analysis_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/crypto_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/ALGO_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/DASH_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/DOGE_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/ICX_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/LINK_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/MKR_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/NEAR_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/NEO_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/historical/ZEC_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/selected_crypto.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/crypto_final/selection_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/futures_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/AD_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/B6_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/E6_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/ES_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/GC_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/HG_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/J1_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/NQ_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/futures_final/historical/ZF_historical_daily_ohlcv.csv | analytic | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/fx_final/fx_final_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/final_universe/selected_stocks_etfs.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/extreme_error_summary.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/hac_reconciliation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/manual_error_reproduction.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/metric_identity_checks.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/output_validation.json | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/run_manifest.json | manifest | REQUIRED_READ | Original manifest read by verification |
| outputs/diagnostics/horse_race/sample_reconciliation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/step18_primary_horse_race_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/step18_primary_horse_race_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/horse_race/validate_outputs.py | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/common_sample_summary.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/definedness_summary.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/design_row_reconciliation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/estimator_value_sanity.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/failure_reason_summary.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/raw_negative_integrity_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/raw_to_final_reproduction.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/run_manifest.json | manifest | REQUIRED_READ | Original manifest read by verification |
| outputs/diagnostics/provider_run/scheduled_adjacency_audit.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/step17_primary_provider_run_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/step17_provider_run_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/provider_run/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/robustness/output_validation.json | metadata | REQUIRED_DYNAMIC_LOCK | File included in dynamic before/after lock |
| outputs/diagnostics/robustness/robustness_reconciliation.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/robustness/run_manifest.json | manifest | REQUIRED_READ | Original manifest read by verification |
| outputs/diagnostics/robustness/step19_robustness_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/robustness/step19_robustness_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/robustness/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/robustness/validate_outputs.py | metadata | REQUIRED_DYNAMIC_LOCK | File included in dynamic before/after lock |
| outputs/diagnostics/robustness/verified_boundary_window_counts.csv | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/hac_inference_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/imdx_identity_review.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/output_validation.json | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/primary_weighting_spec.yaml | config | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/run_manifest.json | manifest | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/step16_final_pre_estimation_freeze.md | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/diagnostics/statistical_freeze/test_results.txt | metadata | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/error_model/cross_fitted_performance.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/cross_fitted_performance_by_class.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/cross_fitted_performance_by_fold.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/cross_fitted_performance_by_tier.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/date_shift_placebo.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/feature_importance_by_fold.csv | result | REQUIRED_READ | Saved fold importance for stability replay |
| outputs/results/error_model/feature_importance_stability.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/feature_rank_correlations.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/error_model/fold_diagnostics.csv | result | REQUIRED_COMPARISON | Original aggregate comparison target |
| outputs/results/primary/asset_level_accuracy.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/descriptive_rankings.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/failure_rates.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/failure_reason_breakdown.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/hypothesis_evidence.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/primary_accuracy_results.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/primary_bias_hac_results.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/primary/raw_negative_rates.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/bloomberg_unadjusted_robustness.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/edge_abs_root_robustness.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/equal_asset_weighting.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/extreme_observation_influence.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/hypothesis_robustness_tracking.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/leave_one_asset_out.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/leave_one_asset_out_summary.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/robustness_conclusion_stability.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/roll_quality_sensitivity.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| outputs/results/robustness/unadjusted_raw_negative_rates.csv | result | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/benchmark.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/benchmark_diagnostics.py | code | REQUIRED_CODE | Runtime source import closure |
| src/bloomberg_io.py | code | REQUIRED_CODE | Runtime source import closure |
| src/cross_fitted_error_model.py | code | REQUIRED_CODE | Runtime source import closure |
| src/daily_aggregation.py | code | REQUIRED_CODE | Runtime source import closure |
| src/daily_input_convention.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/data_io.py | code | REQUIRED_CODE | Runtime source import closure |
| src/eda_diagnostics.py | code | REQUIRED_CODE | Runtime source import closure |
| src/estimator_windows.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/futures_final_universe.py | code | REQUIRED_CODE | Runtime source import closure |
| src/futures_historical_sessions.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/futures_roll.py | code | REQUIRED_CODE | Runtime source import closure |
| src/primary_horse_race.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/primary_robustness.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/provider_run.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/provider_run_io.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/reproduce_final_results.py | code | REQUIRED_CODE | Runtime source import closure |
| src/session_rules.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| src/spread_estimators.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| tests/test_primary_horse_race.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
| tests/test_primary_robustness.py | code | REQUIRED_HASH_GATE | Historical integrity prerequisite |
