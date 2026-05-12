# Avy 使用習慣優化方案（brainstorm 版）

這份文件是 `zhenheco/colleague-skill` fork 的個人化方向，用來把 upstream 的 dot-skill 調成更符合 Avy 的工作流。

## 核心目標

1. **Hermes-first**：以 Hermes Agent 作為主要入口、記憶、路由與儀表板；Claude Code / Codex / Gemini 作為可被調度的專家工具。
2. **台灣繁中預設**：使用者用中文時，輸出預設採正體中文、台灣用語與務實口吻；避免簡中語感。
3. **成本感知蒸餾**：一般 skill 生成先用低成本流程；需要深度研究、架構判斷、品牌/商業定位時才升級到高成本模型或深度研究模式。
4. **Obsidian-first 知識落地**：丟給 Agent 的知識、文章、想法，預設整理到 iCloud Obsidian vault `aa`，而不是散落在專案資料夾。
5. **市場現況驗證**：新專案、商業模式、重大 refactor 前，先查 web/GitHub 是否已有可 fork 或可借鏡的專案，再決定要不要自己做。
6. **AI-team 專家分工**：把生成的角色 Skill 視為可被 Hermes manager/router 調度的 specialist profile，而不只是單一 prompt。
7. **會議/影音逐字稿友善**：支援把 faster-whisper 產出的逐字稿、SRT、會議筆記作為 relationship / colleague / celebrity 的高品質來源。

## 建議的 dot-skill 使用模式

### 1. 預設工作流

```text
使用者 → Hermes manager → dot-skill / generated skill → Codex/Gemini/Opus 視需要介入 → Obsidian 保存結論
```

- Hermes：負責對話、記憶、任務拆解、路由、排程與 dashboard。
- dot-skill：負責把某個人、角色、專家方法論蒸餾成可重用 Skill。
- Codex：負責實作、測試、重構。
- Gemini：負責 review、長上下文比對、第二意見。
- Opus：只在深度策略、架構、brainstorm、複雜規劃時升級。

### 2. Brainstorm 模式

當使用者說「brainstorm / brainstome / 幫我想優化」時，先不要直接改 prompt，先產出三層方案：

1. **快修版**：1 小時內可完成，低風險、低成本。
2. **產品化版**：把流程做成可重複使用的工具或專案慣例。
3. **野心版**：假設資源較充足，設計成 AI-team / SaaS / dashboard 級別。

每層都要列：

- 要改的檔案或模組
- 對 Avy 工作流的好處
- 成本/風險
- 驗證方式

### 3. 資料來源優先順序

1. 使用者直接提供的素材、會議逐字稿、Obsidian 筆記。
2. 專案 repo / GitHub issues / README / docs。
3. Web/GitHub 現況搜尋。
4. 飛書、Slack、Email 等工作資料。
5. 公開影音字幕與長文訪談。

## 本 fork 的初始改動建議

- 在 `SKILL.md` 加入 Avy workflow overlay：語言、成本路由、Obsidian、brainstorm、Hermes-first。
- 新增 `prompts/avy_brainstorm_optimizer.md`：專門用來把 upstream dot-skill 產物依 Avy 的工作習慣再優化。
- 保留 upstream 相容性：不要硬編 Hermes 安裝路徑；仍用 repo root 相對路徑。
- 後續若要 upstream PR，應把 Avy 專屬內容改成可設定 profile，而不是寫死個人偏好。

## 驗證清單

- `python3 tools/skill_writer.py --action list` 能正常執行。
- `python3 tools/install_hermes_skill.py --dry-run` 能正確找到 Hermes skill 目標。
- `pytest` 通過或只剩 upstream 已知錯誤。
- 使用 `/dot-skill brainstorm` 時，回覆能先給三層方案，而不是直接生成角色。
