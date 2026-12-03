# Geo Hybrids

以真實地圖為舞台的蒐集遊戲原型：**探索 → 採集 DNA → 捕捉 → 融合 → 對戰**。
概念靈感來自「地圖式 AR 蒐集遊戲」這個類型，但**所有生物、名稱與玩法皆為原創**，未使用任何第三方 IP（如寶可夢、侏儸紀）的素材。

## 功能

- 定位或「模擬移動」（勾選後點地圖即可瞬移，方便桌機測試）
- 附近生成生物，60 公尺內才能遭遇
- 採集 DNA、時機式投球捕捉
- 收藏與升級（消耗 DNA）
- 融合：兩隻親代 + 20 DNA → 雜交種
- 回合制對戰（爪 > 翼 > 殼 > 爪）
- 進度存於瀏覽器 `localStorage`

## 執行

純靜態網站，沒有建置步驟。

```bash
# 本機預覽（定位功能需要 localhost 或 https）
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

## 部署到 GitHub Pages

1. 把 `index.html`、`README.md` 放到 repo 根目錄並 push
2. Settings → Pages → Source 選 `main` / `(root)`
3. 數分鐘後即可在 `https://<帳號>.github.io/<repo>/` 開啟

## 專案結構

```
index.html   # 全部程式碼（資料表 SP、存檔、地圖、遭遇、融合、對戰）
README.md
```

## 後續規劃

- [ ] 多人：聯盟、交換、玩家對戰（需後端）
- [ ] 更多生物與稀有度、閃光個體
- [ ] 真實 AR（WebXR）
- [ ] 把 `index.html` 拆成 `src/` 模組並加入測試

## 授權與素材

程式碼採 MIT。地圖圖資 © OpenStreetMap contributors。
請勿在此專案中加入未經授權的商標、角色或美術素材。
