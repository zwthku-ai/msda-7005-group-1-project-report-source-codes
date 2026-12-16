# MSDA7005 Group Project: Chicago Crime Analysis

This repository contains the source code and execution guide for our MSDA7005 group project analyzing Chicago crime data.

---

## 1. Repository Contents
- `7005 final code for rq1 v2.ipynb`: Data merging, preprocessing, and analysis for Research Question 1 (2015–2026).
- `7005 final code for rq2.ipynb`: Data aggregation, statistical modeling, and visualization for Research Question 2 (2001–Present).
- `README.md`: Setup, dataset download, and execution instructions.

---

## 2. Dataset Setup (Required Before Running)
Due to GitHub's file size limitations, the datasets are hosted on Google Drive:
- **Download Link:** [[Google Drive - MSDA7005 Dataset](https://drive.google.com/drive/folders/15XuHZrzc5G4GlDxS2bzhbAIQUEO54GgR?usp=drive_link)]

### Setup Instructions:
1. Download both archives from the Google Drive folder above:
   - `7005 group rq1 chicago dataset 2015-2026.7z` (88.1 MB)
   - `Crimes_-_2001_to_Present.zip` (509.4 MB)
2. Extract **all `.csv` files** directly into the **root directory** of this repository (the exact same folder as the `.ipynb` files, **not** inside a subfolder):
   - For **RQ1**: Place `Crimes_-_2015.csv` through `Crimes_-_2026.csv` in the root folder.
   - For **RQ2**: Place `Crimes_-_2001_to_Present.csv` in the root folder.

---

## 3. Environment & Installation
This project requires **Python 3.8+** and **Jupyter Notebook / JupyterLab**. 

Install the required Python libraries by running the following command in your terminal:
```bash
pip install pandas numpy matplotlib seaborn
```
*(Note: If `RQ1_analysis.ipynb` uses additional packages such as `scikit-learn` or `statsmodels`, install them via `pip install scikit-learn statsmodels`.)*

---

## 4. How to Run
1. Clone this repository or click **Code -> Download ZIP** and extract it locally.
2. Complete **Step 2 (Dataset Setup)** so all `.csv` files sit alongside the `.ipynb` files.
3. Launch Jupyter Notebook / JupyterLab in the root directory.
4. Open `RQ1_analysis.ipynb` and `RQ2_analysis.ipynb` respectively, and click **Run -> Run All Cells** to reproduce all analysis results and figures (e.g., `fig1_regression.png`, `fig2_trends.png`, `fig3_bar_comparison.png`).`: Data aggregation, statistical modeling, and visualization for Research Question 2 (2001–Present).
- `README.md`: Setup, dataset download, and execution instructions.
 
