# 《核心文法攻略》內部員工訓練測驗網站

單頁互動測驗網站，涵蓋課程訴求、時數、四大學習階段、課程特色與師資背景，共 10 題單選題，作答後即時顯示解析，最後提供成績與逐題檢討。

純 HTML／CSS／JavaScript 打造，不需要任何建置工具或後端，可直接以 GitHub Pages 免費部署。

## 檔案結構

```
quiz-site/
├── index.html   # 測驗網站本體（含樣式與邏輯）
└── README.md    # 本說明文件
```

## 部署到 GitHub Pages（步驟）

1. **建立 GitHub Repository**
   - 登入 GitHub → 右上角「+」→「New repository」
   - Repository name 例如：`grammar-course-quiz`
   - 選擇 Public（GitHub Pages 免費方案需要 Public repo，或使用 GitHub Enterprise/Pro 的 Private Pages）
   - 建立完成

2. **上傳檔案**
   - 方式 A（網頁介面，最簡單）：
     進入剛建立的 repository → 點「Add file」→「Upload files」→ 將 `index.html`（與 `README.md`，若要一併上傳）拖曳上傳 → 按「Commit changes」
   - 方式 B（使用 Git 指令）：
     ```bash
     git init
     git add index.html README.md
     git commit -m "新增核心文法攻略內訓測驗網站"
     git branch -M main
     git remote add origin https://github.com/<你的帳號>/grammar-course-quiz.git
     git push -u origin main
     ```

3. **開啟 GitHub Pages**
   - 進入 repository →「Settings」→ 左側選單「Pages」
   - 「Build and deployment」→「Source」選擇 **Deploy from a branch**
   - 「Branch」選擇 `main`，資料夾選擇 `/ (root)` → 按「Save」

4. **取得網址**
   - 儲存後等待約 1 分鐘，頁面上方會顯示網址，格式為：
     ```
     https://<你的帳號>.github.io/grammar-course-quiz/
     ```
   - 開啟即可看到測驗網站，之後每次更新 `index.html` 並 push，網站會自動更新（約 1 分鐘內生效）。

## 之後想修改題目怎麼辦？

所有題目資料集中放在 `index.html` 檔案中 `const QUESTIONS = [...]` 這個陣列裡，每一題的格式如下：

```js
{
  q: "題目文字",
  options: ["選項A文字", "選項B文字", "選項C文字"],
  answer: 1,          // 正確答案的索引（0 = A，1 = B，2 = C）
  explain: "作答後顯示的解析文字"
}
```

只要編輯這個陣列（新增、刪除、修改題目），存檔後重新上傳／push 到 GitHub，網站內容就會同步更新。

## 附註

- 網站為純前端、無資料庫，作答結果不會被記錄或上傳，適合單機／內部教育訓練情境使用。
- 若未來需要記錄員工作答結果（例如統計正確率、匯出成績），需要額外接後端或第三方表單服務（如 Google Sheet API），屬於後續擴充項目，非本版本範圍。
