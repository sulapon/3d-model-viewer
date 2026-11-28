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

![預覽](preview.png)

## 內附模型（models/）
| 檔案 | 大小 | 內容 |
|---|---|---|
| 藍髮狐耳少女_貼圖版_120K_20261128_1908.glb | 9.9 MB | 已貼圖版（2 張貼圖） |
| 藍髮狐耳少女_素模版_954K_20261128_1908.glb | 17 MB | 素模版（無貼圖） |

下載後點檢視器右上「載入 .glb / .gltf」圖示（或直接把檔案拖進畫面）即可看。

- 貼圖版：https://github.com/sulapon/3d-model-viewer/raw/master/models/%E8%97%8D%E9%AB%AE%E7%8B%90%E8%80%B3%E5%B0%91%E5%A5%B3_%E8%B2%BC%E5%9C%96%E7%89%88_120K_20261128_1908.glb
- 素模版：https://github.com/sulapon/3d-model-viewer/raw/master/models/%E8%97%8D%E9%AB%AE%E7%8B%90%E8%80%B3%E5%B0%91%E5%A5%B3_%E7%B4%A0%E6%A8%A1%E7%89%88_954K_20261128_1908.glb

## 手機 App
下載：[3DModelViewer_v1.0.apk](https://github.com/sulapon/3d-model-viewer/releases/download/v1.0/3DModelViewer_v1.0.apk)（Android 8.0+）

內建同一份頁面，WebView 直接從 App 內載入，支援真正的全螢幕、本機 `.glb/.gltf` 選取。APK 圖示：立體方塊。

## 使用
直接用瀏覽器開 `index.html`，或放到任何靜態網站空間即可。首次載入需要網路（CDN：Tailwind、model-viewer、three.js）。
