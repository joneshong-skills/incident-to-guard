<h1 align="center">incident-to-guard</h1>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md"><b>繁體中文</b></a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/incident-to-guard/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/incident-to-guard?style=flat-square" alt="License"></a>
  <a href="https://github.com/joneshong-skills/incident-to-guard/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/incident-to-guard?style=flat-square" alt="Stars"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">把事後檢討變成一支會自己跑的檢查腳本。書面規則會被忘記，guard 不會。</p>

---

## 問題

出了事、想清楚了、寫下來——寫進規則檔、記憶、檢討文件。六週後同一件事又發生一次，因為**散文不會執行**。

這個 skill 把教訓轉成 `check_<topic>` 腳本，而且**把它掛上去**——掛在不需要任何人記得的地方。

## 工作流

六步，其中兩步是可以 fail 的閘：

1. **提取不變量** — 把事故縮成一句：**什麼 pattern 出現就代表違規**？寫不出這句，代表事故還沒被理解到可以守。
2. **Grep-ability 閘** — 靜態掃描抓得到嗎？regex 表達得出、檔案位置固定、不需執行期狀態。抓不到就改寫規則或執行期 hook。硬把抓不到的東西塞進 guard，只會產生淹沒真信號的 false positive。
3. **寫腳本** — 三要素缺一不可：header 的事故墓誌銘（日期、發生什麼、代價、修法在哪）、三級輸出（`[PASS]`/`[WARN]`/`[FAIL]`，FAIL 要**指路**不只是報錯）、有既有債時加 allowlist ratchet。
4. **負向測試（強制）** — 注入違規樣本，確認它轉紅，再還原。只驗過「會過」的 guard 什麼都防不了。
5. **掛載** — 選一條執行路徑：定期健檢 runner、`make check`、CI job、commit 時機的閘。**寫了不掛等於沒寫。**
6. **登記** — commit message 帶事故出處，重建讓它被發現的那個索引。

## Allowlist ratchet

單獨拿走都值得的一招。guard 第一天就紅、而紅的是既有債時，**不要調高門檻，也不要關掉**。把現有違規列進一份「只准刪不准加」的名單：既有的容忍、新增的立即 FAIL。guard 對現實誠實，又不會天天狼來了，而名單縮短本身就是進度的可見紀錄。

## 反模式

- **guard 對現實撒謊** — 起手紅但無人處理。該用 ratchet。
- **一個 guard 管多起事故** — 拆開。一支腳本、一起事故、一段墓誌銘。
- **只有散文的 guard** — 沒有負向測試就是安慰劑。
- **掛載延後** — 「之後再掛」正是上一個檢查怎麼死的。

## 出處

check script 家族與背後的哲學——每支腳本對應一次真實事故、header 註解就是它的墓誌銘——蠶食自 [garrytan/gbrain](https://github.com/garrytan/gbrain)（MIT）。
