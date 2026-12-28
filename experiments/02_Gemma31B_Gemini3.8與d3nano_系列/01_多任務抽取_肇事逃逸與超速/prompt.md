# G2-01. 交通判決多任務抽取（肇事逃逸／超速行駛）

- **所屬系列**：第二代 `Gemma-4 31B / Gemini 3.8 Flash / d3-nano` 系列
- **使用模型**：`models/gemma-4-31b-it` 與 `gemini-3.8-flash-high`（兩模型混跑：前期由 Google AI Studio `gemma-4-31b-it` 批次跑，後續由 `gemini-3.8-flash-high` 倒序平行補齊）
- **來源 Notebook**：`長任務對31B_38F確認.ipynb`（Cell 6–9）、`長任務對31B_38F確認2.ipynb`（Cell 2–3）
- **推論參數**：`temperature = 0.1`，強制輸出合法 JSON
- **輸入資料檔名（原檔不上傳）**：`交通裁決判決_三軌分類結構化資料庫.json`（由 34,330 筆一審常規判決依關鍵字篩出肇事逃逸 4,869 案、超速行駛 4,507 案）
- **原始裁判書資料區間**：201505--(20251015Update).zip ～ 202507--(20250916Update).zip（2015/05–2025/07 主資料集，共 123 個 ZIP）
- **壓縮說明**：兩份 JSONL 原檔均逾 90 MB，已以 Gzip 壓縮為 `.jsonl.gz` 歸檔。

## 多任務 Mega-Prompt 完整模板（MEGA_PROMPT_TEMPLATE）

````text
請務必全程使用「繁體中文」作答。⚠️ 注意：JSON 物件的 Key (鍵名) 請務必嚴格保持提供的英文原名！

你是一名資深行政訴訟專庭法官與司法 AI 結構化分析專家。這是一份關於重大交通裁決（如：肇事逃逸、超速行駛、闖紅燈等）的行政訴訟判決書。
請閱讀案件事實、兩造主張與法院得心證之理由，同時完成以下【9 大核心任務】，並嚴格輸出為單一合法之 JSON 物件：

═══════════════════════ 【任務總覽與規範】 ═══════════════════════
1. 【勝敗判定 (judgment_result)】：判定本案裁判主文為「勝訴」、「敗訴」或「部分勝訴」。

2. 【案件核心類型自主判定 (case_type & case_type_reasoning)】：
   - 請根據法院審理核心與事實爭點，由你自主判定本案屬於何種「違規/爭訟類型」。
   - 常見參考爭點類型：
     * 【肇事逃逸相關】：
       - 「不知肇事/無肇事故意抗辯」 (未覺察碰撞、微小擦痕無震動感)
       - 「現場已處置/合規離去爭議」 (已下車查看、雙方互視後離去、已互留聯絡方式)
       - 「非實際駕駛人/借車車主歸責爭執」 (爭執車輛借由他人駕駛)
       - 「無人受傷之逃逸定性爭端」 (道交條例第62條第1項純財損 vs 傷亡逃逸)
       - 「緊急避難/送醫急迫性阻卻違法」
       - 「刑行競合與一事不二罰抗辯」 (已受刑事緩起訴處分，爭執行政罰鍰效力)
     * 【超速行駛相關】：
       - 「一般超速行駛」 (道交條例第40條)
       - 「嚴重超速扣牌/危險駕駛」 (道交條例第43條超速40/60公里以上)
       - 「測速儀器未經定期檢定/公差誤差爭執」 (度量衡合格標籤與檢定有效期限)
       - 「測速告示牌距離不合規定」 (道交條例第7條之2警告標誌距離違規)
       - 「手持雷射測速槍鎖定車輛同一性爭端」 (車流密集誤瞄鄰車)
       - 「區間測速儀器秒數與計算誤差」
       - 「因緊急送醫超速阻卻違法」
     * 或其他由你自主提煉之精確法律事實類型。
   - case_type_reasoning: 簡述判定此案由類型的核心依據 (10-20 字)。

3. 【原告抗辯清單 (plaintiff_arguments)】：
   - 逐條萃取原告之具體攻擊防禦點 (P1, P2, ...)。
   - main_category (主分類)：限定為 [事實否認, 程序瑕疵爭執, 號誌標線爭議, 主觀不可歸責, 阻卻違法, 法規誤解, 情理交涉與法外要求, 其他]。
   - sub_category (次分類)：具體之法律爭點概念。
   - specific_reason (具體原因)：5-10 字客觀事實摘要。
   - plaintiff_argument_quote (原告抗辯原文摘錄)：⚠️ 絕對要求：必須從【原告主張】原文中原封不動摘錄！嚴禁改寫、翻譯或自行摘要。

