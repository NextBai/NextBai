# Lawrence Bai

海大資工所碩士生。做手語辨識與語音系統，從資料前處理、模型訓練到部署都自己走一遍。

**網站：** [nextbai.github.io](https://nextbai.github.io/) — 著作、專案與時間線的完整敘事。
這個頁面是倉庫索引；兩邊用同一套分層與驗證標籤，互相連結。

> 多數倉庫的 GitHub description 欄位是空的或跟倉庫名重複，所以每個專案實際在做什麼、
> 以及**它現在能不能被當成成果來看**，寫在這裡。

## 怎麼讀這份索引

兩個標籤彼此獨立，與網站上的欄位同名同義。

**組合分層（T1–T5）** 說明這個倉庫在外層敘事裡的位置：

- **T1 對外入口** —— 閱讀路徑的起點。
- **T2 公開旗艦** —— 可以拿去講的作品。
- **T3 研究資產** —— 研究線的前置資料與程式，不當成產品。
- **T5 歸檔與課程** —— 作業、課堂材料、模板，以及建議轉為私人的工具。
- （**T4 私人系統** 與尚未去識別的系統不列在本頁。）

**驗證狀態** 說明那段敘事的證據從哪來：

- **已驗證** —— 我在標示日期實際開過或跑過，看到的就是那個輸出。
- **研究宣稱** —— 數值或狀態取自倉庫自述（README、訓練報告、註解），尚未獨立重跑。

兩者不合併：一個倉庫可以「是旗艦」同時「仍是宣稱」，`SignAR` 就是這種情況。

## T1 對外入口

| 倉庫 | 說明 |
| --- | --- |
| [NextBai.github.io](https://github.com/NextBai/NextBai.github.io) | 雙語個人網站（Astro）。每個專案在網站上都帶著自己的分層與驗證狀態，還有查證日期。 |
| [NextBai](https://github.com/NextBai/NextBai)（本倉庫） | GitHub profile README，也就是這份索引，與網站互為同一組入口。 |

## T2 公開旗艦

| 倉庫 | 分層・驗證 | 說明 |
| --- | --- | --- |
| [SignAR](https://github.com/NextBai/SignAR) | T2 · 研究宣稱 | 手語影片識別與翻譯服務。上傳手語影片，經 MediaPipe 裁切、ResNet ＋ 骨架特徵滑動窗口、BiGRU 推論，再由 LLM 組句並翻譯，詞彙 15 個。2026-11-29 查證：`https://signar.zeabur.app/` 與 `/health` 皆回傳 502，端點修復前「已上線」不成立；精度數字出自訓練報告，未獨立重跑。 |
| [BloomWareApp](https://github.com/NextBai/BloomWareApp) | T2 · 研究宣稱 | 語音助理「小花」：聲紋登入、情感分析、MCP 生活功能、Firestore 長期記憶。銘傳大學「槓上開發」**團隊**專題，功能敘述取自團隊文件，未公開部署，授權歸屬待團隊確認。 |
| [neonsynth](https://github.com/NextBai/neonsynth) | T2 · 已驗證 | 單檔 HTML 的 Web Audio 合成器加 16 步鼓機，無構建流程、無相依套件。2026-11-29 在瀏覽器開啟 `index.html` 並啟動，音訊核心、按鍵與畫面的狀態如所述。 |
| [realtime-translator-avatar-live](https://github.com/NextBai/realtime-translator-avatar-live) | T2 · 研究宣稱 | 按住說話的即時翻譯介面，橋接瀏覽器麥克風與 Gemini Live API，多語言角色以音量驅動口型同步。需要自備金鑰；2026-11-29 查證：README 與倉庫都沒有可點即用的展示位。 |

## T3 研究資產

| 倉庫 | 分層・驗證 | 說明 |
| --- | --- | --- |
| [Multi_SignView](https://github.com/NextBai/Multi_SignView) | T3 · 研究宣稱 | Rokid 眼鏡上的多模態手語識別：技術構想、特徵資料與可執行的擷取／融合腳本。2026-11-29 查證：預設管線目前只跑雙模態（`visual_features` 未接入），三模態結果尚未產出；這裡不再寫「尚無可執行程式」。與 `SignAR` 是同條技術線的前後繼，採連結敘事不做物理整併。 |
| [AFAD_Age_Gender_Identify](https://github.com/NextBai/AFAD_Age_Gender_Identify) | T3 · 研究宣稱 | MobileNet_V3 在 AFAD 亞洲人臉資料集上做年齡估計與性別分類。`dataset.zip` 只有 Git LFS 指標、物件不在 GitHub 上，複製後需自行取得原始資料；精度未獨立重跑。 |
| [2026_AIoT](https://github.com/NextBai/2026_AIoT) | T3 · 研究宣稱 | ECAPA-TDNN 聲紋辨識搭配 IoTtalk 邊緣聯動，含雙門檻 VAD 與頻譜減法降噪的消融實驗。2026-11-29 查證：倉庫 README 指向的互動展示頁回傳 HTTP 200、可點即試，因此比原本預設的課程歸檔高一層。但「盲測 100%」出自倉庫自述的消融報告，且展示頁以**姓氏**標示四位發話者的錄音——授權與去識別完成前不列入對外旗艦。 |

## T5 歸檔與課程

| 倉庫 | 說明 |
| --- | --- |
| [genai-w9-ai-ledger](https://github.com/NextBai/genai-w9-ai-ledger) | 生成式 AI 課程第九週：純前端記帳網站，含 `AGENTS.md` 協作規則。 |
| [genai-w9-llm-wiki-site](https://github.com/NextBai/genai-w9-llm-wiki-site) | 生成式 AI 課程第九週：LLM Wiki 入門互動靜態網站，含論文筆記與自我測驗。 |
| [genai-w10-llm-wiki](https://github.com/NextBai/genai-w10-llm-wiki) | 生成式 AI 課程第十週：五篇 agent 論文的知識庫與教學簡報。 |
| [2025_Introduction_to_Interaction](https://github.com/NextBai/2025_Introduction_to_Interaction) | 互動概論選修：Arduino 與 Processing 的逐週練習程式。 |
| [2024graphicsb](https://github.com/NextBai/2024graphicsb) | 2024 電腦圖學二乙組 OpenGL / GLUT 分週程式，含課程提供之程式骨架。 |
| [2022cce](https://github.com/NextBai/2022cce) | 2022 C 語言課程的逐週課堂範例與操作筆記，內容含授課材料，非個人原創。 |
| [messengerbot](https://github.com/NextBai/messengerbot) | 部署到 Render 的 Facebook Messenger Bot 最小範例模板，未維護、僅作模板；憑證應由環境注入。 |
| [health_tracker](https://github.com/NextBai/health_tracker) | Flask 姿態與血壓追蹤網站，含 MediaPipe Pose 擷取與一個查詢用 MCP server。尚在早期、沒有 README，且處理健康資料——建議轉 private，因此在對外敘事裡不當作品呈現。 |

## 授權

- 純個人程式碼的專案採 **MIT**。
- 含第三方資料或他人音影像的倉庫（`SignAR`、`Multi_SignView`、`AFAD_Age_Gender_Identify`、`2026_AIoT`）採
  **程式碼 MIT、資料與權重不在授權範圍**的寫法。
- 課程倉庫未加授權：作業與課堂材料可能不屬於單一著作人。
- 另有進行中的私有倉庫與尚未去識別的資料包，不在此列。
