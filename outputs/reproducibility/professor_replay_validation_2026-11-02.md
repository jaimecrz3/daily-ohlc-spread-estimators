# Professor saved-derived replay certification - 2026-11-02

**CURRENT VALIDATION ARTIFACT - NOT A HISTORICAL RUN ARTIFACT.**

**PRIVATE_REPRODUCTION_BUNDLE_RESTORED_AND_REPLAYED**

The replay was performed on 2026-11-02 using a temporary replica made solely from the completed PRIVATE Drive package.
No analytic inputs were regenerated, predictions rebuilt, models refitted, raw data modified or First Rate raw archives copied.

## Delivery and copy verification

Private destination: G:\.shortcut-targets-by-id\13PTO0aUPEI1FS54VFNyoccpMW-Usfbxg\MMF2026\student_workspaces\corzo_galdo_jaime\Project_1\Project_1
Required files: 209; newly copied: 170; already present and hash-verified: 39.
Optional provenance/support newly copied: 150; existing verified: 2.
Source/destination mismatches: 0. Drive missing required dependencies: 0. All 11 Bloomberg hashes match.
The JSON companion contains every copied/existing file, exact paths, hashes and actions.

## Independent replay

Replica: C:\Users\Usuario\AppData\Local\Temp\project1_professor_replay_test_j4xpz6ct
Working directory and all project scripts/inputs were in that replica. Only the matching original .venv interpreter was reused.
No .venv was copied. PYTHONPATH/PYTHONHOME/RISKLAB_DATA_ROOT were removed. All project module origins resolve within the replica.
A fresh local Git repository with no remote or commits provided unchanged ignore-policy checks; original Git history was untouched.
Command: "C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1\.venv\Scripts\python.exe" -B src/reproduce_final_results.py
Start UTC: 2026-11-02T15:56:06.237349+00:00; end UTC: 2026-11-02T15:56:21.081535+00:00
Exit code: 0. Tables independently checked: 26 (8 Step18, 10 Step19, 8 Step20).
All comparisons passed the unchanged script policy: rtol=1e-10, atol=1e-10, check_dtype=False, check_exact=False.
Numeric comparison failures: 0. Hash discrepancies: 0. No original replica source/input/result file changed.
New output files exist only under replica data/analytic/reproduction_staging/. Exact output list, stdout/stderr and per-table differences are saved in the JSON.

## Exact current replay environment

Python: 3.12.10 (tags/v3.12.10:0cc8128, Apr  8 2025, 12:21:36) [MSC v.1943 64 bit (AMD64)]
Executable: C:\Users\Usuario\Documents\Toronto\MMF\First Semester\Dynamic Data Science\project_1\.venv\Scripts\python.exe
pandas: 3.0.6 (matches saved evidence)
numpy: 2.5.3 (matches saved evidence)
scipy: 1.18.1 (matches saved evidence)
scikit-learn: 1.9.1 (matches saved evidence)
statsmodels: 0.14.6 (matches saved evidence)
pyarrow: 25.0.1 (matches saved evidence)
joblib: 1.6.0 (matches saved evidence)
PyYAML: 6.0.3 (matches saved evidence)
openpyxl: 3.1.5 (matches saved evidence)
threadpoolctl: 3.7.0 (matches saved evidence)
matplotlib: 3.11.2 (matches saved evidence)
tzdata: 2026.4 (matches saved evidence)
RiskLabAI: 3.1.0 (matches saved evidence)

Evidence scope: Python/numpy/pandas recorded in Step18/20; sklearn in Step20; full dependency list saved in Step21, not proof of every package version at every earlier stage.

## Provenance and limitations

Exact historical run commit: NOT RECORDED. Historical shell invocation: NOT RECORDED.
Matching preserved code snapshot: 56ae95cb30511bae2ed6599bcbfbb8f20ae0cb2f; NOT evidence of the exact run-time commit.
Canonical documented replay: .venv/Scripts/python.exe -B src/reproduce_final_results.py
Canonical documented provider command: .venv/Scripts/python.exe -B src/provider_run.py --run-tests (NOT run).
This certifies saved-derived replay, not full research reconstruction from raw data.
No GitHub modification, push, commit, .gitignore policy change or historical-manifest recreation occurred.
The Drive DELIVERY_MANIFEST retains its original text with a dated restoration addendum.
