# 資料結構遊戲場

把每一個資料結構做成可以一步一步走、還能自己猜下一步的互動教材。
純 HTML / CSS / JavaScript，**沒有任何相依套件，離線可用**。

## 怎麼用

雙擊 `index.html` 即可。所有連結都是相對路徑，整個資料夾複製到隨身碟、
或直接上傳到任何靜態網站空間（GitHub Pages、Netlify、Cloudflare Pages）都能跑。

> 上傳前建議把外層資料夾改成英文名（例如 `ds-games`），
> 中文資料夾名在網址上會變成一長串編碼。裡面的檔名已經都是英文。

## 檔案結構

```
資料結構/
├─ index.html                      課程地圖（首頁，連到所有遊戲）
├─ assets/
│  └─ site.css                     全站設計系統 ← 改配色、改共用元件都在這裡
├─ games/
│  ├─ _template.html               新遊戲的空白模板（含四段架構與註解）
│  ├─ 01-bracket-matching.html     括號堆疊闖關
│  ├─ 02-expression-calculator.html 運算式計算機（中序→後序→求值）
│  ├─ 03-monotonic-stack.html      單調堆疊（柱狀圖最大矩形 / 每日溫度）
│  ├─ 04-call-stack.html           呼叫堆疊（階乘 / 費氏 / 河內塔）
│  ├─ 05-hanoi.html                河內塔（可互動 + 遞迴自動示範）
│  ├─ 06-josephus.html             約瑟夫問題
│  ├─ 07-bfs-maze.html             迷宮 BFS 對 DFS
│  ├─ 08-flood-fill.html           油漆桶填充（Flood Fill）
│  ├─ 09-circular-queue.html       環形佇列排隊
│  ├─ 10-linked-list.html          鏈結串列接龍
│  ├─ 11-bst.html                  二元搜尋樹種樹
│  ├─ 12-tree-traversal.html       走訪路線猜謎
│  ├─ 13-heap.html                 堆積上浮下沉
│  ├─ 14-sorting-arena.html        排序競技場
│  ├─ 15-binary-search.html        二分搜尋猜數字
│  ├─ 16-hash-table.html           雜湊表大碰撞
│  ├─ 17-dijkstra.html             最短路徑派遣（Dijkstra）
│  ├─ 18-queue-basics.html         佇列排隊入門（push / front / pop / size / empty，佇列第一關）
│  ├─ 19-queue-console.html        海大餐廳排隊系統（排隊編號、姓名、電話：登記、叫號、看下一位、名單、查順位）
│  ├─ 20-heapsort.html             堆積排序（原地 heap sort：建堆＋分界線左移，接在 13 堆積之後）
│  ├─ 21-graph-basics.html         圖的基本概念（圖單元第 1 步：術語、鄰接矩陣 vs 鄰接串列）
│  ├─ 22-graph-traversal.html      圖的走訪 DFS／BFS（圖單元第 2 步：visited、連通元件）
│  ├─ 23-topological-sort.html     拓撲排序（圖單元第 3 步：DAG、入度、Kahn 演算法）
│  ├─ 24-mst.html                  最小生成樹（圖單元第 4 步：Kruskal＋併查集、Prim；第 5 步是 17 Dijkstra）
│  ├─ 25-rag.html                  RAG 校園問答（向量、餘弦相似度、最小堆積取前 k 名、提示詞）
│  └─ 26-vector-similarity.html    向量相似度搜尋（內積／歐氏距離／餘弦、正規化、最大堆積取距離前 k 小、IVF 分群索引與召回率）
└─ README.md
```

## 每一頁的固定架構

所有教學頁一律四段，順序不變（13 關之後再加一段 **00**，放在最前面）：

