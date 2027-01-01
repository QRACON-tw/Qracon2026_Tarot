# QRACON 2026 量子塔羅

[![CI](https://github.com/QRACON-tw/Qracon2026_Tarot/actions/workflows/ci.yml/badge.svg)](https://github.com/QRACON-tw/Qracon2026_Tarot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Astro 7](https://img.shields.io/badge/Astro-7-orange)](https://astro.build/)

QRACON 2026 學生量子電腦年會（2026-12-13，中央研究院南部院區）的互動網頁。七張塔羅牌對應七種量子態，抽一張，展開成一張量子狀態觀測報告。手機優先。

## 線上網址與狀態

- 量子塔羅：<https://qracon.entangletech.tw/2026/tarot/>
- 主站：<https://qracon.entangletech.tw/2026/>
- 其他 QRACON 網站見[官網 repo 的 README](https://github.com/QRACON-tw/2026#readme)。

活動已於 2026-12-13 結束，網站保留作紀錄。本站全站 `noindex`，主站沒有連到塔羅的入口，只能直接輸入網址進入。

| 項目 | 狀態 |
| --- | --- |
| 網站 | 抽牌頁、牌組頁、七張結果頁、OG 圖 ×9、限動圖 ×7、首頁今日紀錄都已上線 |
| 會前事項 | 物理校稿（K4）、今日塔羅文字（Q11）、IG／LINE WebView 真機驗證，活動前是否完成都沒有在 repo 留下紀錄，接手前請向當年的負責人確認 |
| 暫時頁面 | `public/lab/share-test/`（實機分享測試頁，原訂測完即刪）仍在 repo |

## 功能

- 抽牌：洗牌、翻牌、其餘牌散去、塌縮轉場。沒有 JavaScript 時是七張牌的連結清單。
- 牌組頁與七張單牌結果頁，每張牌有自己的 OG 分享圖。結果頁連到官網的議程與回顧。
- 分享：複製或分享連結，以及預先產生的 1080 × 1920 限動圖。
- 首頁記住這台裝置今天抽到的牌（只存在瀏覽器的 `localStorage`）。
- `prefers-reduced-motion` 與低效能裝置會降級特效（見 `docs/05-fx-plan.md`）。

## 技術

- [Astro](https://astro.build/) 7 靜態輸出，沒有前端框架。
- TypeScript（strict）、原生 CSS。
- 手寫的 WebGL2 漸進增強層（塌縮轉場、散去粒子），沒有 WebGL 或動畫函式庫。
- `sharp`：Astro 影像處理，以及產生分享圖的腳本。

## 快速開始

需要 Node.js 22.12 以上，以及 pnpm 12.30.1（版本寫在 `package.json` 的 `packageManager`）。

```sh
git clone https://github.com/QRACON-tw/Qracon2026_Tarot.git
cd Qracon2026_Tarot
pnpm install
pnpm dev
```

開啟 <http://localhost:4321/2026/tarot/>。

## 指令

| 指令 | 用途 |
| --- | --- |
| `pnpm dev` | 開發伺服器 |
| `pnpm check` | `astro check`，型別檢查 |
| `pnpm build` | 靜態輸出到 `dist/` |
| `pnpm preview` | 預覽建置結果 |
| `pnpm build:og` | 從 `src/data/tarot.ts` 與牌面產生 9 張 1200 × 630 OG 圖到 `public/og/` |
| `pnpm build:story` | 產生七張 1080 × 1920 限動圖到 `public/story/` |

兩個產圖指令都在本機執行，再 commit 產生的 PNG，CI 不跑。牌面、字標或牌的文案有改時需要重跑。

- `build:og`：用 sharp 把 SVG 轉成 PNG，文字使用系統安裝的字型（`Noto Sans CJK TC`／`Noto Sans TC`、`Barlow Condensed`）。缺字型的電腦產出的圖會和現有的不同。
- `build:story`：用無頭 Google Chrome 截圖（找不到時設 `CHROME_PATH`），而且要先跑過 `pnpm build`，因為它讀取 `.astro/fonts` 裡的字型。開發紀錄中只在 macOS 跑過。

## 環境變數

都是選填，沒設就用預設值。

| 變數 | 預設 | 用途 |
| --- | --- | --- |
| `ASTRO_BASE_PATH` | `/2026/tarot` | 網站的子路徑；空字串或 `/` 代表根目錄。`build` 與 `build:story` 會讀 |
| `ASTRO_SITE` | `https://qracon.entangletech.tw` | 網站來源，用於 canonical、sitemap 與限動圖上的網址。`build` 與 `build:story` 會讀 |
| `CHROME_PATH` | 依作業系統尋找 Google Chrome | `build:story` 使用的瀏覽器執行檔 |

建在根目錄：

```sh
# macOS / Linux
ASTRO_BASE_PATH=/ pnpm build
```

Windows 請用 PowerShell 的寫法（Git Bash 會把 `/` 轉成本機路徑）：

```powershell
$env:ASTRO_BASE_PATH = '/'; pnpm build
Remove-Item Env:ASTRO_BASE_PATH
```

## 搜尋引擎收錄

`src/utils/tarot.ts` 的 `TAROT_INDEXABLE` 控制全站是否 `noindex`，以及頁面是否列進 sitemap。目前是 `false`。

## 專案結構

```text
.
├── docs/                文案、計劃、素材需求、檔案地圖與變更紀錄
├── handoff/             不歸網站管的事項
├── public/              網站圖示、OG 圖、限動圖、測試頁
├── scripts/             build-og.mjs、build-story.mjs
├── src/
│   ├── assets/          字標、牌面與牌背插畫
│   ├── components/      按鈕、圖示、SEO、牌面、特效畫布
│   ├── data/            site.ts（活動資訊）、tarot.ts（七張牌文案）
│   ├── layouts/         版型
│   ├── pages/           首頁、牌組頁、結果頁、404、sitemap、robots
│   ├── scripts/         抽牌狀態機、結果頁互動、特效
│   ├── styles/          tokens.css、global.css
│   └── utils/
└── astro.config.mjs
```

每個檔案的用途見 [`docs/SITEMAP.md`](docs/SITEMAP.md)。

## 部署

本 repo 沒有自己的 GitHub Pages。官網 repo [QRACON-tw/2026](https://github.com/QRACON-tw/2026) 的 `.github/workflows/deploy-pages.yml` 會 checkout 本 repo 的 `main`，以 `ASTRO_BASE_PATH=/2026/tarot` 建置，掛到 `dist/tarot/`，和官網、大地遊戲放在同一個 Pages artifact 部署。

該 workflow 設定了三種觸發：官網 repo push 到 `main`、每 15 分鐘排程（比對各 repo 的 revision，有變才部署）、手動 `workflow_dispatch`。不過到 2026-12-23 為止的執行紀錄全部是手動觸發，所以合併到本 repo 的 `main` 之後，請到官網 repo 的 [Actions](https://github.com/QRACON-tw/2026/actions/workflows/deploy-pages.yml) 確認；沒有自動開始就手動執行（Run workflow）。

本 repo 的 CI（`.github/workflows/ci.yml`）在 push 到 `main` 與 PR 時執行 `pnpm check` 與 `pnpm build`，不做部署。

## 文件

| 檔案 | 內容 |
| --- | --- |
| [`docs/01-copy-deck.md`](docs/01-copy-deck.md) | 定稿文案：七張牌、各頁文字、按鈕、錯誤訊息、文案規則 |
| [`docs/02-plan.md`](docs/02-plan.md) | 網站設計與建置計劃：部署、設計系統、互動、範圍、時程、驗收、風險 |
| [`docs/03-open-questions.md`](docs/03-open-questions.md) | 開發期的待決事項，只供查歷史 |
| [`docs/04-asset-requirements.md`](docs/04-asset-requirements.md) | 素材需求與規格，牌面安全區底圖在 [`docs/assets/tarot-card-template.png`](docs/assets/tarot-card-template.png) |
| [`docs/05-fx-plan.md`](docs/05-fx-plan.md) | 視覺特效計畫：WebGL2 漸進增強、分級、看門狗、時間軸、檔案架構 |
| [`docs/SITEMAP.md`](docs/SITEMAP.md) | 路由表與檔案清單 |
| [`docs/LOG.md`](docs/LOG.md) | 文件與程式變更紀錄 |
| [`PRODUCT.md`](PRODUCT.md) | 使用者、目的、定位、硬限制、產品原則 |
| [`handoff/non-website-items.md`](handoff/non-website-items.md) | 原始需求中不歸網站管的事項（獎勵、會場任務、印刷品等） |

原始需求是行銷組的文件〈QUACON量子塔羅〉，僅供參考（有多處物理錯誤與怪異用語），文案已全部改寫進 `docs/01-copy-deck.md`。

下一屆要沿用時，從 `docs/02-plan.md` 看設計與部署方式，文案在 `docs/01-copy-deck.md`。

## 參與貢獻

1. 先開 issue 說明問題或想改的內容。
2. fork 或開分支修改。
3. 送 PR 前執行 `pnpm check` 與 `pnpm build`；畫面有改的話，在手機寬度實際看過。
4. commit 訊息使用 [Conventional Commits](https://www.conventionalcommits.org/)。

送出 PR 代表你同意以 MIT 授權你貢獻的程式碼。不要提交個人資料、金鑰，或沒有取得授權的圖片。

## 授權

除了下表列出的內容與第三方元件，本 repo 的原始碼與文件以 [MIT License](LICENSE) 授權。

| 不在 MIT 範圍內的內容 | 路徑 | 權利與使用方式 |
| --- | --- | --- |
| QRACON 名稱、字標、躍貓與網站圖示 | `src/assets/brand/`、`public/favicon.ico`、`public/favicon-96x96.png`、`public/apple-touch-icon.png` | 保留所有權利。fork 後請換成自己的識別 |
| 牌面與牌背插畫（以影像生成工具製作） | `src/assets/tarot/` | 保留所有權利，使用前請先聯絡主辦 |
| OG 分享圖與限動圖（含字標與牌面，以腳本合成） | `public/og/`、`public/story/` | 保留所有權利，使用前請先聯絡主辦。fork 後請換成自己的識別 |

想使用表中的內容，請先來信取得同意。

第三方元件照原授權：

- Noto Sans TC：[SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/notosanstc/OFL.txt)。不在 repo，建置時由 Astro Fonts API 下載。
- Barlow Condensed：[SIL Open Font License 1.1](https://github.com/google/fonts/blob/main/ofl/barlowcondensed/OFL.txt)。不在 repo，建置時由 Astro Fonts API 下載。

## 致謝與聯絡

- 設計系統（tokens、元件）與工具鏈設定複製自官網 [QRACON-tw/2026](https://github.com/QRACON-tw/2026)，來源與差異記在 `docs/SITEMAP.md`。
- 主辦：[EntangleTech 前瞻量子教育平台](https://entangletech.tw/)
- 聯絡信箱：<sqcs12345@gmail.com>
