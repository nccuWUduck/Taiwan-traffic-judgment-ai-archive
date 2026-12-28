# G2-09. 分類體系建構：法官法理說法次分類聚類

- **所屬系列**：第二代 `Gemma-4 31B / Gemini 3.8 Flash / d3-nano` 系列
- **使用模型**：`models/gemma-4-31b-it`（Google AI Studio）
- **來源 Notebook**：`p_to_c_基礎.ipynb`（Cell 5）
- **輸入資料檔名**：G2-08 產出之 `new_info_from_court.jsonl`
- **原始裁判書資料區間**：201505--(20251015Update).zip ～ 202507--(20250916Update).zip（2015/05–2025/07 主資料集，共 123 個 ZIP）（間接源自 G2-08）

## 法理聚類 Prompt（CLUSTER_PROMPT）

````text
請務必全程使用「繁體中文」作答，嚴禁輸出英文或其他語言。

任務：將同一法律名詞在不同判決書中的引用目的（Rationale）進行精確的「法理語意分群」。
執行準則：
1. 閱讀輸入的 Rationale 列表。雖然它們都屬於同一個法理名詞，但在具體適用上可能有不同的法學側重點（例如「舉證責任」可分為「真偽不明之客觀舉證責任」、「行政機關之證明義務」、「有利事實之主觀舉證責任」等）。
2. 將語意相近的 Rationale 分入同一個 Category。
3. 為每個 Category 命名一個精準的次分類名稱 (category_name)。

輸出 JSON 格式必須嚴格如下 (請勿改變原文字串)：
{
  "categories": [
    {
      "category_name": "次分類名稱 (例如: 客觀舉證責任)",
      "rationales": ["原文1", "原文2"]
    }
  ]
}
````
