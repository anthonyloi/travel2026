# 行程地圖格式與更新指南（MAP_GUIDE）

本文件說明 `images/maps/*.jpg` 的規格、渲染腳本資料格式，以及日後新增或修改景點／路線時的更新步驟。

---

## 1. 地圖輸出規格與版面結構

所有行程地圖均由 PowerShell + System.Drawing（GDI+）渲染為高解析度 JPG，統一輸出至 `images/maps/`：

| 項目 | 規格 |
| :--- | :--- |
| 圖片尺寸 | `2600 × 1620` px（JPEG，Quality `92`） |
| 頂部標題欄 | `2600 × 140` px（含 Day 標題、副標題、右側膠囊標籤 `tag`） |
| 左側地圖畫布 | `1900 × 1480` px（貼齊 `y = 140..1620`） |
| 右側時間軸側欄 | `700 × 1480` px（含「當日順序與交通動線」步驟列表、圖例與提示） |
| 底圖圖磚來源 | 日本國土地理院淡色地圖（GSI Japan Pale）<br>`https://cyberjapandata.gsi.go.jp/xyz/pale/{z}/{x}/{y}.png` |
| 圖磚快取位置 | `tiles_gsi/{z}_{x}_{y}.png`（位於工作階段 scratch 目錄） |

### 現有 7 張地圖與縮放層級（Zoom）

| 檔案名稱 | 涵蓋範圍 | Zoom (`z`) |
| :--- | :--- | :---: |
| `day1_1221_hakata.jpg` | 博多站區（酒店 → 博多站周邊 → ν高達方向） | `17` |
| `day2_1222_klook_route.jpg` | Klook 一日遊全景（博多 → 太宰府 → 湯布院 → 別府 → 博多） | `11` |
| `day2_1222_dazaifu_yufuin.jpg` | 太宰府／湯布院局部動線 | `16` |
| `day3_1223_kushida_tenjin.jpg` | 櫛田神社 → 川端 → 天神 → 一蘭午餐雙選 | `16` |
| `day4_1224_daimyo_ohori_tower.jpg` | 大濠公園 → 科學館／市博物館 → 福岡塔 → 天神晚餐 | `16` |
| `day5_1225_canal_airport.jpg` | 博多運河城 → 博多站 → 福岡機場 | `16` |
| `appendix_hotel_food_map.jpg` | 酒店（渡辺通／春吉／藥院／天神南）早餐與宵夜 14 店全覽 | `17` |

---

## 2. 地圖資料格式（`render_maps_uhd.ps1`）

每張地圖在渲染腳本 `render_maps_uhd.ps1` 中以一個 PowerShell Hashtable 定義，包含以下欄位：

### 基本設定

```powershell
$day1 = @{
  out   = "c:\Users\user\Documents\travel\images\maps\day1_1221_hakata.jpg"
  title = "DAY 1 | 12月21日（週一）博多站區位置與動線圖"
  sub   = "下榻酒店 → 筑紫口認路 → 博多口逛街・光之街 → LaLaport ν高達夜間秀 → 博多晚餐"
  tag   = "七隈線 5 分鐘直達"
  tip   = "提示：1→2→3→4 集中博多站 250m 內；6:00 PM 搭 JR 普通至竹下(3分)或的士 10 分赴 ν高達(9PM 熄燈)。"
  z     = 17
  latMin = 33.5818; latMax = 33.5956
  lonMin = 130.4020; lonMax = 130.4255
  points = @( ... )
  routes = @( ... )
  steps  = @( ... )
}
```

### `points`（地圖標記點）

每個標記點支援以下屬性：

| 欄位 | 說明 |
| :--- | :--- |
| `code` | 圓點內顯示的短字（如 `"H"`, `"1"`, `"餐"`, `"K1"`, `"早1"`） |
| `kind` | 決定圓點與標籤邊框顏色（見下表） |
| `lat`, `lon` | WGS84 經緯度座標 |
| `label` | 地圖上顯示的文字膠囊標籤 |
| `dx`, `dy` | 標籤相對於圓點的初始像素偏移量（正右負左、正下負上）；腳本內建自動避讓演算法，但設定合適的初始 `dx`/`dy` 可讓排版更整齊 |

**`kind` 顏色對照：**
- `"hotel"`：琥珀金 `#B45309`
- `"spot"`：深紅 `#9E2A2B`
- `"food"` / `"airport"`：松綠 `#1D5C4B`
- `"klook"`：亮橘 `#EA580C`
- `"warn"`：灰藍 `#646E7A`

### `routes`（路線與交通標籤）

每條路線支援以下屬性：

| 欄位 | 說明 |
| :--- | :--- |
| `lat1`, `lon1` | 起點經緯度 |
| `lat2`, `lon2` | 終點經緯度 |
| `mode` | `"walk"`（深紅實線＋箭頭）、`"transit"`（松綠虛線＋箭頭）、`"klook"`（亮橘實線＋箭頭） |
| `label` | 路線中段膠囊標籤（選填，如 `"JR竹下3分/的士10分"`） |
| `ldx`, `ldy` | 標籤相對於路線中點的像素偏移（選填） |

### `steps`（右側時間軸卡片）

每個步驟對應右側欄一張項目：

```powershell
@{ badge="5"; kind="spot"; time="6:00 PM – 7:15 PM"; title="ららぽーと福岡 實物大ν高達"; desc="JR 1 站至竹下(3分)或的士 10 分，趕看 7:00 PM 燈光投影秀" }
```

---

## 3. 地圖更新與重新產生流程

日後修改行程或新增地點時，請依以下步驟更新：

1. **取得正確經緯度與更新設定**
   - 確認新地點的 `lat`、`lon`。
   - 若新地點位於原有 `latMin..latMax` / `lonMin..lonMax` 範圍外：
     - 若距離較遠（如 Day 1 的 LaLaport 距離博多站約 3.5 km），建議保留原本 `z=17` 街區細節，在邊界方向放置「往東南／方向指標點」並畫出接駁路線，避免縮放拉遠導致站區點位重疊。
     - 若需擴大經緯度邊界，需先補下載新範圍的 GSI Pale 圖磚 PNG 至 `tiles_gsi/{z}_{x}_{y}.png`（否則地圖邊緣會出現空白格）。
   - 在 `render_maps_uhd.ps1` 對應的 `$dayX` 區塊新增或修改 `points`、`routes`、`steps` 與 `sub`/`tip`。

2. **執行渲染腳本**
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File render_maps_uhd.ps1
   ```
   執行結束後檢查輸出 JPG 檔案時間與大小。

3. **視覺檢查防重疊**
   - 開啟產生的 `images/maps/<map>.jpg`，確認新圓點、膠囊標籤與路線文字沒有與其他標籤或側欄重疊。
   - 若有遮擋，微調該點的 `dx`/`dy` 或路線的 `ldx`/`ldy` 後重新執行腳本。

4. **同步網頁與推送 GitHub**
   - 若該天文字行程或時間軸亦有變動，同步更新 `2026_12_21_25.html` 並複製為 `index.html`：
     ```powershell
     Copy-Item 2026_12_21_25.html index.html -Force
     ```
   - 提交並推送至 `origin/main`（GitHub Pages 會自動部署最新地圖）：
     ```powershell
     git add images/maps/<map>.jpg MAP_GUIDE.md
     git commit -m "Update map and documentation"
     git push
     ```
