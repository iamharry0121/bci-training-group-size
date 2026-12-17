## 2026-12-09

**Goal:** Set up the repo and environment.

**Did:**
- Put my research plan and literature review PDFs in my private GitHub repo.
- Set up `.gitignore` and a virtual environment, and installed the libraries.
- Moved the repo out of OneDrive to `C:\Users\harin\Documents\bci-training-group-size`, so OneDrive won't sync the data or `.venv`.

**Versions:** Python 3.13.13, numpy 2.5.5, scipy 1.18.1, matplotlib 3.11.2, pandas 3.1.2, scikit-learn 1.10.0, mne 1.13.2. No seeds yet.

**Problems:** The repo was inside OneDrive. Moved it before downloading anything.

**Next:** Write `01_download_data.py` and download the data.


## 2026-12-10

**Goal:** Download the dataset (subjects 1–109, runs 3, 4, 7, 8, 11, 12).

**Did:**
- Wrote `01_download_data.py` using `mne.datasets.eegbci.load_data`, with the data going into `data/` in the repo.
- Set `update_path=False` so MNE's global settings stay unchanged and the script doesn't stop to ask a question.
- Downloaded everything in about 10 minutes. It returned 654 file paths (109 × 6), and `data/` has 109 subject folders.

**Problems:** My first versions had `[1,...,109]` instead of a real range, then `range(1,109)`, which would have skipped subject 109. Fixed with `list(range(1,110))`.

**Next:** Verify the files with PhysioNet's checksums.

## 2026-12-11

**Goal:** Start the checksum check (`02_verify_checksums.py`).

**Did:**
- Read PhysioNet's `SHA256SUMS.txt` with pandas and kept only the `.edf` rows for my 6 runs.
- Added `config.py` so the subject list and run list are defined once and shared by both scripts.

**Problems:**
- My first filter looped over the runs but overwrote the table each time, so only the last run was kept.
- Matching `3.edf` also matched run 13 (and `4.edf` matched run 14). Fixed by matching `R03.edf` with zero-padding.

**What I learned:** The checksum file lists all 14 runs per person (1,526 `.edf` files), and I only have 6 of them (654).

**AI use:** Claude pointed out the two filter bugs and explained how to share constants between scripts.

**Next:** Finish the expected-paths check and the hashing.


## 2026-12-16

**Goal:** Finish Task 1: verify that all 654 downloaded files are intact.

**Did:**
- Finished the on-disk check and the hashing loop

**Result:** [N] files checked, [N] mismatches, [N] missing. 

**Next:** `03_check_subjects.py`: load one subject's EDF with MNE, check sampling rate, channels, and T1/T2 trials, then loop over all 109 and make my exclusion list.