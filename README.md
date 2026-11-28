# 互動式 3D 模型展示檢視器

單檔 HTML 的 3D 模型檢視器（Google `<model-viewer>` + Three.js），可 360° 旋轉、縮放、線框、換背景主題，並可載入自己的 `.glb` / `.gltf`。

## 線上直接玩
https://sulapon.github.io/3d-model-viewer/

## 功能
- 拖曳 360° 旋轉、滾輪縮放、右鍵平移
- 載入本機 `.glb` / `.gltf`（點右上資料夾圖示或直接把檔案拖進畫面）
- 自動旋轉開關、放大 / 縮小 / 重設視角
- 線框模式（網格）切換
- 四種背景主題：深邃夜空 / 中性攝影棚 / 幻彩暮光 / 純粹極黑
- 全畫面模式
- 內建示範模型：太空人（線上）與即時生成的幾何雕塑（Three.js 離線備援）

## 手機 App
`3D模型檢視器_v1.0.apk`：Android 8.0+，內建同一份頁面（WebView 離線載入），支援全螢幕與本機檔案選取。

## 使用
直接用瀏覽器開 `index.html`，或放到任何靜態網站空間即可。首次載入需要網路（CDN：Tailwind、model-viewer、three.js）。
