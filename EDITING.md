# 這個 repo 點樣改（人同 AI 都適用）

頁面內容有兩個寫入者：

| 寫入者 | 改邊個檔案 | 何時生效 |
|---|---|---|
| Hermes（本機 `build.py`） | `~/projects/sapporo-plan/build.py` → 生成 HTML → `./publish-gh.sh` | push 之後 |
| Muse／手改 | **只改本 repo 的 `index.html`（或 `card.html`）** | push 之後即生效 |

## 一定要守的規則

1. **Muse／手改只可以改 `index.html` 的內文**（加段落、改時間、改價錢、改表格某格），
   不要整份檔案重寫、不要刪掉 `<style>`／`<script>` 區塊、不要動 `id='theme-btn'` 那個按鈕。
2. 改完要 `git commit && git push`；GitHub Pages 會在 1 分鐘內更新。
3. 本機 Hermes 的 `./publish-gh.sh` 會先比對「線上檔案」與「`build.py` 生成結果」：
   唔一致就**中止**，唔會覆蓋。所以要覆蓋就要明確 `./publish-gh.sh --force`。
4. 想把線上（Muse 改過）的版本拉返本地睇／做預覽：`./sync-live.sh`。
5. 想知道線上多咗邊幾段（準備搬回 `build.py`）：`python3 tools/live-diff.py`。

## 為何要咁做

`build.py` 同 `index.html` 係兩種格式：`build.py` 用結構化資料（DAYS／SLOTS／COST…）生成
整頁，直接改 HTML 的段落下次重 build 就會消失。所以任何「只存在於 HTML」的新內容，
都要用 `live-diff.py` 搵出嚟，補入 `build.py` 對應的常數，才算真正落地。
