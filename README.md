# 臺灣交通裁決判決書 AI 分析 Prompt、結果與互動檢視器歸檔庫

> [!WARNING]
> **免責聲明與研究限制（非法律專業）**
> 1. **無法律／法學專業背景**：作者並非法律專業人士，本儲存庫僅為個人資訊工程／資料科學與大型語言模型（LLM）Prompt 實驗之整理存檔，**絕不構成任何法律意見、訴訟建議或專業法學評析**。
> 2. **部分指標無嚴謹定義、純依賴 LLM 零樣本輸出**：本庫中部分實驗欄位與標籤**並未建立嚴格的法學操作型定義、未提供 Few-shot 示範範例、亦未經過法律專業人士人工雙盲驗證**——例如 [01_原告主張法理薄弱度儀表板_4798案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/01_原告主張法理薄弱度儀表板_4798案.html)（對應 `10_原告主張法理薄弱度_闖紅燈`）中的「法理薄弱程度／瞎度評分（1–5 分）」與 AI 點評，完全由大語言模型依零樣本提示詞自行評斷，僅供探索性觀察與 Prompt 工程測試參考，不代表對實際訴訟當事人或法院裁判之任何專業評價。
> 3. **資料查核提醒**：如需引用實際裁判內容或法條依據，請務必自行核對司法院裁判書系統原文與現行臺灣法規。


本儲存庫整理臺灣行政訴訟交通裁決判決書研究之 **AI 批次生成結果**、對應之 **`prompt.md`**（從 Jupyter Notebook 抽出的乾淨模板）、**`metadata.json`**，以及 **5 份免手動載入之獨立互動 HTML 檢視器**（`viewers/`）。

- **總歸檔容量**：約 **216.2 MB**（`experiments/` 約 178.6 MB ＋ `viewers/` 約 37.6 MB；全庫單檔均小於 30 MB，符合 GitHub 規範）
- **目錄結構拆分為兩大研究世代**：
  1. `experiments/01_Gemini_2.5與3_系列/`：第一代 **Gemini 2.5 Flash／Gemini 2.5 Pro／Gemini 3** 系列（4 組實驗）
  2. `experiments/02_Gemma31B_Gemini3.8與d3nano_系列/`：第二代 **Gemma-4 31B／Gemini 3.8 Flash／d3-nano** 系列（10 組實驗）
  3. `viewers/`：5 份獨立 HTML 互動檢視器（資料皆已內嵌，下載後直接以瀏覽器雙擊開啟即可）

---

## 一、互動式檢視器（`viewers/`，皆免手動載入・點擊即線上開啟）

> 註：以下 5 份互動檢視器皆已部署於 **GitHub Pages**，**直接點擊下方連結即可在瀏覽器開啟互動頁面**（亦可下載至本機離線雙擊瀏覽；其中 `01`、`02`、`03`、`05` 為 100% 零外部 CDN 依賴）。

