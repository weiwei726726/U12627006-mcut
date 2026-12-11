# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627006]
* **姓名**：[石浚維]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[請填寫您安裝的狀態：Windows CUDA 12.6 / Mac Default / Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。
- [x] 三個斷言 (1-A、1-B、1-C) 都顯示[Success]
- [x] Notebook 已存檔，保留輸出結果
- [x] metrics.json 在專案根目錄
- [x] AI_USAGE.md 的 Week 04/08 段落已填寫
- [x] README.md 已勾選 Week 4/8 任務清單
- [x] requirements.txt 已新增 docling 與 matplotlib
- [x] GitHub 上沒有 PDF 與大量 JSON / MD 檔案
- [x] 在 GitHub 網頁上打開 notebook，看得到儀表 
### week 11：從計數到向量

- [x] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [x] 反思 3 題已作答
- [x] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳

### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 |  |  |
  | B 固定長度+重疊 |  |  |
  | C 依條文(無標題) |  |  |
  | D 依條文+標題 |  |  |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [x] (選做) 改一個設定再比較一次
- [x] 所有 `✅` 檢查都通過，notebook **保留輸出**並存檔
- [x] 反思 3 題已作答
- [x] `week12_retrieval_eval.json` 已產生
- [x] `src/rechunk_v2.py` 在專案裡
- [x] `.gitignore` 已更新（第 0 節自動完成；`git status` 中**不應該**出現 `data/processed_v2/`）
- [x] `README.md` 已新增 **Week 12** 任務清單與 hit@k 表格
- [x] `AI_USAGE.md` 已新增 **Week 12** 段落
- [x] commit & push，並**打開 GitHub 網頁確認**

## Week 13: API key 設定與檢查
- [x] 所有 ✅ 都出現，notebook **保留輸出**並存檔
- [x] 反思已作答
- [x] `AI_USAGE.md` 新增 **Week 13** 段落
- [x] `git status`：**不應該出現 `.env`**
- [x] commit & push，並打開 GitHub 網頁確認

### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 __ / 8，校規沒有時說找不到 __ / 3
- [x] **自己出 3 題並親自查證**
- [ ] （自學，12/27 前）Streamlit 網頁介面 app/app.py