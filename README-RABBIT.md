# VIOLENT RABBIT（LiteDash 暴力兔皮膚）— 一鍵雲端編譯說明

這是 LiteDash（GPL-3.0 開源）套上暴力兔像素夕陽皮膚的版本：
App 名稱 VIOLENT RABBIT、兔子圖示、深紫＋粉紅／青綠霓虹配色（日夜模式都有）、
首次開啟自動把兔子桌布設成首頁背景、開場動畫也會出現兔子圖。

你不需要在自己電腦上編譯。做法是：把程式碼放到 GitHub（免費），
按一下按鈕，GitHub 的雲端機器幫你編好 APK，你再下載下來用 USB 裝進車機。
全程只用瀏覽器，不用裝任何軟體，不用付費，不需要任何金鑰或 secret。

---

## 路線 A（推薦）：Fork 原專案 ＋ 上傳差異檔（只要傳 23 個檔案）

整包原始碼有 1,400 多個檔案，GitHub 網頁一次最多上傳 100 個檔案，整包拖不上去。
所以推薦這條：先 Fork（複製）原作者的專案到你的帳號，再把我們改過的 23 個檔案覆蓋上去。

### 第 1 步：註冊 GitHub（已有帳號就跳過）

1. 開 https://github.com ，按右上角 **Sign up**。
2. 用 email 註冊、設密碼、取一個使用者名稱，照畫面驗證完就好。免費方案就夠。

### 第 2 步：Fork LiteDash

1. 登入後開原專案：https://github.com/IrvingGuerra/litedash
2. 按右上角的 **Fork** 按鈕 → **Create fork**（其他欄位不用改）。
3. 幾秒後你會進到自己帳號下的 `litedash` 專案頁面。

### 第 3 步：上傳差異檔覆蓋

1. 把 `violent-rabbit-diff.zip` 在電腦上解壓縮，裡面有 `app`、`core`、`.github` 三個資料夾和這份說明。
2. 回到你 Fork 的專案頁面，確認分支顯示 **main**。
3. 按 **Add file** → **Upload files**。
4. 把解壓出來的 `app`、`core`、`.github` 三個資料夾拖進上傳區
   （用 Chrome 或 Edge 拖資料夾，GitHub 會保留裡面的路徑；三個資料夾加起來 22 個檔案，沒超過 100 個上限）。
   - 如果拖資料夾沒反應：改成一個資料夾一個資料夾拖；再不行，就先進到對應資料夾頁面
     （例如點進 `app` → `src` → `main` …）再用 Upload files 上傳該層的檔案，逐層來。
     路徑一定要跟 zip 裡一模一樣，不然會變成多一份新檔案、蓋不到舊的。
5. 下方 **Commit changes** 欄位不用填，維持「Commit directly to the main branch」，按綠色 **Commit changes**。
6. 上傳成功後，專案裡的檔案就換成兔子版了（同路徑同檔名會直接覆蓋，這是正常的）。

### 第 4 步：開啟 Actions 並按一下編譯

1. 按專案頁面上方的 **Actions** 分頁。
2. Fork 的專案第一次要先啟用：看到綠色按鈕 **I understand my workflows, enable them** 就按下去。
3. 左邊清單點 **VIOLENT RABBIT build**。
4. 按右邊 **Run workflow** → 分支選 **main** → 再按綠色 **Run workflow**。
   （第 3 步上傳時其實也會自動觸發一次編譯；如果已經有一個在跑，就不用再按，等它跑完。）
5. 等幾分鐘（大約 5–15 分鐘，GitHub 忙的時候更久）。清單裡那一列變成綠色勾勾就是編好了；
   紅色叉叉就是失敗，把那一列點開、截圖傳給貓貓看，不要自己亂改。

### 第 5 步：下載 APK

1. 點進那次成功的編譯紀錄，拉到頁面最下方 **Artifacts** 區。
2. 點 **violent-rabbit-apk** 下載，會得到一個 zip。
3. 解壓縮，裡面就是 `app-github-release.apk`。

### 第 6 步：裝進車機

1. **先卸載車機上舊的 LiteDash／之前那版兔子重打包 APK。**
   這個版本跟舊版是同一個 package 名稱、但簽章不同，直接覆蓋安裝會失敗，必須先卸載。
   卸載會清掉舊版的設定，這是預期的——新版首次開啟會自動套兔子桌布和配色。
2. 把 `app-github-release.apk` 放進 USB 隨身碟，插上車機，用檔案管理員點它安裝
   （車機若跳「允許安裝未知來源」之類的提示，允許它）。
3. 開啟 VIOLENT RABBIT，第一次會走歡迎流程；首頁背景應該就是兔子夕陽桌布，
   配色是深紫底＋粉紅／青綠。想換其他內建設計，在設定裡的 Designs（設計）畫廊選就好，
   第一個就是 VIOLENT RABBIT。

---

## 路線 B：整包上傳（不推薦，只當備案）

`violent-rabbit-litedash-src.zip` 是完整原始碼（已排除 .git、build 等雜檔）。
但它有 1,400 多個檔案，GitHub 網頁上傳一次上限 100 個檔案，
逐資料夾分批上傳要傳十幾次、很容易漏檔或放錯層，**不建議**。
真的要用：先在 GitHub 建一個新的空 repo（右上角 **+** → **New repository**，
Public 或 Private 都可以；注意 Private 的 Actions 每月有免費分鐘數上限，
Public 則是免費不限——這個專案本來就是開源的，Public 沒問題），
再把 zip 解壓後逐個資料夾分批 Upload files，全部傳完後照路線 A 第 4 步編譯。

---

## 常見問題

- **Actions 裡看不到 VIOLENT RABBIT build？**
  多半是 `.github/workflows/rabbit-build.yml` 沒傳到正確路徑，或還沒按啟用 workflows 的按鈕。
  檢查專案裡有沒有 `.github` 資料夾、裡面有沒有 `workflows/rabbit-build.yml`。
- **編譯失敗（紅叉）？** 點進去看哪一步紅的，截圖給貓貓。不要刪檔案重傳，先看錯誤訊息。
- **裝進車機說簽章不一致／安裝失敗？** 就是舊版還沒卸載乾淨，先卸載舊 LiteDash 再裝。
- **開 App 沒看到兔子桌布？** 桌布是「首次開啟」時自動種進去的；如果你是覆蓋安裝保留了舊資料，
  就不會觸發。解法：卸載後重裝，或到設定裡清除 App 資料後再開一次。
  之後你自己換掉桌布，它不會再被強制換回來。
- **開機影片（boot.mp4）呢？** 還沒接上。LiteDash 沒有現成的開機影片播放機制，
  硬寫播放邏輯有編譯失敗的風險，所以這版先用它現有的開場動畫圖（兔子圖會淡入放大）。
  影片檔有放在 `app/src/main/assets/rabbit/boot.mp4` 裡，之後要接再接。
- **之後想更新皮膚再編一次？** 改完檔案上傳覆蓋（push 到 main）就會自動編，
  或到 Actions 再按一次 Run workflow。

## 授權

LiteDash 是 GPL-3.0 授權（見 repo 裡的 LICENSE）。這個兔子皮膚版是個人使用，
若要公開散布 APK，依 GPL-3.0 需要同時提供對應的原始碼。
