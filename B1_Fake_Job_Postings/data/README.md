# Task B1 Dataset — Real or Fake Job Posting Prediction (EMSCAD)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Shape:** 17,880 postings × 18 columns (17 inputs + `fraudulent` target; 866 fraudulent ≈ 4.84%)
- **Licence:** CC0: Public Domain

## How to Download

1. **Option A — Browser Download:**
   - Visit https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction and click **Download**.
   - Extract `fake_job_postings.csv` and place it at:
     `B1_Fake_Job_Postings/data/fake_job_postings.csv`
2. **Option B — Kaggle CLI:**
   - Ensure your Kaggle API token is placed at `~/.kaggle/kaggle.json` (`%USERPROFILE%\.kaggle\kaggle.json` on Windows).
   - Run:
     ```bash
     kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p B1_Fake_Job_Postings/data/
     ```

*(Raw CSV files are excluded by `.gitignore` and must not be committed to GitHub.)*
