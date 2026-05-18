# 路徑規劃視覺化 (產出GIF) [**English**](README.md) | [**繁體中文**](README_zh-TW.md)

本專案以 Python 實作路徑規劃模擬，在同一張隨機生成的地圖上同時執行 **A\*** 與 **BFS** 演算法，逐步動畫化搜尋過程並輸出為 **GIF**。設計目標是讓演算法的內部邏輯可視化、可比較。

## 專案特色

* **雙演算法對比** ： A\* 與 BFS 在相同障礙物地圖上執行，探索行為可直接比較。
* **逐步 GIF 輸出** ： 每個被探索的節點都會被捕捉成一幀；最終路徑在結尾停留 3 秒。
* **Terminal Emoji 動畫** ： 存幀的同時在終端機即時印出 🟦 / 🟨 疊加畫面。
* **自動截圖** ： 自動儲存三張代表性畫面（初始 / 探索中 / 最終路徑）至 `outputs/screenshots/`。
* **隨機障礙物生成** ： 每次執行都會產生新地圖；無路可走的情況會被妥善處理。
* **模組化架構** ： grid、planner、visualizer、gif_generator 完全分離。

## GIF 畫面展示

<table>
  <tr>
    <td align="center">
      <img src="outputs/result_astar.gif" width="300"/>
      <br>A* 路徑規劃
    </td>
    <td align="center">
      <img src="outputs/result_bfs.gif" width="300"/>
      <br>BFS 路徑規劃
    </td>
  </tr>
</table>

---

## 開始使用

### 環境需求

* Python 3.8+

### 安裝依賴

```bash
pip install numpy matplotlib imageio
```

### 執行

```bash
python main.py
```

GIF 將儲存至 `outputs/result_astar.gif` 與 `outputs/result_bfs.gif`。

---

## 檔案架構

```
project/
│
├── main.py              
├── grid.py              
├── planner.py           
├── visualizer.py        
├── gif_generator.py     
│
└── outputs/
    ├── frames_A*/          
    ├── frames_BFS/         
    ├── result_astar.gif
    ├── result_bfs.gif
    └── screenshots/
        ├── astar/
        │   ├── 01_initial.png
        │   ├── 02_exploring.png
        │   └── 03_final.png
        └── bfs/
            ├── 01_initial.png
            ├── 02_exploring.png
            └── 03_final.png
```

## 各檔案功能

| 檔案 | 功能 |
|------|------|
| grid.py | 定義 `Grid` class，管理格子狀態（free、obstacle、start、goal），提供鄰居查詢給 planner 使用 |
| planner.py | 實作 `astar()` 與 `bfs()`，兩者皆回傳 `explored_order` 與 `final_path` |
| visualizer.py | 兩種輸出：① Terminal emoji 列印 ② matplotlib frame renderer，將每步存為 PNG |
| gif_generator.py | 將 PNG frames 合成 GIF；自動挑出 3 張截圖 |
| main.py | 入口，初始化地圖、執行兩個演算法、動畫化、觸發 GIF 輸出 |

## 資料流

```
main.py
  ↓ 初始化
grid.py  →  Grid 物件（隨機障礙物）
  ↓ 輸入
planner.py  →  explored_order, final_path（A* 與 BFS 各一份）
  ↓ 輸入
visualizer.py  →  逐步 render frame PNG  +  印 emoji
  ↓ 每幀 PNG
gif_generator.py  →  result_astar.gif / result_bfs.gif  +  3 張截圖
```

---

## 設計思路

### BFS vs A\* 差異

| | BFS | A\* |
|---|---|---|
| 資料結構 | Queue（FIFO） | Priority Queue（按 f 值排序） |
| 探索模式 | 一層一層向外擴散 | 集中朝 goal 方向推進 |
| 最短路徑保證 | ✓ | ✓（admissible heuristic 下） |
| 探索節點數 | 多（盲目） | 少（有方向性） |

兩個演算法在無權重格子上都保證最短路徑，差異在效率。A\* 使用 `f(n) = g(n) + h(n)`，其中 `h` 為 Manhattan distance heuristic，讓靠近 goal 的節點優先被展開。BFS 沒有此引導，向四周等距擴散。

### A\* 可改點

| 參數 | 位置 | 效果 |
|------|------|------|
| Heuristic 函式 `h(n)` | `planner.py · _manhattan()` | 控制搜尋的方向性；可換成 Euclidean 或加權 Manhattan 改變探索形狀 |
| 邊成本 `g(n)` | `planner.py · tentative_g` | 目前為均一成本（每步 1）；可改為加權格子支援 |
---

## 注意事項

* 每次執行都會產生**全新隨機地圖**，極少數情況下無路可走，屬正常行為，重新執行即可。
* 若要重現特定地圖，可在 `main.py` 的 `Grid(...)` 加上 `seed=<整數>`。
* 程式回報的路徑長度包含起點與終點，實際移動步數為 `len(path) - 1`。

---

## 致謝

本專案由 [AdevLog](https://github.com/AdevLog) 開發，文件撰寫與程式碼建議由 ChatGPT、Claude 提供協助。

## 授權條款

此專案採用 MIT 授權條款。詳情請參閱 LICENSE 檔案。