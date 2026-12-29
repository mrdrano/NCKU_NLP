# NCKU Natural Language Processing（成大自然語言處理）

本專案整合了國立成功大學（NCKU）**自然語言處理（NLP）** 相關的兩個實作專案，針對社群推文（Tweet）資料進行文字前處理、特徵萃取與分類建模，皆使用 Python 與 Jupyter Notebook 開發。

---

## 專案總覽

| 資料夾 | 主題說明 | 主要程式檔案 |
| :--- | :--- | :--- |
| [Hate-Speech-Detection](./Hate-Speech-Detection) | 推文仇恨言論三元分類（`0: Hateful`、`1: Offensive`、`2: Clean`），使用 NLTK 與 NLP 技術進行前處理與模型訓練，評估指標為 `0.6 × HateF + 0.4 × AllF` | `hate speech 1.ipynb`、`hate speech 2.ipynb`、`test.ipynb` |
| [Disaster-Prediction-NLP](./Disaster-Prediction-NLP) | Kaggle 災難推文預測專案，透過文字處理與機器學習模型判斷推文是否與真實災難事件相關 | `NLP_main.ipynb` |

---

## 各專案細節

### 1. Hate-Speech-Detection（推文仇恨言論偵測）
- **資料集**：`train.csv`（約 16,000 筆訓練推文）、`test.csv`、`sample_upload.csv`
- **類別定義**：`0` = Hateful（仇恨言論）、`1` = Offensive（冒犯性言論）、`2` = Clean（一般言論）
- **評估方式**：加權 F1 Score，公式為 `Final = 0.6 * HateF + 0.4 * AllF`

### 2. Disaster-Prediction-NLP（災難推文分類）
- **資料集**：`train.csv`、`test.csv`、`sample_submission.csv`
- **任務目標**：預測每則推文是否描述真實發生的災難事件，並產出 Kaggle 格式的提交檔

---

## 使用方式

### 1. 下載專案
```bash
git clone https://github.com/mrdrano/NCKU_NLP.git
cd NCKU_NLP
```

### 2. 安裝相依套件
```bash
pip install jupyter numpy pandas matplotlib scikit-learn nltk
```
*(若 Notebook 內有使用其他深層學習或特定 NLP 套件，如 `torch`、`transformers`、`xgboost` 等，依對應 cell 提示安裝即可。)*

### 3. 開啟與執行 Notebook
```bash
jupyter notebook
```
或使用 **VS Code**（安裝 Jupyter 擴充套件）開啟各子資料夾中的 `.ipynb` 檔案即可檢視與執行。
