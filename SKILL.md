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

會走到這個 skill 的典型病史：安全檢查寫出來了但沒掛進任何自動執行的地方，
血淚教訓全躺在規則文件與記憶裡當散文。**本 skill 的產出一律要掛上去**——
掛哪由你的環境決定（定期健檢 runner、repo 的 `make check`、CI job），但不掛不算完成。

## Workflow（6 步 FSM）

### 1. INTAKE — 提取不變量
從事故素材（memory topic file / lessons.md / 口述）提取一句「**什麼 pattern 出現就代表違規**」。
寫不出這一句 → 素材還不是不變量，回去先把事故寫清楚。

### 2. GREP-ABILITY 判斷（分流閘）
問：「違規能被靜態掃描抓到嗎？」（regex 可表達、目標檔案位置固定、無需執行期狀態）

- **能** → 續行本 skill
- **不能**（行為紀律 / 需執行期上下文）→ 改走 rule injection（一條規則寫成「核心 + Self-check 觸發句 + Backfire 例外」三段）或執行期的 hook 攔截，**不要硬寫爛 guard**

### 3. AUTHOR — 寫 check script
位置：跟著它要守的東西走——守 agent 設定就放設定 repo 的 `scripts/check_<topic>.py`，守專案碼就放該 repo 的 `scripts/check-<topic>.sh`。命名一律 `check_<topic>`，之後靠 glob 就能全跑。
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
| agent / 環境設定類 | 定期健檢 runner 的檢查清單（排程每日跑一次） |
| 專案碼類 | 該 repo 的 `make check` target，或 CI 的 lint job |
| commit 時機類 | 既有的 pre-commit / pre-push gate；**新增一道閘要先問過 repo owner**——兩道閘搶同一個 marker 會互相打架 |

### 6. REGISTER — 登記 + commit
- commit message 含事故 source（事後檢討的檔名 / issue 連結），commit 進 guard 所在的那個 repo
- 若你的環境有索引（skill 索引 / 檢查清單 / 文件目錄），新增 script 後重建一次，否則它對發現機制是隱形的

## 兩個值得先寫的 guard

- **設定肥大上限** — 示範 allowlist ratchet：既有超標項列進名單「只准刪不准加」，新增的立即 FAIL
- **孤兒偵測**（寫了但沒有任何入口能到達的 script / skill / rule）— 示範多通道可達性檢查，也正好抓住本 skill 第 5 步「掛載缺席」那個反模式

## Anti-Patterns

- **Guard 對現實撒謊**：起手紅但無人處理 → 該用 ratchet，不是調高上限或關掉
- **一 guard 多事故**：一個 script 想抓三類違規 → 拆三個（gbrain 35 個各管一事）
- **Prose-only guard**：沒有負向測試的 guard 是安慰劑
- **掛載缺席**：「之後再掛」——寫好卻沒接上任何執行路徑的檢查，跟沒寫沒有分別

## Backfire 例外

- **不可 grep 化的行為紀律**硬寫 guard → false positive 淹沒真信號；走 Path B rule 或 hook
- **一次性事故**（非 recurring pattern）不值得 guard——先 memory 記錄，第二次復發再升級
- **探索期 / prototype 碼**不掛 guard——結構還在動的東西，guard 只會綁死它

## 它跟其他防線的關係

- **錨定式檢查**（驗某幾句關鍵文字還在不在）防的是「安全條文被瘦身誤刪」；本 skill 產出的是**掃描軸**（違規 pattern 一出現就抓）。兩者互補，別互相取代
- **執行期 hook 攔截**在動作發生的當下擋；本 skill 是靜態掃描，事前抓。兩層防禦，漏網的形狀不同
- **規則注入**（把教訓寫成行為紀律）處理 grep 不到的那半——第 2 步的分流閘就是在決定該走哪邊
- 硬護欄保留禁令式措辭是對的，但每條禁令都要配一個 canonical 修法位置，否則 guard 只會罵人不會指路
