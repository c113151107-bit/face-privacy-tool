# 人臉偵測與隱私馬賽克小工具

執行 URL：https://c113151107-bit.github.io/face-privacy-tool/

一個在瀏覽器本機執行的影像處理小程式。使用者上傳圖片後，可以進行人臉偵測、人臉馬賽克、高斯模糊與 Canny 邊緣偵測，並下載處理結果。圖片不會上傳到伺服器。

## 功能

1. **人臉偵測**：使用 Haar 特徵與 OpenCV CascadeClassifier 找出正面人臉並畫框，可調整 `scaleFactor` 與 `minNeighbors`。
2. **人臉馬賽克**：把偵測到的人臉區域像素化，可調整馬賽克格子大小，適合分享照片前保護隱私。
3. **高斯模糊**：對整張圖片做 Gaussian Blur，可調整 kernel 大小。
4. **Canny 邊緣偵測**：顯示圖片邊緣，可調整雙門檻的低門檻值。

## 操作方式

1. 開啟執行 URL，等待 OpenCV.js 載入完成。
2. 點「上傳圖片」選擇自己的圖片，或點「使用範例圖」。
3. 選擇上方功能按鈕，拖動滑桿調整參數，右邊會即時顯示處理後結果。
4. 需要保存結果時，點「下載處理結果」。

## 使用技術

- HTML / CSS / JavaScript
- OpenCV.js（WebAssembly，在瀏覽器執行）
- Haar Cascade 人臉偵測模型：`haarcascade_frontalface_default.xml`
- GitHub Pages 部署

## 檔案結構

```text
face-privacy-tool/
├─ index.html
├─ README.md
└─ assets/
   ├─ haarcascade_frontalface_default.xml
   └─ sample.jpg
```

## 部署到 GitHub Pages

1. 在 GitHub 建立一個 Public repository。
2. 把本資料夾裡的 `index.html`、`README.md`、`assets/` 上傳到 repository 根目錄。注意 `index.html` 必須在最上層。
3. 到 repository 的 Settings → Pages，Source 選 Deploy from a branch，Branch 選 `main`，資料夾選 `/(root)`，按 Save。
4. 等待幾分鐘後，GitHub 會給出 `https://帳號.github.io/repo名/` 的執行 URL。
5. 用無痕視窗打開 URL，確認上傳圖片、四種功能與下載都正常。
6. 把執行 URL 貼回本 README 最上方。

## 參考資料

- 課堂教材：Introduction to Computer Vision using OpenCV（影像取得、色彩空間、模糊、Canny、Haar 人臉偵測）
- OpenCV.js 文件：https://docs.opencv.org/4.x/
- GitHub Pages 文件：https://docs.github.com/zh/pages/getting-started-with-github-pages/creating-a-github-pages-site
