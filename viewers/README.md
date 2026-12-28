# 互動式視覺化檢視器（Viewers）

> [!WARNING]
> **免責聲明（非法律專業）**：本資料夾內之視覺化儀表板均為個人非法律專業之大型語言模型（LLM）實驗展示，**不構成任何法律意見或專業法學評析**。部分欄位與指標（例如 `01_原告主張法理薄弱度儀表板_4798案.html` 中的 1–5 分「瞎度」分數與毒舌點評）**未經法學操作型定義、無 Few-shot 範例、亦未經法律專業人士審核**，純粹依賴模型零樣本（Zero-shot）輸出，僅供探索性觀察參考。

本資料夾內 **5 份 HTML 檢視器皆已封裝為獨立單檔（資料直接內嵌）並部署於 GitHub Pages**，直接點擊下方連結即可線上互動瀏覽（亦可下載至本機以瀏覽器離線雙擊開啟），**無須手動選檔，亦不依賴外部原始判決大檔**。

> 註：其中 `01`、`02`、`03`、`05` 皆為 **100% 零外部 CDN 依賴**，完全離線或於編輯器預覽皆可正常顯示排版。

| 檢視器（點擊直接開啟線上版） | 大小 | 開啟方式 | 吃的資料來源（已內嵌） |
| :--- | ---: | :--- | :--- |
| [🌐 01_原告主張法理薄弱度儀表板_4798案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/01_原告主張法理薄弱度儀表板_4798案.html) | 11.12 MB | 100% 零 CDN 單檔，點擊即看 | 吃本庫 [`10_原告主張法理薄弱度_闖紅燈_4798案.jsonl`](../experiments/02_Gemma31B_Gemini3.8與d3nano_系列/10_原告主張法理薄弱度_闖紅燈/10_原告主張法理薄弱度_闖紅燈_4798案.jsonl)（4,798 案，`models/gemma-4-31b-it`；⚠️ 瞎度分數無定義／無 Few-shot） |
| [🌐 02_交通判決類案與證據同構檢視器_157案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/02_交通判決類案與證據同構檢視器_157案.html) | 3.57 MB | 100% 零 CDN 單檔，點擊即看 | 吃 157 案評測集：`case_similarity_gemini38flash_results.jsonl`（類案相似度）＋ `mega_prompt_gemini38flash_three_tracks_macro4_full.jsonl`（`gemini-3.8-flash-high` 9 大任務抽取）＋ `交通裁決判決_三軌分類結構化資料庫202511_202606.json` 原告段落（屬百筆測試／原檔，未單獨收於 `experiments/`，已直接內嵌） |
| [🌐 03_d3nano主張分類診斷檢視器_157案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/03_d3nano主張分類診斷檢視器_157案.html) | 0.33 MB | 100% 零 CDN 單檔，點擊即看 | 吃 157 案評測集：`d3nano_classification_eval_200cases.jsonl`（`vllm-sr/d3-nano` 分類評測結果；屬百筆測試未單獨收於 `experiments/`，已直接內嵌） |
| [🌐 04_攻防配對分析儀表板_v14與驗證集.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/04_攻防配對分析儀表板_v14與驗證集.html) | 11.55 MB | 點擊即看（免手動載入，右上角一鍵切換資料集） | 吃本庫兩份檔案：1) [`03_攻防配對_闖紅燈_v14_3161案.jsonl`](../experiments/02_Gemma31B_Gemini3.8與d3nano_系列/03_攻防配對_闖紅燈_主資料集_v13_v14/03_攻防配對_闖紅燈_v14_3161案.jsonl)（3,161 案主資料集）<br>2) [`04_攻防配對_闖紅燈_驗證集_2025_2026_243案.jsonl`](../experiments/02_Gemma31B_Gemini3.8與d3nano_系列/04_攻防配對_闖紅燈_驗證集_2025_2026/04_攻防配對_闖紅燈_驗證集_2025_2026_243案.jsonl)（243 案時間外驗證集）；亦保留手動載入按鈕可另開 `v13` |
| [🌐 05_超速與逃逸_關鍵字誤抓交叉檢視系統_9376案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/05_超速與逃逸_關鍵字誤抓交叉檢視系統_9376案.html) | 10.98 MB | 100% 零 CDN 單檔，點擊即看 | 吃本庫 [`01_多任務抽取_肇事逃逸_4869案.jsonl.gz`](../experiments/02_Gemma31B_Gemini3.8與d3nano_系列/01_多任務抽取_肇事逃逸與超速/01_多任務抽取_肇事逃逸_4869案.jsonl.gz) ＋ [`01_多任務抽取_超速行駛_4507案.jsonl.gz`](../experiments/02_Gemma31B_Gemini3.8與d3nano_系列/01_多任務抽取_肇事逃逸與超速/01_多任務抽取_超速行駛_4507案.jsonl.gz)（合計 9,376 案）與 `TRAFFIC_RULES_V3` 關鍵字頻率交叉比對結果（不含 189 MB 原始判決全文分片） |
