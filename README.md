# Don't Panic, Just PASS

VR 海事火災應變訓練遊戲（Unity）的遊戲說明與專案架構網頁。

- **課程**：XR 沉浸式互動技術 期末專案
- **系級**：海事資訊科技系 四年甲班
- **作者**：蔡异堤

**網站**：https://iristsai6.github.io/dont-panic-just-pass/

## 遊戲簡介

玩家是剛登船的船員，要找到火源、電源總開關和滅火器架，判斷火災類型，選對滅火器，照 P.A.S.S. 步驟滅火。

| 關卡 | 場景 | 火源 |
| --- | --- | --- |
| 第 1 關：甲板 | `Deck_Level01` | 3 |
| 第 2 關：機艙 | `Engine_Level02` | 4 |

**操作**：Grip 抓取、板機噴射、搖桿移動與轉向。

**P.A.S.S.**：Pull 拔保險梢、Aim 瞄準根部、Squeeze 按住板機、Sweep 左右掃射。

**計分**：每關 100 分起，70 分以上且沒有重大違規才合格。

## 使用工具與技術

| 項目 | 工具或技術 |
| --- | --- |
| 遊戲引擎 | Unity 6（6000.3.25f1） |
| 程式語言 | C# |
| XR 互動 | XR Interaction Toolkit、OpenXR |
| 測試方式 | XR Device Simulator |
| 輸入 | Input System（手把操作） |
| 畫面 | Universal Render Pipeline（URP） |
| 介面文字 | TextMeshPro |
| 特效 | Particle System（火焰、噴射） |
| 網頁 | HTML、CSS、JavaScript，部署於 GitHub Pages |

主要技術：XR Grab 抓取、XR Socket 歸位、粒子碰撞判定、瞬移與連續移動。

## 網頁內容

- 「遊戲說明」與「專案架構」兩個分頁
- 側欄索引
- 章節可折疊（預設收合），標題捲動時固定在上方

## 版本紀錄

### v1.3（2026-12-31）

- 「選對滅火器」新增科普小知識

### v1.2（2026-12-31）

- 網站改為藍、灰、白色調，以橘色為輔色

### v1.1（2026-12-31）

- 加入課程、系級與作者資訊
- 加入使用工具與技術說明

### v1.0（2026-12-31）

- 首次上線
- Hierarchy 依場景區分：Deck_Level01、Engine_Level02