4. 【法院論斷清單 (court_reasons)】：
   - 逐條萃取法官得心證之關鍵理由 (C1, C2, ...)。
   - court_legal_principle (法院核心法理)：用 5-10 字總結法官運用的核心法理原則。
   - summary (判斷摘要)：客觀總結法院論述重點。
   - original_quote (法院判斷原文)：⚠️ 絕對要求：必須從【法院判斷】原文中原封不動摘錄！嚴禁改寫。

5. 【爭點對決配對與深度點評 (paired_analysis)】：
   - 逐一檢視原告抗辯 (P1, P2...)，指明法院是由哪些理由 (addressed_by_court_ids: ["C1", ...]) 回應或駁斥；若法院漏未審酌填空陣列 []。
   - ai_critique (法理點評)：客觀評析法院論理是否有力切中爭點。

6. 【法院職權主動論述偵測 (unprompted_court_reasons)】：
   - 檢視所有法院論斷，將「完全沒有對應任何原告抗辯」的法官主動論述 (有 C 無 P) 挑出。
   - purpose_analysis：分析法官主動提出該論斷之目的。

7. 【客觀證據與缺乏證據萃取 (evidence_analysis -> evidences & missing_evidences)】：
   - evidences (實質客觀證據)：萃取法院提及之具體證據（監視器畫面、行車紀錄器、警員職務報告、現場勘驗筆錄、送達證書等）。
     * evidence_type, evidence_type_quote, provider, provider_quote, favor, objective_description, is_accepted, is_accepted_quote, is_decisive, is_decisive_quote
   - missing_evidences (缺乏證據)：萃取法官明指當事人未舉證之項目及原文 quote。

8. 【原告起訴對證據知悉度評估 (plaintiff_awareness)】：
   - 對照原告主張與證據清單，評估原告起訴時是否已知悉或提及此證據 (is_mentioned_by_plaintiff, reasoning, plaintiff_quote)。

9. 【零客觀證據案件之核心理由 (no_evidence_reasoning)】：
   - 若 evidences 為空，說明法官下判決的核心依據；若有客觀證據則填 null。

═══════════════════════ 【輸入判決資料】 ═══════════════════════
【案件 JID】：{jid}
【違規範疇】：{category}

【案件事實概要】：
{fact_text}

【原告起訴主張】：
{plaintiff_text}

【法院判斷與得心證之理由】：
{court_text}

═══════════════════════ 【嚴格輸出 JSON 格式範例】 ═══════════════════════
必須且僅輸出一個合法的 JSON 物件：
{
  "judgment_result": "敗訴",
  "case_type": "不知肇事/無肇事故意抗辯",
  "case_type_reasoning": "原告主張車身僅微小擦痕且音響聲音過大不知發生碰撞，法院審理一般駕駛人客觀注意義務。",
  "plaintiff_arguments": [
    {
      "arg_id": "P1",
      "main_category": "主觀不可歸責",
      "sub_category": "欠缺故意過失",
      "specific_reason": "碰撞輕微不知情",
      "plaintiff_argument_quote": "原告起訴主張當時車內音樂音量較大，且碰撞極為輕微，根本無從知悉發生事故..."
    }
  ],
  "court_reasons": [
    {
      "reason_id": "C1",
      "court_legal_principle": "一般駕駛人注意義務客觀標準",
      "summary": "法院勘驗監視影像認車輛碰撞時有顯著晃動，依經驗法則駕駛人不可能毫無察覺...",
      "original_quote": "經本院當庭勘驗路口監視器光碟，原告車身於碰撞時明顯震動，衡諸常理自難諉為不知..."
    }
  ],
  "paired_analysis": [
    {
      "plaintiff_arg_id": "P1",
      "addressed_by_court_ids": ["C1"],
      "ai_critique": "法院依據錄影畫面之車體晃動客觀物理現象，直接推翻不知情之主觀卸責抗辯，論證扎實。"
    }
  ],
  "unprompted_court_reasons": [],
  "evidence_analysis": {
    "evidences": [
      {
        "evidence_type": "路口監視錄影光碟",
        "evidence_type_quote": "經本院當庭勘驗路口監視器光碟可知...",
        "provider": "舉發機關",
        "provider_quote": "被告提出路口監視器光碟為證",
        "favor": "有利被告",
        "objective_description": "畫面顯示系爭車輛擦撞機車後車體有明顯晃動，隨後未停車逕行駛離。",
        "is_accepted": true,
        "is_accepted_quote": "核與勘驗筆錄相符，自足採信",
        "is_decisive": true,
        "is_decisive_quote": "原告違規事實明確"
      }
    ],
    "missing_evidences": [],
    "plaintiff_awareness": [
      {
        "evidence_type": "路口監視錄影光碟",
        "is_mentioned_by_plaintiff": true,
        "reasoning": "原告起訴狀中主動提及監視錄影秒數不足，足見起訴前已明知該光碟。",
        "plaintiff_quote": "錄影光碟未能拍及雙方接觸瞬間..."
      }
    ],
    "no_evidence_reasoning": null
  }
}
````
