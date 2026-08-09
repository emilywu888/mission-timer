# 任務計時器 — 專案規範

單頁太空主題番茄鐘。整個專案就是一個 `index.html`,HTML、CSS、JS 全在裡面,無建置流程。

**每次進入這個專案都必須遵守本文件的規範。**

---

## 一、硬性規範

以下四條為專案底線,任何改動都不得違反:

1. **深色星空背景,主色只用在當下要強調的那一個元素。**
   同一時間只有一個元素該吃主色,其餘維持灰階或低透明度白。要強調別的東西時,先把原本的主色收掉。

2. **星球與火箭一律用 canvas 或 CSS 畫,不得引用外部圖片。**
   不使用 `<img>`、`background-image: url()`、CDN、字型圖示、外部 SVG 檔。所有視覺一律 inline SVG 或 canvas 繪製。

3. **按鈕文案使用航太語彙**:發射、待機、返航、補給。
   新增按鈕請從這組詞彙延伸,不要出現「開始 / 暫停 / 重設」這類通用字眼。

4. **倒數的分鐘數要放在最上面當設定,不要散在程式碼裡。**
   時長與門檻值集中成具名常數放在 script 開頭,不得在邏輯中出現魔術數字。

---

## 二、架構

- **單檔、零建置、零外部資源。** 唯一對外請求是 Open-Meteo 日出日落 API(免金鑰)。
- JS 全部包在一個 IIFE 內,開頭 `"use strict"`。
- 子功能各自再包一層具名 IIFE(如 `buildTicks`、`initSunInfo`),彼此不互相依賴。
- 分段使用橫幅註解:

```js
/* ===========================================================
 * Timer
 * =========================================================== */
```

目前分為四段:Timer、Planet themes、Background、Sunrise / sunset。

---

## 三、狀態管理(最重要的一條)

**所有視覺狀態一律由 `render()` 從資料推導,事件處理器只改資料、不碰畫面。**

```js
btnStandby → standby() → stopInterval(); render();
```

警戒狀態、進度條寬度、火箭位置、刻度亮燈全部在 `render()` 內計算:

```js
var isAlert = remaining > 0 && remaining <= ALERT_AT;
clockEl.classList.toggle('alert', isAlert);
```

這個模式的好處是暫停時狀態自然保留、歸零時自然解除,不必寫任何清除邏輯。

> 新增狀態時沿用此模式。**不要在事件處理器裡直接操作 class 或樣式。**

---

## 四、決定論繪圖(硬性)

**繪圖程式碼中不得出現 `Math.random()`。** 重繪或縮放視窗時畫面不能跳動。

所有隨機感一律來自固定種子:

| 用途 | 來源 |
|---|---|
| 星星座標 | `mulberry32(1337)` |
| 城市燈光分佈 | `hash01(i)`,由點索引推導 |
| 大陸輪廓 | `terrainValue()`,三個正弦波疊加 |
| 網絡節點 | 寫死的經緯度陣列 `NETWORK_NODES` |

新增視覺元素時請照此辦理。

---

## 五、CSS 慣例

### 主題變數

主色透過 CSS 變數傳遞,定義在 `:root`,切換星球時由 JS 用 `setProperty` 覆寫在 `#card` 上:

```css
--accent        /* 主色 */
--accent-dark   /* 漸層下緣 */
--accent-soft   /* 光暈 0.45 */
--accent-dim    /* 淡化 0.18 */
```

要跟著星球變色的元素一律用 `var(--accent*)`,**不寫死顏色**。

### 其他約定

- **狀態一律用 class 切換**:`.active`、`.lit`、`.alert`、`.offline`、`.primary`
- **流體尺寸用 `clamp()` 配 vw/vh**:`clamp(46px, 9vw, 96px)`
- **膠囊形狀一律 `border-radius:999px`**
- **層次靠白色低透明度堆疊**:0.5 / 0.42 / 0.32 / 0.26 / 0.14
- **數字元素用等寬字 + `font-variant-numeric:tabular-nums`**,避免逐秒跳動
- **小字標籤加字距**:按鈕 0.12em、日出日落 0.18em、啟程抵達 0.22em
- 過渡時間 0.15s–0.4s,一律 `ease`
- `z-index`:canvas 為 0,內容為 3
- 支援 `prefers-reduced-motion`,關閉動畫但保留顏色狀態

### transform 分層規則

`.rocket` 自己的 `transform` 負責定位(translate + rotate),**動畫必須掛在內層 `<svg>`**:

```css
.rocket.alert svg{
  transform-origin:50% 50%;
  animation:miffyPulse 0.85s ease-in-out infinite;
}
```

兩者放同一層會互相覆蓋,火箭會跑位。

---

## 六、JS 慣例

- 全用 `var`,不用 `let` / `const`
- 用 `function(){}`,不用箭頭函式(ES5 風格,全檔一致)
- 常數用 `UPPER_SNAKE`,置於各段落開頭:`DURATION`、`ALERT_AT`、`TICK_COUNT`、`STAR_COUNT`、`LAT_STEPS`、`LAND_THRESHOLD`
- 註解語言:canvas 數學內部用英文,功能邏輯用中文
- **會失敗的東西一律降級,不讓畫面壞掉。** 參考 `initSunInfo` 的完整防護:
  - `try/catch` 包住整段
  - feature detection(`typeof fetch !== 'function'`)
  - HTTP 狀態碼檢查
  - 回傳格式檢查
  - `AbortController` 逾時中斷
  - 失敗時顯示可讀的降級文字(「離線」),絕不留在載入中

---

## 七、Canvas 慣例

- DPR 上限鎖 2:`Math.min(window.devicePixelRatio || 1, 2)`
- `resize()` 設完 transform 才呼叫 `draw()`
- 用 `ResizeObserver` 監聽 `#card`,不用 window resize 事件
- 光暈用 `globalCompositeOperation = 'lighter'`,包在 `save()` / `restore()` 之間
- 顏色用字串拼接組出 `'rgb(...)'`

---

## 八、命名與文案

- CSS class 用 kebab-case,JS 變數用 camelCase
- id 命名如 `btn-launch`、`track-fill`、`suninfo`
- UI 文字全中文,按鈕用全形空格排版:`發　射`
- 星球主題由 `data-planet` 屬性驅動

---

## 九、部署流程

| 位置 | 網址 |
|---|---|
| GitHub | https://github.com/emilywu888/mission-timer |
| 線上 | https://mission-timer-six.vercel.app/ |

更新方式:GitHub repo → **Add file** ▾ → **Upload files** → 拖入同名 `index.html` → **Commit changes**。Vercel 偵測到 commit 後自動重新部署,約 30 秒。

> 本機 `.git` 沒有任何 commit,也沒有設定 remote,與 GitHub 上的 repo 無連結。目前流程是手動上傳,不是 git push。

---

## 十、現況落差

以下是撰寫本規範時,程式碼與新增條文之間已知的落差。**尚未修改**,列出供後續決定:

- **第 1 條(主色只用於單一強調元素)**:目前主色同時出現在發射鈕、進度條、已亮刻度、火箭光暈、大氣輝光、網絡連線等多處。要完全符合此條需要重新分配用色。
- **第 4 條(時長集中在最上面)**:`DURATION` 與 `ALERT_AT` 目前位於 Timer 段落開頭(約 283 行),而非 script 最上方的統一設定區。
- **第 3 條的「補給」**:目前只有發射、待機、返航三顆按鈕,尚未使用此詞。
