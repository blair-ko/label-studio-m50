# Label Studio · Kodak M50 開發交接

整理於 2026-12-17。本機基準為 main 的 [ae06413](https://github.com/blair-ko/label-studio-m50/commit/ae0641397b00b9190505711dfa233618e463e275)。使用者已接受目前的實印置中效果，仍有輕微誤差。最近一次修正處理 Safari 圖稿邊緣裁切。接手時先看最新差異，保留這兩項成果。

## 從這裡開始

在 Codex 開啟實際工作目錄 `~/Documents/AI/codex/label-studio-m50`。舊的 `~/Documents/codex` 是符號連結，作為沙盒可寫根目錄可能造成啟動失敗。

```sh
cd ~/Documents/AI/codex/label-studio-m50
git status -sb
git log -3 --oneline
```

- 只測編輯器可執行 `python3 -m http.server 8786 --bind 127.0.0.1 --directory dist`，開啟 [靜態版](http://127.0.0.1:8786/)。
- Mac 實機版可雙擊「開啟 Label Studio.command」。保留終端機視窗，開啟 [本機版](http://127.0.0.1:8785/)。啟動器編譯 Core Bluetooth 工具並啟動 Python 伺服器。允許終端機使用藍牙，讓手機原廠 App 斷線。多台裝置時依 [README](README.md) 指定名稱，勿提交本機設定。
- [線上版](https://blair-ko.github.io/label-studio-m50/) 可用支援 Web Bluetooth 的桌面 Chrome 或 Edge 直接連線。過去 Mac Safari 需透過本機版列印。iPhone、iPad 可編輯及匯出，先檢查 navigator.bluetooth 再判斷能否直連。Bluefy 搭配此機仍待驗證。
- 專案自動儲存在瀏覽器，各網站、連接埠及瀏覽器的資料分開。切換環境前先下載整個專案，匯入會追加標籤。測試建議用獨立瀏覽器設定檔，保留既有作品。

## 改功能時先找哪裡

| 檔案 | 職責與回歸重點 |
| --- | --- |
| [studio.mjs](dist/studio.mjs)、[index.html](dist/index.html)、[studio.css](dist/studio.css) | 編輯事件、縮圖、預覽、連線與列印。物件可拖出紙面，置中時即時提示。保留細虛線選取框、八個縮放點與旋轉控制。 |
| [workspace.mjs](dist/workspace.mjs)、[geometry.mjs](dist/geometry.mjs) | 多標籤資料及幾何運算。驗證新增、複製、切換與舊檔匯入。文字可直接編輯，改字後檢查水平及垂直置中、旋轉中心。 |
| [art.mjs](dist/art.mjs) | SVG、文字輪廓、紙張裁切與點陣化。繁中圓體用 Huninn 和 opentype.js。確認字型載入後再比對預覽。 |
| [assets.mjs](dist/assets.mjs)、[komame-icons.mjs](dist/komame-icons.mjs) | 樣板、形狀與 Komame 單色圖示，12 類各 30 款。測試線寬與樣板安全邊界。重建方式見 README，維持離線使用及舊圖示相容。 |
| [printer.mjs](dist/printer.mjs)、[serve.py](mac/serve.py)、[M50Bridge.m](mac/M50Bridge.m) | 網頁藍牙、Mac HTTP 介面與原生 BLE。改封包或紙長判斷時，對照兩條列印路徑。 |

## 實印校正與已知限制

- **右邊先出紙。** 這是使用者最後更正的方向，早期照片說明曾寫反。曾因水平補償過大導致外框貼邊。目前保留原圖水平位置，已移除左側起印虛線、留白提示與預覽左右微調。前端白邊是否為硬體極限仍未證實。
- 紙長 10–100 mm、高 5–14 mm。以 8 點/mm（約 203 dpi）輸出。30 × 14 mm 對應 240 × 112 點。協議每欄固定 112 位元，實測估計可印高度約 12 mm（96 點）。14 mm 紙上下各留 1 mm，較矮的紙依 printArea 取置中範圍。保留上下虛線，勿將封包欄高改成 96 點。
- 列印預覽使用 `raster(current, printArea(current))`，PNG 匯出使用 `raster(current)`。比較實印時以列印預覽為準。使用者曾確認 8 × 8 mm 測試圖形尺寸正確。
- **Safari 回歸案例**　在 30 × 14 mm 畫布左放粗線湯碗、右放圓角框，再把湯碗拖進框內。兩種位置都應保留完整筆畫。WebKit 曾在 clipPath 引用另一個 clipPath 時裁掉外緣。保留 clipPaperArtwork 的兩個獨立裁切路徑，分別套在巢狀 g 元素上。同步檢查畫布、縮圖和預覽。

## BLE 與省紙定位

1. 廣播名稱前綴為 `Kodak Label_`。實測裝置為 `Kodak Label_AC19`。服務 UUID 為 `e7810a71-73ae-499d-8c15-faa9aef0c3f2`，讀寫通知特徵為 `bef8d6c9-9c21-4c9e-b632-bd58c1009f9f`。
2. 訂閱通知後送 `10 FF 70`。分段累積以直線分隔的狀態字串，等第九欄取得紙長或 Continuous。送印前確認 M50 與 ready。Mac 可用 GET /api/bridge 檢查服務，GET /api/status 查裝置，POST /api/print 會實際列印。
3. bitmapFromImage 逐欄打包，每欄 14 bytes，高度不足時置中。makeJob 依序放入 12 個零位元組、`10 FF F1 02 1D 76 30 00 0E 00`、兩位元組小端序欄數、點陣、`1D 0C 10 FF F1 45`。30 mm 整張共 3390 bytes。
4. 已知紙長時只裁掉超長部分的空白，若含黑點就停止送印。網頁端見 fitRasterToLabel，Mac 端由 M50Bridge.m 檢查並調整封包。未知紙長時用第一張實際圖稿定位，印後找下一個間隙。不要加印前走紙，避免浪費空白標籤。
5. 網頁端辨認完成通知 0xAA。資料寫入成功仍可能未出紙，逾時先確認實物，避免重送。使用者曾確認冷開機後只出一張帶刻線的預切標籤。Continuous 連續紙走紙行為仍待獨立驗證。

## 驗證與發布

目前沒有納入版本控制的自動測試套件。下列檢查不連線、不耗紙。

```sh
for file in dist/*.mjs; do node --check "$file" || exit 1; done
node --input-type=module <<'JS'
import assert from 'node:assert/strict';
import {bitmapFromImage, makeJob} from './dist/printer.mjs';
const data = new Uint8ClampedArray(240 * 112 * 4).fill(255);
data[0] = 0;
const job = makeJob(bitmapFromImage({width:240, height:112, data}));
assert.equal(job.length, 3390);
assert.deepEqual([...job.slice(22,24)], [240,0]);
assert.equal(job[24+13], 1);
assert.deepEqual([...job.slice(-6)], [29,12,16,255,241,69]);
JS
```

再依改動跑上方相關回歸案例。需要實印時先確認本次測試張數，優先用一張有用圖稿，記錄紙張尺寸、出紙方向、四邊留白及有無多吐空白紙。

[GitHub 儲存庫](https://github.com/blair-ko/label-studio-m50) 直接維護 dist 內的原始檔。修改模組後檢查入口與各層 import 的 ?v= 版本，避免瀏覽器混用舊檔。使用者要求發布時，檢查 git diff 和暫存內容，只提交相關檔案。推送 main 會觸發 [Pages 工作流程](.github/workflows/pages.yml)，只部署 dist。到 [Actions](https://github.com/blair-ko/label-studio-m50/actions/workflows/pages.yml) 核對該提交，再檢查線上版實際載入的檔案。Mac 橋接程式需在本機更新。
