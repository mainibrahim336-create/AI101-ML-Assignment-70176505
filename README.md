# AI101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) | Fall 2026  
**Institution:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais  

## Student & Submission Details

| Field | Value |
| :--- | :--- |
| **Student Name** | Muhammad Ibrahim Shahbaz |
| **SAP ID / Roll No** | `70176505` |
| **Section** | `B` |
| **GitHub Username** | `mainibrahim336-create` |
| **Repository URL** | https://github.com/mainibrahim336-create/AI101-ML-Assignment-70176505 |
| **Graded Tasks Attempted** | **A1** (Pool A), **B1** (Pool B), **C2** (Pool C) |
| **Bonus (All 9 Tasks)** | No (3 graded tasks) |
| **Random Seed** | `42` |

---

## Repository Contents & Task Links

| Pool | Task ID & Title | Notebook | Report Source (`.tex`) | Report PDF | Dataset Info |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** (Numerical) | **A1:** Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70176505_A1_Report.tex](A1_Breast_Cancer_Diagnosis/report/source/70176505_A1_Report.tex) | [70176505_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70176505_A1_Report.pdf) | [data/README.md](A1_Breast_Cancer_Diagnosis/data/README.md) |
| **Pool B** (Numerical + Text) | **B1:** Fake Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70176505_B1_Report.tex](B1_Fake_Job_Postings/report/source/70176505_B1_Report.tex) | [70176505_B1_Report.pdf](B1_Fake_Job_Postings/report/70176505_B1_Report.pdf) | [data/README.md](B1_Fake_Job_Postings/data/README.md) |
| **Pool C** (Seq2Seq) | **C2:** BBC News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70176505_C2_Report.tex](C2_News_Summarisation/report/source/70176505_C2_Report.tex) | [70176505_C2_Report.pdf](C2_News_Summarisation/report/70176505_C2_Report.pdf) | [data/README.md](C2_News_Summarisation/data/README.md) |

* **AI Use Disclosure:** [AI_DISCLOSURE.md](AI_DISCLOSURE.md)
* **Dependencies:** [requirements.txt](requirements.txt)

## Summary of Executed Results

| Task | Best Model | Key Held-Out Test Metrics | Hardware |
| :--- | :--- | :--- | :--- |
| **A1** | SVM (RBF, $C=10, \gamma=0.01$) | Acc: `0.9825`, Recall: `0.9524`, F1: `0.9756`, ROC-AUC: `0.9960` | Local CPU |
| **B1** | Linear SVM ($C=1.0$, combined) | PR-AUC: `0.9466`, F1: `0.8724`, ROC-AUC: `0.9912` (LightGBM F1: `0.8780`) | Local CPU |
| **C2** | `t5-small` (3 epochs, beam=4) | ROUGE-1: `28.46`, ROUGE-2: `7.87`, ROUGE-L: `21.89` | Tesla T4 GPU |

---

## How to Run the Project

### 1. Local Environment Setup (Pool A & Pool B)

Requires Python 3.11+ (tested locally with Python 3.12.4):

```bash
# Create and activate virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
# source venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

### 2. Running Task A1 (Breast Cancer Diagnosis)

Task A1 loads the Wisconsin Diagnostic dataset directly from `scikit-learn` (no manual download needed):

```bash
cd A1_Breast_Cancer_Diagnosis
jupyter nbconvert --to notebook --execute --inplace A1_notebook.ipynb
```

All generated figures are saved to `A1_Breast_Cancer_Diagnosis/figures/`.

### 3. Running Task B1 (Fake Job Postings)

1. Download `fake_job_postings.csv` from [Kaggle EMSCAD](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction) (see [B1 data/README.md](B1_Fake_Job_Postings/data/README.md)).
2. Place the file at `B1_Fake_Job_Postings/data/fake_job_postings.csv`.
3. Execute the notebook:

```bash
cd B1_Fake_Job_Postings
jupyter nbconvert --to notebook --execute --inplace B1_notebook.ipynb
```

### 4. Running Task C2 (BBC News Summarisation — Recommended on Google Colab GPU)

1. Open [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Run **Runtime → Run all** (missing packages such as `evaluate` and `rouge-score` install automatically in the setup cell).
4. Download the executed notebook (`File → Download → Download .ipynb`) and generated `figures/` back into `C2_News_Summarisation/`.

### 5. Compiling Reports to PDF (Overleaf)

Upload the `.tex` file from each `report/source/` folder together with the PNGs from `figures/` to [Overleaf](https://www.overleaf.com/), compile with **pdfLaTeX**, verify the main content fits within **2 pages** (only *AI Use Disclosure* and *References* may spill onto page 3), and save the PDF as `report/<RollNo>_<TaskID>_Report.pdf`.