| 檢視器（點擊直接開啟線上版） | 大小 | 開啟方式 | 吃的資料來源（已內嵌） |
| :--- | ---: | :--- | :--- |
| [🌐 01_原告主張法理薄弱度儀表板_4798案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/01_原告主張法理薄弱度儀表板_4798案.html)（[原始檔](viewers/01_原告主張法理薄弱度儀表板_4798案.html)） | 11.12 MB | 100% 零 CDN 單檔，點擊即看 | 吃本庫 `10_原告主張法理薄弱度_闖紅燈_4798案.jsonl`（G2-10，4,798 案，`models/gemma-4-31b-it`；⚠️ 瞎度分數無定義／無 Few-shot） |
| [🌐 02_交通判決類案與證據同構檢視器_157案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/02_交通判決類案與證據同構檢視器_157案.html)（[原始檔](viewers/02_交通判決類案與證據同構檢視器_157案.html)） | 3.57 MB | 100% 零 CDN 單檔，點擊即看 | 吃 157 案評測集：`case_similarity_gemini38flash_results.jsonl` ＋ `mega_prompt_gemini38flash_three_tracks_macro4_full.jsonl`（`gemini-3.8-flash-high`）＋ `202511_202606` 原告段落（已直接內嵌） |
| [🌐 03_d3nano主張分類診斷檢視器_157案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/03_d3nano主張分類診斷檢視器_157案.html)（[原始檔](viewers/03_d3nano主張分類診斷檢視器_157案.html)） | 0.33 MB | 100% 零 CDN 單檔，點擊即看 | 吃 157 案評測集：`d3nano_classification_eval_200cases.jsonl`（`vllm-sr/d3-nano` 分類評測，已直接內嵌） |
| [🌐 04_攻防配對分析儀表板_v14與驗證集.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/04_攻防配對分析儀表板_v14與驗證集.html)（[原始檔](viewers/04_攻防配對分析儀表板_v14與驗證集.html)） | 11.55 MB | 點擊即看（免手動載入，右上角一鍵切換） | 吃本庫 `03_攻防配對_闖紅燈_v14_3161案.jsonl`（G2-03，3,161 案）＋ `04_攻防配對_闖紅燈_驗證集_2025_2026_243案.jsonl`（G2-04，243 案）；另可手動載入 `v13` |
| [🌐 05_超速與逃逸_關鍵字誤抓交叉檢視系統_9376案.html](https://nccuwuduck.github.io/Taiwan-traffic-judgment-ai-archive/viewers/05_超速與逃逸_關鍵字誤抓交叉檢視系統_9376案.html)（[原始檔](viewers/05_超速與逃逸_關鍵字誤抓交叉檢視系統_9376案.html)） | 10.98 MB | 100% 零 CDN 單檔，點擊即看 | 吃本庫 G2-01 `01_多任務抽取_肇事逃逸_4869案.jsonl.gz` ＋ `01_多任務抽取_超速行駛_4507案.jsonl.gz`（合計 9,376 案）與 `TRAFFIC_RULES_V3` 關鍵字頻率交叉比對結果 |

---

## 二、原始司法院開放資料篩選漏斗與關鍵字筆數來源（原檔不上傳）

- **官方資料來源**：[司法院資料開放平臺（裁判書資料集）](https://opendata.judicial.gov.tw/dataset?categoryTheme4Sys%5B0%5D=051&sort.publishedDate.order=desc&page=1#)
- **下載與前處理方式**：於平臺篩選條件選擇「**裁判書**」，登入後下載取得之原始檔案為 **`.rar`** 壓縮檔；因本專案以 Python 開發與批次解壓處理，故事先將 `.rar` 統一轉檔為 **`.zip`** 後再進行以下逐層篩選。

本庫所有 AI 生成結果源自兩批**時間完全不重疊**的司法院裁判書開放資料（已驗證主資料集與驗證集 JID 重疊數為 **`0` 案**）。

### 1. 主資料集：`201505--(20251015Update).zip` ～ `202507--(20250916Update).zip`（123 個 ZIP）

依據 `重新找案件.ipynb`（Cell 0、Cell 4、Cell 18）之五道篩選漏斗與三軌正則切分結果：

| 篩選階段 | 條件說明 | 留存筆數 | 佔母體比例 | 對應中繼檔名（不上傳） |
| :--- | :--- | ---: | ---: | :--- |
| 起點 | 123 個 ZIP 全部掃描裁判書 | **10,937,787 筆** | 100.00% | 原始司法院 ZIP |
| 第 1 層 | 案由（`JTITLE`）包含「交通」 | **160,110 筆** | 1.46% | — |
| 第 2 層 | 案由（`JTITLE`）等於「交通裁決」 | **61,774 筆** | 0.56% | — |
| 第 3 層 | 裁判標題包含「行政」 | **61,759 筆** | 0.56% | — |
| 第 4 層 | 裁判標題排除「簡易」 | **61,707 筆** | 0.56% | — |
| 第 5 層 | 裁判標題為「判決」且徹底排除「裁定」 | **39,154 筆** | 0.36% | `交通裁決判決_201505_202507.json` |
| 三軌切割 | **軌道一：常規一審實體對抗（4/4 完整切分）** | **34,330 筆** | — | `交通裁決判決_三軌分類結構化資料庫.json` |
| 三軌切割 | 軌道一：地院交再實體審理／待檢視長尾 | 39 筆／1,738 筆 | — | 同上 |
| 三軌切割 | 軌道二：二審／高行法律審（案號含「上」） | 2,548 筆 | — | 同上 |
| 三軌切割 | 軌道三：法定程序逕行駁回（≤3 標題無答辯） | 499 筆 | — | 同上 |

#### 關鍵字篩選筆數對照（從 34,330 筆常規一審以 `TRAFFIC_RULES_V3` 掃描）

| 違規類別 | 命中 ≥ 1 次 | 命中 ≥ 2 次 | 命中 ≥ 3 次 | 實際進入本庫 AI 抽取之案數與來源檔 |
| :--- | ---: | ---: | ---: | :--- |
| **闖紅燈** | 5,186 筆 | 5,101 筆 | 4,875 筆 | `df_闖紅燈_data_final_analysis.pkl`（**4,758 筆**，最早批跑 4,818 筆；篩未上訴後 3,221 筆 → 攻防配對純化 `v13`/`v14` **3,161 筆**） |
| **超速行駛** | 3,364 筆 | 2,607 筆 | 1,862 筆 | 自 `交通裁決判決_三軌分類結構化資料庫.json` 聯集篩入多任務抽取共 **4,507 筆**（G2-01） |
| **逃逸違規（肇逃＋拒檢）** | 3,071 筆 | 2,008 筆 | 1,655 筆 | 自 `交通裁決判決_三軌分類結構化資料庫.json` 聯集篩入多任務抽取共 **4,869 筆**（G2-01） |
| 違規停車／方向燈／拒測／酒駕等其餘 23 類 | — | — | — | 詳見 `重新找案件.ipynb` Cell 18 與 21 |

<details>
<summary>📌 展開查看三大核心違規之關鍵字正則規則（<code>TRAFFIC_RULES_V3</code>）</summary>

```python
import re

# 1. 闖紅燈
RE_RED_LIGHT = re.compile(
    r"闖紅燈|紅燈右轉|面對圓形紅燈|面對紅燈|有燈光號誌管制之交岔路口闖紅燈"
)

# 2. 超速行駛
RE_SPEEDING = re.compile(
    r"行車速度.*?超過.*?最高(?:時速|速限)|最高時速.*?超速|超過規定之最高時速|超速行駛|嚴重超速|行車速度超過規定"
)

# 3. 逃逸違規（雙逃逸整併：道交條例第 62 條車禍肇逃 + 第 60 條不服稽查逃逸）
RE_HIT_AND_RUN_62 = re.compile(
    r"第62條|第六十二條|肇事致人.*?逃逸|肇事逃逸|肇事.*?未依規定處置.*?逃逸|致人受傷而逃逸|駕駛汽車肇事.*?逃逸"
)
RE_FLEE_INSPECTION_60 = re.compile(
    r"不服從交通勤務警察|不聽制止而逃逸|不聽勤務警察制止|不服指揮稽查|加速逃逸"
)
```

</details>

### 2. 時間外驗證集：`202509--(20260816Update).zip` ～ `202606--(20260916Update).zip`（10 個 ZIP）

依據 `用2025_09闖紅燈驗證_本地向量化.ipynb`（Cell 5、Cell 8、Cell 11）之關鍵字篩選漏斗：

| 篩選階段 | 條件說明 | 留存筆數 | 對應中繼檔名（不上傳） |
| :--- | :--- | ---: | :--- |
| 1. 讀取總文件數 | 2025/09–2026/06 共 10 個司法院 ZIP 全量掃描 | **937,890 筆** | 原始司法院 ZIP |
| 2. 案由篩選 | `JTITLE` 包含「交通」 | **31,948 筆** | — |
| 3. 關鍵字篩選 | 判決內文包含「闖紅燈」 | **783 筆** | — |
| 4. 裁判類型篩選 | 標題屬「判決」且排除「簡易」、「裁定」 | **457 筆** | `2025_2026闖紅燈_合併結果.pkl` |
| 5. 歷審補爬與清洗 | 補抓歷審紀錄並清洗去重 | **419 筆** | `2025_2026闖紅燈_合併結果_含歷審.pkl` |
| 6. 驗證集最終純化 | 篩選未上訴、正則切割與長度過濾、排除 17 筆測試 JID | **243 筆** | 本庫 G2-04（日期 `20250901`–`20260630`，與主資料集重疊 `0` 案） |

> 註：另以 `重新找案件.ipynb`（Cell 13）針對 `202511`～`202606`（8 個 ZIP，共 833,064 筆）建置 `交通裁決判決_三軌分類結構化資料庫202511_202606.json`，計得純交通裁決判決 **3,320 筆**（軌道一常規一審 2,648 筆、一審待檢視 383 筆、軌道二二審 280 筆、軌道三程序逕駁 9 筆）。

---

## 三、實驗總覽（依模型世代拆為兩大系列）

### 系列一：`experiments/01_Gemini_2.5與3_系列/`（第一代 Gemini 2.5 Flash／Pro／3 系列，共 4 組）

| 目錄 | 資料集切分 | 使用模型 | 輸入資料檔名（來源） | 歸檔結果與規模 |
| :--- | :--- | :--- | :--- | :--- |
| [01_法院論證手法_闖紅燈_v2_開放標籤](experiments/01_Gemini_2.5與3_系列/01_法院論證手法_闖紅燈_v2_開放標籤/) | 主資料集（2015/05–2025/07） | `gemini-2.5-flash` / `Gemini Enterprise (Gemini 2.5 Pro)（前 919 筆基底）` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆；早期全量批跑 4,818 筆）`<br>`法院論證手法_enterprise_闖紅燈_第二版.csv（前 919 筆續跑基底）` | `01_法院論證手法_闖紅燈_v2_開放標籤_4818案.csv` (17.43 MB) — 4,818 案（逐案單一 JID，6 筆 error） |
| [02_分類體系_黃金標籤標準](experiments/01_Gemini_2.5與3_系列/02_分類體系_黃金標籤標準/) | 主資料集衍生（2015/05–2025/07） | `gemini-3-pro-preview` | `法院論證手法_enterprise_闖紅燈_第二版_flash.csv（階段一輸入，見 G1-01）`<br>`taxonomy_rules.json（階段二輸入，本實驗階段一產出）` | `02_分類體系_初版規則.json` (0.05 MB) — 階段一初版分類規則 JSON<br>`02_分類體系_黃金標籤標準.json` (0.06 MB) — 階段二精煉後之黃金分類標準 JSON |
| [03_法院論證手法_闖紅燈_v3_黃金標籤](experiments/01_Gemini_2.5與3_系列/03_法院論證手法_闖紅燈_v3_黃金標籤/) | 主資料集（2015/05–2025/07） | `gemini-2.5-flash` / `gemini-3-flash-preview（少數指定案件修補）` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆；批跑 4,818 筆）`<br>`golden_taxonomy.json（見 G1-02）` | `03_法院論證手法_闖紅燈_v3_黃金標籤_4818案.csv` (29.18 MB) — 4,818 案（逐案單一 JID，0 error） |
| [04_法院論證手法_闖紅燈_v3_被告與證據](experiments/01_Gemini_2.5與3_系列/04_法院論證手法_闖紅燈_v3_被告與證據/) | 主資料集（2015/05–2025/07） | `gemini-2.5-flash` | `df_闖紅燈_data_final_analysis.pkl`<br>`golden_taxonomy.json（見 G1-02）` | `04_法院論證手法_闖紅燈_v3_被告與證據_4818案.csv` (21.68 MB) — 4,818 案（逐案單一 JID，14 欄位，0 error） |

### 系列二：`experiments/02_Gemma31B_Gemini3.8與d3nano_系列/`（第二代 Gemma-4 31B／Gemini 3.8 Flash／d3-nano 系列，共 10 組）

| 目錄 | 資料集切分 | 使用模型 | 輸入資料檔名（來源） | 歸檔結果與規模 |
| :--- | :--- | :--- | :--- | :--- |
| [01_多任務抽取_肇事逃逸與超速](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/01_多任務抽取_肇事逃逸與超速/) | 主資料集（2015/05–2025/07） | `models/gemma-4-31b-it` / `gemini-3.8-flash-high` | `交通裁決判決_三軌分類結構化資料庫.json（39,154 筆中取軌道一常規一審 34,330 筆再以關鍵字篩選）` | `01_多任務抽取_肇事逃逸_4869案.jsonl.gz` (14.92 MB, 原 91.89 MB) — 4,869 案（逐案單一 JID）<br>`01_多任務抽取_超速行駛_4507案.jsonl.gz` (14.82 MB, 原 97.63 MB) — 4,507 案（逐案單一 JID） |
| [02_違規分類_d3nano_肇事逃逸與超速](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/02_違規分類_d3nano_肇事逃逸與超速/) | 主資料集（2015/05–2025/07） | `vllm-sr/d3-nano` | `交通裁決判決_三軌分類結構化資料庫.json`<br>`mega_prompt_gemma31b_speeding_full.jsonl（見 G2-01）`<br>`mega_prompt_gemma31b_hit_and_run_full.jsonl（見 G2-01）` | `02_違規分類_d3nano_肇事逃逸與超速_9047案.jsonl` (9.86 MB) — 9,047 案（逐案單一 JID） |
| [03_攻防配對_闖紅燈_主資料集_v13_v14](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/03_攻防配對_闖紅燈_主資料集_v13_v14/) | 主資料集（2015/05–2025/07） | `models/gemma-4-31b-it` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆中篩選未上訴並經正則切分與純化得 3,161 案）` | `03_攻防配對_闖紅燈_v13_3161案.jsonl` (10.95 MB) — 3,161 案（逐案單一 JID，v13 高保真純化版）<br>`03_攻防配對_闖紅燈_v14_3161案.jsonl` (10.98 MB) — 3,161 案（逐案單一 JID，v14 次分類標準化版） |
| [04_攻防配對_闖紅燈_驗證集_2025_2026](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/04_攻防配對_闖紅燈_驗證集_2025_2026/) | 時間外驗證集（2025/09–2026/06） | `models/gemma-4-31b-it` | `2025_2026闖紅燈_合併結果_含歷審.pkl（419 筆；源自 2025_2026闖紅燈_合併結果.pkl 457 筆補爬歷審與清洗）` | `04_攻防配對_闖紅燈_驗證集_2025_2026_243案.jsonl` (0.75 MB) — 243 案（逐案單一 JID，時間外驗證集） |
| [05_分類體系_原告次分類對照](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/05_分類體系_原告次分類對照/) | 主資料集衍生（2015/05–2025/07） | `models/gemma-4-31b-it` | `argument_pairs_v13_purified.jsonl（見 G2-03）` | `05_分類體系_原告次分類對照.json` (0.21 MB) — 原始次分類 → 標準次分類對照字典 |
| [06_多標籤爭點分類_d3nano_闖紅燈](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/06_多標籤爭點分類_d3nano_闖紅燈/) | 主資料集（2015/05–2025/07） | `vllm-sr/d3-nano` | `argument_pairs_v14_purified.jsonl（見 G2-03）` | `06_多標籤爭點分類_d3nano_闖紅燈_3144案.jsonl` (0.67 MB) — 3,144 案（逐案單一 JID）<br>`06_多標籤爭點分類_d3nano_闖紅燈_含信心度_1797案.jsonl` (1.02 MB) — 1,797 案（逐案單一 JID，含信心度）<br>`06_多標籤爭點分類_d3nano_評估指標.csv` (0.0 MB) — 各爭點類別 Precision／Recall 評估指標表 |
| [07_證據抽取與原告知情_闖紅燈](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/07_證據抽取與原告知情_闖紅燈/) | 主資料集（2015/05–2025/07） | `models/gemma-4-31b-it` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆）` | `07_證據與原告知情_闖紅燈_4758案.jsonl` (20.82 MB) — 4,758 案（逐案單一 JID） |
| [08_法院新揭露資訊落差_闖紅燈](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/08_法院新揭露資訊落差_闖紅燈/) | 主資料集（2015/05–2025/07） | `models/gemma-4-31b-it` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆中篩選未上訴案件得 3,221 案）` | `08_法院新揭露資訊落差_闖紅燈_3221案.jsonl` (12.9 MB) — 3,221 案（逐案單一 JID） |
| [09_分類體系_法官法理次分類](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/09_分類體系_法官法理次分類/) | 主資料集衍生（2015/05–2025/07） | `models/gemma-4-31b-it` | `new_info_from_court.jsonl（見 G2-08）` | `09_分類體系_法官法理次分類.json` (0.33 MB) — 各法理名詞之次分類聚類結果 JSON<br>`09_分類體系_法官法理次分類總表.csv` (0.32 MB) — 對應上述結果之扁平化 CSV 總表 |
| [10_原告主張法理薄弱度_闖紅燈](experiments/02_Gemma31B_Gemini3.8與d3nano_系列/10_原告主張法理薄弱度_闖紅燈/) | 主資料集（2015/05–2025/07） | `models/gemma-4-31b-it` | `df_闖紅燈_data_final_analysis.pkl（4,758 筆；批跑期間涵蓋 4,798 筆）` | `10_原告主張法理薄弱度_闖紅燈_4798案.jsonl` (11.58 MB) — 4,798 案（逐案單一 JID，保留 original_plaintiff_text） |

---

## 四、資料上下游依賴關係圖

```mermaid
flowchart LR
    Z1["司法院開放資料 2015/05-2025/07 (123 ZIP / 10,937,787筆)"] --> PKL1["df_闖紅燈_data_final_analysis.pkl (4,758筆)"]
    Z1 --> DB1["交通裁決判決_三軌分類結構化資料庫.json (39,154筆 / 一審34,330筆)"]
    Z2["司法院開放資料 2025/09-2026/06 (10 ZIP / 937,890筆)"] --> PKL2["2025_2026闖紅燈_合併結果_含歷審.pkl (419筆)"]

    subgraph G1["系列一：Gemini 2.5 與 3 系列"]
        E11["G1-01 法院論證手法 v2 開放標籤"] --> E12["G1-02 黃金標籤標準"]
        E12 --> E13["G1-03 法院論證手法 v3 黃金標籤"]
        E12 --> E14["G1-04 法院論證手法 v3 被告與證據"]
    end

    PKL1 --> E11
    PKL1 --> E13
    PKL1 --> E14

    subgraph G2["系列二：Gemma-4 31B / Gemini 3.8 / d3-nano 系列"]
        E21["G2-01 多任務抽取 (肇逃/超速)"] --> E22["G2-02 d3-nano 違規分類"]
        E23["G2-03 攻防配對 主資料集 v13/v14"] --> E25["G2-05 原告次分類對照"]
        E23 --> E26["G2-06 d3-nano 多標籤爭點分類"]
        E24["G2-04 攻防配對 驗證集 2025-2026"]
        E27["G2-07 證據抽取與原告知情"]
        E28["G2-08 法院新揭露資訊落差"] --> E29["G2-09 法官法理次分類"]
        E210["G2-10 原告主張法理薄弱度"]
    end

    DB1 --> E21
    DB1 --> E22
    PKL1 --> E23
    PKL2 --> E24
    PKL1 --> E27
    PKL1 --> E28
    PKL1 --> E210
```

---

## 五、判決書四區塊正則表達式（Regex）切割引擎完整規則

本研究為精準切分臺灣交通裁決行政訴訟判決書之**「事實概要（`fact`）」、「原告主張（`plaintiff`）」、「被告答辯（`defendant`）」與「法院心證／判斷（`court`）」**四大結構區塊，發展出**雙軌分流正則剖析引擎**（來源：`重新找案件.ipynb` Cell 4、Cell 13）。

### 實證切割表現（全量 39,154 筆交通裁決判決）
- **全體常規審理案件（> 3 標題，39,079 筆）**：四大區塊 4/4 完整命中 **36,385 筆（93.11%）**
- **一審常規判決（無「上」字，36,549 筆）**：4/4 完整命中 **34,369 筆（94.04%）**
- **二審／再審判決（含「上」字，2,530 筆）**：4/4 完整命中 **2,016 筆（79.68%）**

### 核心設計亮點
1. **審級雙軌分流**：依 `JID` 字別是否含「上」（如 `交上`、`交上再`）自動切換一審 `FIRST_INSTANCE_PATTERNS` 與二審 `APPEAL_PATTERNS`。
2. **理由起訖鎖定**：以 `RE_REASON_START`（`事實及理由`／`理由`）起切，並於 `RE_REASON_END`（`據上論結`／`中華民國`）截斷，避免判決書尾端法條附錄或法官署名污染法院心證區塊。
3. **`court` 終界鎖定（防誤切）**：一旦命中第一個「法院判斷」大標題，其後文內若法官引述「原告主張…」或「被告答辯…」，一律視為法院論述內容，不再誤判為當事人區塊。
4. **序號回推事實經過**：若判決未寫「事實概要」標題、但「原告主張」前存在 `一、`（或 `壹、`），自動回推該段為 `fact`。
5. **二審合流標題偵測**：透過 `RE_APPEAL_COMBINED` 辨識二審常見的「原審起訴主張與答辯合併為同一大標」寫法。

### 完整 Python 正則定義與切分實作

```python
import re
from typing import Dict, List, Tuple, Any

# 1. 通用頂層編號正則（支援中文數字、全形括號、圓圈編號、阿拉伯數字）
PREFIX_PATTERN = (
    r"(?:[一二三四五六七八九十壹貳參肆伍陸柒捌玖拾]+、"
    r"|[(（][一二三四五六七八九十]+[)）]"
    r"|[㈠㈡㈢㈣㈤㈥㈦㈧㈨㈩]"
    r"|(?:[0-9]+[、．.]))\s*"
)

# 2. 【軌道一】一審判決專屬四區塊標題關鍵字（無「上」，如「交」、「交更」）
FIRST_INSTANCE_PATTERNS = {
    "fact": [
        r"事實及理由", r"事實概要", r"程序事項", r"爭訟概要",
        r"程序方面", r"程序部分", r"爭訟事實概要",
    ],
    "plaintiff": [
        r"原告主張", r"本件原告主張", r"原告起訴主張", r"原告起訴之主張",
        r"原告起訴請求", r"原告請求撤銷", r"原告部分", r"原告之主張",
        r"原告起訴意旨", r"原告訴訟代理人主張", r"原告主張要領",
        r"兩造陳述", r"原告訴之聲明", r"原告陳述", r"起訴略以",
    ],
    "defendant": [
        r"被告答辯", r"本件被告答辯", r"被告則以", r"被告則答辯",
        r"被告抗辯", r"被告則抗辯", r"被告之答辯", r"被告則辯稱",
        r"被告辯稱", r"被告部分", r"被告主張", r"被告則辯以",
        r"被告答辯略以", r"則答辯以", r"則答辯", r"則辯以",
        r"則抗辯", r"則辯稱",
    ],
    "court": [
        r"法院判斷", r"法院判斷如下", r"本院之判斷", r"本院的判斷",
        r"本院判斷", r"法院之判斷", r"法院之認定", r"本院之認定",
        r"得心證之理由", r"本院得心證之理由", r"本件爭點", r"兩造爭點",
        r"本件之爭執在於", r"本件爭執", r"茲說明如下", r"本院查",
        r"經查，原告", r"本件如事實概要欄所述之事實",
    ],
}

# 3. 【軌道二】二審／再審判決專屬四區塊標題關鍵字（含「上」，如「交上」、「交上再」）
APPEAL_PATTERNS = {
    "fact": [
        r"事實概要", r"爭訟概要", r"程序事項", r"程序方面",
        r"事實及理由", r"爭訟事實概要",
    ],
    "plaintiff": [
        r"上訴意旨略以", r"上訴人上訴意旨", r"上訴意旨", r"上訴人上訴意旨略以",
        r"上訴人主張略以", r"上訴人起訴主張", r"本件上訴人起訴主張", r"上訴人起訴",
        r"上訴人於原審起訴", r"被上訴人起訴主張", r"被上訴人於原審起訴",
        r"原告起訴主張", r"原告主張", r"再審原告起訴主張", r"再審原告主張",
        r"再審原告主張略以", r"提起上訴，主張", r"提起上訴主張", r"兩造陳述",
    ],
    "defendant": [
        r"被上訴人則以", r"被上訴人答辯", r"被上訴人則答辯", r"被上訴人答辯略以",
        r"被上訴人抗辯", r"被上訴人主張", r"上訴人則以", r"上訴人於原審抗辯",
        r"上訴人於原審答辯", r"被上訴人於原審答辯", r"被上訴人於原審抗辯",
        r"被上訴人於原審聲明駁回", r"聲明駁回上訴人之訴", r"未提出答辯",
        r"未為答辯", r"再審被告則未提出答辯", r"再審被告未提出答辯",
        r"再審被告", r"再審被告答辯", r"再審被告則以", r"被告答辯",
        r"被告則以", r"則答辯以", r"則答辯", r"則辯以", r"則抗辯",
    ],
    "court": [
        r"本院經核原判決", r"本院查", r"本院之判斷", r"本院判斷如下",
        r"本院的判斷", r"本院判斷", r"法院判斷", r"本院核原判決",
        r"本院經核", r"得心證之理由", r"本院得心證之理由",
    ],
}

# 4. 編譯雙軌行首錨定正則
def build_regex_dict(raw_dict: Dict[str, List[str]]) -> Dict[str, re.Pattern]:
    compiled = {}
    for cat in ["fact", "plaintiff", "defendant", "court"]:
        kw_str = "|".join(raw_dict[cat])
        if cat == "fact":
            compiled[cat] = re.compile(
                r"(?:^|\n)\s*(?:" + PREFIX_PATTERN + r")?(?:" + kw_str + r")"
            )
        else:
            compiled[cat] = re.compile(
                r"(?:^|\n)\s*(?:"
                + PREFIX_PATTERN + r"(?:" + kw_str + r")"
                + r"|(?:" + kw_str + r")(?:\s*[:：\n]|\s+略以|\s+聲明))"
            )
    return compiled

FIRST_REGEX_DICT = build_regex_dict(FIRST_INSTANCE_PATTERNS)
APPEAL_REGEX_DICT = build_regex_dict(APPEAL_PATTERNS)

# 5. 理由邊界、頂層標題計數與二審合流標題正則
RE_REASON_START = re.compile(r"(?:^|\n)\s*(?:事實及理由|理\s*由)\s*(?:\n|：|:)")
RE_REASON_END = re.compile(r"(?:^|\n)\s*(?:據上論結|中\s*華\s*民\s*國)")
RE_TOP_NUM = re.compile(r"(?:^|\n)\s*" + PREFIX_PATTERN)
RE_APPEAL_COMBINED = re.compile(
    r"(?:^|\n)\s*" + PREFIX_PATTERN + r".*?(?:起訴.*?主張.*?答辯|兩造陳述)"
)

# 6. 表格雜訊與附表截斷清洗（搭配 p_to_c 管線使用）
def clean_judgment_text(text: str) -> str:
    m = re.search(r"\n附表[一二三四五六七八九十]?[：:號\n]", text)
    if m:
        text = text[:m.start()]
    lines = [
        l for l in text.split("\n")
        if not any(ch in l for ch in ["│", "┌", "├", "└", "┐", "┤", "┘", "─", "┼"])
    ]
    return re.sub(r"\n\s*\n", "\n\n", "\n".join(lines)).strip()

# 7. 主切分函式（精準字元偏移切片 + court 終界鎖定 + 序號回推）
def parse_and_extract(jid: str, jfull: str) -> Dict[str, Any]:
    case_type = jid.split(",")[2] if len(jid.split(",")) > 2 else ""
    is_appeal = "上" in case_type
    regex_dict = APPEAL_REGEX_DICT if is_appeal else FIRST_REGEX_DICT

    # 鎖定理由區間
    m_start = RE_REASON_START.search(jfull)
    sp = m_start.start() if m_start else 0
    m_end = RE_REASON_END.search(jfull[sp:])
    ep = sp + m_end.start() if m_end else len(jfull)
    body = jfull[sp:ep]

    # 判定是否為 <= 3 標題之法定程序逕行駁回案
    heading_count = len(RE_TOP_NUM.findall(body))
    is_low_heading = heading_count <= 3

    candidate_hits: List[Tuple[int, str, str, int]] = []
    if is_appeal:
        m_comb = RE_APPEAL_COMBINED.search(body)
        if m_comb:
            candidate_hits.append((m_comb.start(), "plaintiff", m_comb.group().strip(), m_comb.end()))
            candidate_hits.append((m_comb.start() + 1, "defendant", m_comb.group().strip(), m_comb.end()))

    for cat in ["fact", "plaintiff", "defendant", "court"]:
        for m in regex_dict[cat].finditer(body):
            candidate_hits.append((m.start(), cat, m.group().strip().replace("\n", " "), m.end()))
    candidate_hits.sort(key=lambda x: x[0])

    # court 終界鎖定
    valid_hits = []
    first_court_pos = None
    for pos, cat, text, end_pos in candidate_hits:
        if first_court_pos is not None and cat in ("plaintiff", "defendant"):
            continue
        if cat == "court" and first_court_pos is None:
            first_court_pos = pos
        valid_hits.append((pos, cat, text, end_pos))

    found_cats = {x[1] for x in valid_hits}

    # 序號回推事實經過
    if "fact" not in found_cats and "plaintiff" in found_cats:
        p_pos = [x[0] for x in valid_hits if x[1] == "plaintiff"][0]
        prefix_before = re.search(r"(?:^|\n)\s*[一壹]、", body[:p_pos])
        if prefix_before:
            found_cats.add("fact")
            valid_hits.append((prefix_before.start(), "fact", "序號回推事實經過", prefix_before.end()))
            valid_hits.sort(key=lambda x: x[0])

    # 依序切分四大區塊
    sections = {"fact": "", "plaintiff": "", "defendant": "", "court": ""}
    if valid_hits:
        sorted_hits = sorted(valid_hits, key=lambda x: x[0])
        for i, (h_start, cat, _, h_end) in enumerate(sorted_hits):
            next_pos = sorted_hits[i + 1][0] if (i + 1) < len(sorted_hits) else len(body)
            sec_text = body[h_end:next_pos].strip()
            sections[cat] = sec_text if not sections[cat] else sections[cat] + "\n\n" + sec_text
    else:
        sections["court"] = body.strip()

    return {
        "jid": jid,
        "is_appeal": is_appeal,
        "is_low_heading": is_low_heading,
        "missing_cats": [c for c in ["fact", "plaintiff", "defendant", "court"] if c not in found_cats],
        "sections": sections,
    }
```

---

## 六、Prompt 設計檢討與已知缺點（由 Gemini Neon 點評）

> [!NOTE]
> 以下檢討係由 **Gemini Neon** 逐字審閱本庫 `experiments/` 內全部 14 組 `prompt.md` 後整理而成，旨在誠實揭露各實驗設計之方法論限制與潛在偏差，供日後改進或引用本庫結果時作為參考。

### 1. 跨實驗共通的 7 大設計缺點

1. **缺乏操作型定義與 Few-shot 邊界範例（過度依賴 Zero-shot 主觀判斷）**
   - 多數實驗只提供抽象說明或單一範例，未界定灰色地帶與評分刻度。例如 `G2-10` 的 `naivety_score`（瞎度 1–5 分）只寫了 1 分與 5 分的極端定義，**2、3、4 分完全空白未定義**；同實驗試圖依語氣判定「民眾自撰 vs 專業代筆／律師」，但判決書內的「原告主張」已先經法官／書記官轉寫摘要，拿轉寫文本反推撰寫者身分本身即存在資料失真。
2. **事後諸葛偏誤（結果洩漏 / Hindsight Bias）**
   - `G2-10` 將 **`【判決主文】`（勝訴／敗訴結果）與 `【原告主張原文】` 一併輸入**再請模型評定瞎度分數，模型會因已知勝負而潛意識拉高敗訴案分數、壓低勝訴案分數，導致瞎度與勝敗率間產生人為相關（結果洩漏）；`G2-01` 與 `G2-07` 亦因同時看見結果與理由，容易以勝負反推證據有利方向與關鍵性。
3. **指令自相矛盾（Contradictory Instructions）**
   - `G2-03`、`G2-04`、`G2-05`、`G2-08`、`G2-09` 開頭皆要求「嚴禁輸出英文或其他語言」，卻又要求英文 JSON Key；`G2-08` 範例更直接使用英文 `Claim:`／`Data:`／`Warrant:`，文中並殘留中英夾雜筆誤（`為 internally 命名簡短 category`）。
   - `G1-04`（第三版被告答辯）前段要求「必須從黃金分類標準選標籤」並塞入整份原告／法院分類表，後段 `<被告答辯分析>` 卻改要求「從 8 個固定選項挑選」，前後衝突且浪費 Token。
   - `G1-01`（第二版開放標籤）在 `<原告主張分析>` 內誤寫成「請從原告／被告的藉口或理由中提煉」，主體混淆。
4. **強烈立場與誘導性用詞（Leading / Loaded Wording）**
   - `G1-01` 稱原告主張為「藉口」，`G2-10` 使用「法盲藉口」、「荒謬」、「無稽之談」、「犀利點出」等強負面詞彙，會系統性將模型推向嚴苛評分。
   - `G2-03`／`G2-04` 在有 C 無 P 偵測中直接以「為了防禦判決被廢棄而貼上的『公版樣板／罐頭文字』」、「已讀不回」作為範例，強烈誘導模型將法官正常依職權論述一律貼上負面標籤。
   - `G1-01`／`G1-03` 的論證結構只給 `(A) 逐點反駁` 與 `(B) 獨立敘事` 二選一，缺少「混合結構」選項，且 B 的範例偏極端特例。
5. **單一 Mega-Prompt 認知過載＋雙模型混跑未標記**
   - `G2-01` 要求單次推論同時完成 9 大巢狀任務（單條證據即須填 10 欄位含 5 段原文 quote），易導致長輸出截斷、JSON 修復失真與後半段任務注意力衰減。
   - `G2-01` 係由 `models/gemma-4-31b-it` 與 `gemini-3.8-flash-high` 混跑，但輸出檔未記錄單筆來源模型，形成無法事後拆分的模型異質性偏差。
6. **格式脆弱、隨機範例飄移與強迫歸類**
   - `G1-01`／`G1-03`／`G1-04` 採 Markdown 文字排版而非原生 JSON Schema，後續仰賴正則硬抽易受格式微變影響。
   - `G1-03` 每次推論對每個分類標籤隨機抽 5 筆範例，導致不同案件實際看到的 Prompt 不一致，影響可重現性。
   - `G2-01`（`case_type`）、`G2-03`/`04`（`sub_category`、`court_legal_principle`）允許模型開放自創導致標籤碎片化；事後補救的 `G2-05` 規定「無精確對應即選最接近者」且無相似度門檻，易將無關長尾硬塞入既有類別。
7. **結構設計盲點、自抽自評誤差放大與非專業法學用語**
   - `G2-06`（d3-nano 六維度多標籤）每個維度內部皆設為**單選題**（`type: "choice"`），同一維度若同時出現多項爭點（如「號誌故障」＋「黃燈秒數過短」）必然漏標；且跨維度選項語意重疊（如「緊急送醫急診」vs「突發身體不適緊急就醫」）。
   - `G2-08`（法院資訊落差）以同一模型 `models/gemma-4-31b-it` 自抽自評，且 GEval 比對的是壓縮後的摘要而非原文，前段遺漏即導致後段誤判（實測 3,221 案中有 3,204 案、高達 99.5% 被判存在資訊落差，幾乎失去區辨力）。
   - 多組實驗強調「嚴禁改寫原文」，但 Prompt 範例自身卻在 quote 結尾加入 `...` 省略號，且缺乏程式端精確子字串驗證。
   - 非法學專業背景所致之概念混雜：如 `G1-02` 以刑法「質疑有罪／請求減刑」類比行政罰；`G2-02` 將性質不同之道交條例第 62 條（車禍肇逃）與第 60 條（不服稽查逃逸）合併為單一類別。

### 2. 各實驗主要 Prompt 缺點速查表（14 組）

| 編號 | 實驗名稱 | 主要已知缺點（Gemini Neon 點評） |
| :--- | :--- | :--- |
| **G1-01** | 法院論證手法 v2（開放標籤） | Markdown 輸出解析脆弱；原告區塊誤寫「原告／被告藉口」；A/B 結構無混合類；開放標籤發散 |
| **G1-02** | 分類體系：黃金標籤標準 | 階段一僅看標籤字面無案情上下文；階段二以刑法「有罪／減刑」類比行政罰 |
| **G1-03** | 法院論證手法 v3（黃金標籤） | 每次隨機抽 5 範例致 Prompt 不一致；Markdown 非 JSON 輸出；允許自創 `[其他:...]`；A/B 結構缺混合類 |
| **G1-04** | 法院論證手法 v3（被告與證據） | 指令矛盾（塞入原告／法院黃金分類表卻改令由 8 個固定選項挑選）；影像品質缺乏操作定義 |
| **G2-01** | 多任務抽取（肇逃／超速） | 9 任務過載易截斷與後半段偷懶；雙模型混跑未記單筆來源；`case_type` 開放碎片化；範例含 `...` 違反逐字摘錄 |
| **G2-02** | d3-nano 違規分類（肇逃／超速） | 將道交條例第 62 條（肇逃）與第 60 條（拒檢逃逸）綁為同類；`q_defense_category` 為單選致複合抗辯漏標 |
| **G2-03 / 04** | 攻防配對（主資料集／驗證集） | 「嚴禁英文」與英文 Key 矛盾；「公版樣板／罐頭文字／已讀不回」具強誘導性；次分類與法理名詞未封閉 |
| **G2-05** | 原告次分類標準化對照 | 「嚴禁英文」與英文 Key 矛盾；僅看標籤短詞無上下文；「無對應選最接近」缺相似度門檻易硬歸類 |
| **G2-06** | d3-nano 多標籤爭點分類 | 各維度內部皆為單選（同維度多爭點必漏標）；跨維度選項語意重疊（緊急送醫 vs 身體不適就醫、無錄影 vs 照片模糊） |
| **G2-07** | 證據抽取與原告知情 | `is_decisive`（勝負關鍵）無操作定義；原文佐證無程式子字串比對；未輸入被告答辯卻要求判定 `provider` |
| **G2-08** | 法院新揭露資訊落差 | 同模型自抽自評；以壓縮摘要互比放大誤判（99.5% 被判有落差）；「嚴禁英文」與 `Claim/Data/Warrant` 矛盾；筆誤 `internally` |
| **G2-09** | 法官法理次分類聚類 | 「嚴禁英文」與英文 Key 矛盾；長列表單次塞入易漏項或微改原字串；分群顆粒度與群數無約束 |
| **G2-10** | 原告主張法理薄弱度（瞎度） | 結果洩漏（餵入判決主文勝負後才評瞎度）；2–4 分無定義、無 Few-shot；強負面誘導詞；拿法官轉寫文反推是否律師代筆 |

---

## 七、`.jsonl.gz` 讀取範例（Python）

```python
import gzip, json

with gzip.open(
    "experiments/02_Gemma31B_Gemini3.8與d3nano_系列/01_多任務抽取_肇事逃逸與超速/01_多任務抽取_超速行駛_4507案.jsonl.gz",
    "rt",
    encoding="utf-8",
) as f:
    for line in f:
        record = json.loads(line)
```

---

## 八、有趣的資料與延伸閱讀

1. **司法院「終結案件」開放資料**：可在同一個[司法院資料開放平臺](https://opendata.judicial.gov.tw/dataset?categoryTheme4Sys%5B0%5D=051&sort.publishedDate.order=desc&page=1#)查詢與下載「終結案件」相關資料集。
2. **國立清華大學人文社會 AI 應用與發展研究中心（HSSAI）相關司法研究平臺**：
   - 裁判書研究平臺：https://hssai-verdictstudy.phys.nthu.edu.tw/
   - 憲法法庭／大法官解釋研究平臺：https://hssai-concourt.phys.nthu.edu.tw/
