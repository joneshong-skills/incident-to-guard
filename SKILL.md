---
name: incident-to-guard
description: 把血淚事故升級成可執行的機器護欄（grep/python check script + 掛載）。Use when the user says "把這個教訓做成 guard", "機器化這條規則", "這事故要防再犯", "make this a guard", "turn this lesson into a check", or after any incident postmortem where the violation is statically detectable.
io:
  input:
    - mime: "text/markdown"
      description: "事故素材（memory topic file / lessons.md 條目 / 口述教訓）"
  output:
    - mime: "text/x-python"
      description: "check script + 掛載紀錄 + commit"
disable-model-invocation: true
---

# Incident-to-Guard — 事故→機器護欄

蠶食自 garrytan/gbrain 的 check-*.sh 家族（35 個 script，MIT，2026-07-16）。
對方核心哲學：**每個 check script 對應一次真實事故**，header 註解即事故墓誌銘+修法；
「A written rule caused this disease; a guard cures it」——書面規則會被遺忘，guard 不會。

我方病史對照：`verify-safety-pins.py` 寫了但零自動化掛載、血淚教訓全在 rules/MEMORY 為散文。
本 skill 的產出一律掛進 `ws-config-health`（launchd 每日 07:40）或 workshop `make check`。

## Workflow（6 步 FSM）

### 1. INTAKE — 提取不變量
從事故素材（memory topic file / lessons.md / 口述）提取一句「**什麼 pattern 出現就代表違規**」。
寫不出這一句 → 素材還不是不變量，回去先把事故寫清楚。

### 2. GREP-ABILITY 判斷（分流閘）
問：「違規能被靜態掃描抓到嗎？」（regex 可表達、目標檔案位置固定、無需執行期狀態）

- **能** → 續行本 skill
- **不能**（行為紀律 / 需執行期上下文）→ 改走 rule injection（cannibalize Path B 格式：核心+Self-check+Backfire）或 hook-observatory handler，**不要硬寫爛 guard**

### 3. AUTHOR — 寫 check script
位置：`~/.claude/scripts/check_<topic>.py`（config 類）或 `~/workshop/scripts/check-<topic>.sh`（repo 碼類）。
結構模板（三要素缺一不可）：

1. **Header 事故墓誌銘**：日期 + 事故一句話 + 代價 + 修法出處（gbrain 慣例：讓 script 自己解釋為何存在）
2. **三級輸出**：`[PASS]`/`[WARN]`/`[FAIL]`，FAIL 必印 canonical 修法位置（不只報錯，要指路）
3. **Allowlist ratchet**（有既有債時）：既有違規列名單檔「只准刪不准加」，新違規立即 FAIL——guard 對現實誠實，又不日日狼來了

### 4. NEGATIVE TEST（強制，沒過禁掛載）
- 正向：現況跑一次，exit code 與輸出符合預期
- **負向：注入違規樣本（假檔案 / 抽 allowlist 項）必須轉紅**，再 restore 回綠
- 綠燈自欺是 spec-driven-tests 教訓的 guard 版：只驗證「會過」的 guard 什麼都防不了

### 5. MOUNT — 掛載（寫了不掛 = 前車之鑑）
| Guard 類型 | 掛載點 |
|-----------|--------|
| ~/.claude config 類 | `ws_config_health.py` 的 `CHECKS` 清單（launchd 每日 07:40） |
| workshop repo 碼類 | `~/workshop/Makefile` 的 `check` target |
| commit 時機類 | verification gate hook 已存在；新增 pre-commit 需 owner 同意 |

### 6. REGISTER — 登記 + commit
- commit message 含事故 source（memory 檔名 / issue 連結）；改 ~/.claude → commit ~/.claude repo
- 新 skill/script 建立後跑 `~/.local/bin/python3 ~/.claude/data/skill-index/build-triggers.py`（否則 skill-reachability gate 會 WARN——它自己就是本 skill 的產物之一）

## 首批實例（參考實作）

- `~/.claude/scripts/check_config_bloat.py` — config 肥大上限（allowlist ratchet 範例）
- `~/.claude/scripts/check_skill_reachability.py` — skill 孤兒偵測（多通道可達性範例）

## Anti-Patterns

- **Guard 對現實撒謊**：起手紅但無人處理 → 該用 ratchet，不是調高上限或關掉
- **一 guard 多事故**：一個 script 想抓三類違規 → 拆三個（gbrain 35 個各管一事）
- **Prose-only guard**：沒有負向測試的 guard 是安慰劑
- **掛載缺席**：「之後再掛」= verify-safety-pins.py 的零掛載重演

## Backfire 例外

- **不可 grep 化的行為紀律**硬寫 guard → false positive 淹沒真信號；走 Path B rule 或 hook
- **一次性事故**（非 recurring pattern）不值得 guard——先 memory 記錄，第二次復發再升級
- **探索期 / prototype 碼**不掛 guard（coding-discipline §1 Backfire 一致）

## 與既有生態對齊

- `verify-safety-pins.py`：防「安全句被誤刪」（錨定軸）；本 skill 產出防「違規 pattern 出現」（掃描軸），互補
- `hook-observatory`：執行期攔截（PreToolUse）；本 skill 是靜態掃描，兩層防禦
- `cannibalize` Path B/D：本 skill 是 Path D 的特化（guard 型 tool），事故素材常來自 Path B 寫過的 rule
- `coding-discipline` §6 Positive Steering：guard 屬「硬護欄類」，禁令保留 + 配 canonical 修法即正向做法