| 段 | 標題 | 內容 |
|---|---|---|
| **00** | 先搞懂定義 | 寫給完全沒學過程式的人：一句話定義 → 名詞卡（中文、英文、白話、比喻，照依賴順序排）→ 對／錯圖例 → 容易搞混的東西 → 可點開看答案的自我檢查。共用樣式在 `site.css` 的「00 先搞懂定義」段，範例看 `13-heap.html` |
| **01** | 怎麼玩・你會學到什麼 | 左欄操作方式，右欄這一關要建立的觀念清單 |
| **02** | 開始玩 | 遊戲本體：逐步演示，多數關卡還有闖關／自由操作模式。遊戲正下方是**全寬的「演算法（C++）」面板**：真正的 C/C++ 程式逐行列出，玩到哪一步就高亮哪一行，高亮行下方同步顯示「這一行在做什麼」的白話說明（寫給完全沒學過程式的讀者），再往下是預設展開的整份程式逐行白話說明清單（`CODE` 配 `CODE_DOC` 陣列） |
| **03** | 這個功能是怎麼做到的 | 問題定義 → 破除錯誤直覺 → 關鍵觀察 → 演算法 → 邊界情況 → 手算表 → 複雜度 → 常見誤解 |
| **04** | 程式架構與說明 | 設計決定 → 模組分工 → 資料流圖 → 核心資料 → 怎麼改 → **給 AI 的 Prompt**。只講流程與架構，不逐行拆解 |

## 新增一個遊戲

1. 複製 `games/_template.html` → `games/09-你的遊戲.html`
2. 照著檔案裡的註解，把四段填滿（模板已標好每一塊該寫什麼）
3. 在 `index.html` 找到對應的卡片，把 `<div class="card is-soon">`
   改成 `<a class="card is-live" href="games/09-你的遊戲.html">`
   （結束標籤 `</div>` 也要改成 `</a>`），並加上一行 `<span class="go">開始玩 →</span>`

首頁的「已完成 / 規劃中」數字會自動重算，不用手動改。

## 程式寫法的共同約定

每個遊戲的 JavaScript 都照同一個骨架，換一個遊戲也不用重新學：

```
1. 常數     LEVELS / PRESETS（關卡）、CODE（C/C++ 程式逐行）、CODE_DOC（逐行白話說明，零基礎可讀）
2. 狀態     全站唯一一份狀態物件或一組模組層變數
3. 資料層   buildSteps(input) → 一次算完整個過程，回傳步驟陣列
4. 畫面層   paintXxx() / renderXxx()：只讀目前那一步，畫自己那一塊
5. render() 把所有畫面函式叫過一遍
6. 導覽     goto_() / next() / prev() / startPlay()
7. 闖關     renderQuiz() / answerQuiz()
8. 載入     loadLevel() / setMode()
9. 事件綁定（全部用 addEventListener，HTML 裡沒有 onclick）
10. 啟動
```

### 兩種播放架構，各有適用場合

| 架構 | 用在哪些關 | 優點 | 代價 |
|---|---|---|---|
| **先算完，再播放**<br>`buildSteps()` 產生步驟陣列 | 01、02、03、04 | 前進後退只是陣列索引加減一；畫面函式是純函式 | 每步存快照，記憶體高 |
| **邊算邊播**<br>直接改動狀態再重畫 | 05、06、07、08 | 程式短、跟真實實作長得一樣 | 不能倒退，只能重來 |

需要學生反覆倒帶的關卡用前者，參數可調、重跑便宜的關卡用後者。
每一頁的第 04 段都會誠實說明自己用的是哪一種、為什麼。

## 教材程式語言

頁面上給學生看的演算法程式一律用 **C/C++（STL）** 呈現 ——
`std::stack`、`std::queue`、`std::deque`，給 AI 的 Prompt 也是要求 C++ 實作。
逐步高亮的演算法面板（`CODE` 陣列）也是 C/C++，不用虛擬碼；
每一行配一句 `CODE_DOC` 白話說明，術語（push、pop、迴圈、return…）當場解釋，
零基礎的讀者也能跟著走。
遊戲互動本身是 JavaScript；「演算法」和「畫面包裝」的分界在每頁第 04 段有說明。

## 改外觀

所有顏色、字體、間距、共用元件都在 `assets/site.css`。
改一次，首頁和所有遊戲頁同時更新。深色模式已經跟著系統設定處理好了。

各遊戲頁的 `<style>` 只放「這一關獨有的視覺」——
圓圈、迷宮格、柱狀圖、塔柱、字元帶之類的東西。
