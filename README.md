# Lawrence Bai

海大資工所碩士生。做手語辨識與語音系統，從資料前處理、模型訓練到部署都自己走一遍。

**網站：** [nextbai.github.io](https://nextbai.github.io/) — 著作、專案與時間線的完整敘事。
這個頁面是倉庫索引；[個人學術網站](https://nextbai.github.io) 用同一套分層與驗證標籤，兩邊互相連結。

> 這裡只列**公開的九個倉庫**（2026-12-01 加入三個研究公開倉）。課程材料、團隊專題，以及尚未去識別的資料都已轉為私有，
> 索引裡不給連結；它們的敘事仍可能出現在網站上，並在該處標明倉庫未公開。

## 怎麼讀這份索引

兩個標籤彼此獨立，與網站上的欄位同名同義。

**組合分層（T1–T3）** 說明這個倉庫在外層敘事裡的位置：

- **T1 對外入口** —— 閱讀路徑的起點。
- **T2 公開旗艦** —— 程式碼公開、可以拿去講的作品。
- **T3 研究資產** —— 研究線的前置資料與程式，不當成產品。
- （歸檔與課程、私人系統、尚未去識別的資料已不屬於公開組合，因此不列在本頁。）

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
| [neonsynth](https://github.com/NextBai/neonsynth) | T2 · 已驗證 | 單檔 HTML 的 Web Audio 合成器加 16 步鼓機，無構建流程、無相依套件。2026-11-29 在瀏覽器開啟 `index.html` 並啟動，音訊核心、按鍵與畫面的狀態如所述。 |
| [realtime-translator-avatar-live](https://github.com/NextBai/realtime-translator-avatar-live) | T2 · 研究宣稱 | 按住說話的即時翻譯介面，橋接瀏覽器麥克風與 Gemini Live API，多語言角色以音量驅動口型同步。需要自備金鑰；2026-11-29 查證：README 與倉庫都沒有可點即用的展示位。 |

## T3 研究資產

| 倉庫 | 分層・驗證 | 說明 |
| --- | --- | --- |
| [Multi_SignView](https://github.com/NextBai/Multi_SignView) | T3 · 研究宣稱 | Rokid 眼鏡上的多模態手語識別：技術構想、特徵資料與可執行的擷取／融合腳本。2026-11-29 查證：預設管線目前只跑雙模態（`visual_features` 未接入），三模態結果尚未產出。與 `SignAR` 是同條技術線的前後繼，採連結敘事不做物理整併。 |
| [chest-xray-radlora](https://github.com/NextBai/chest-xray-radlora) | T3 · 研究宣稱（頭號數字已重跑） | NIH ChestX-ray14 的 14 類多標籤分類：凍結 `microsoft/rad-dino` 骨幹插入 rank-16 LoRA。2026-11-30 查證：macro AUROC 0.84617 取自倉內 `eval_reproduce.json` 的 `reproduced_mean_auc`（官方 test split，25,596 張），與同 run 訓練記錄 0.8461682 相符，三份 `best.pt` 副本 SHA256 相同；2026-12-01 公開倉 40 項測試（核心 7＋推論 33）與 CI 實跑通過。_adapter 權重發布在 [Hugging Face](https://huggingface.co/LawrenceBai/radlora-chestxray14)。外部資料 seen／held-out AUROC 差距 0.0973 與 NIH 標籤雜訊都寫在正文；「超越官方 linear probe 0.8354」屬文件引用，未獨立重跑。 |
| [cxr-grounded-report](https://github.com/NextBai/cxr-grounded-report) | T3 · 研究宣稱 | 「先偵測、再生成」的閘門式胸腔 X 光報告產生，文件誠實記錄架構天花板與四次失敗嘗試。2026-11-30 查證：500 張的結構分數逐檔比對一致；部署閘門門檻 0.0557／val AUC 0.9826 出自倉內校準檔，早期文件的 0.0425 與 ADR 的 AdamW 寫法（實作為 sklearn `LogisticRegression`）保留為勘誤而非覆寫。2026-12-01 核心 16 項＋推論 113 項測試通過；閘門權重在 [Hugging Face](https://huggingface.co/LawrenceBai/cxrxvlm-gate)。 |
| [pcb-defect-detection](https://github.com/NextBai/pcb-defect-detection) | T3 · 研究宣稱 | RF-DETR-L 640 做 9 類 PCB 表面缺陷偵測，附 Flask 推論網頁。2026-11-30 查證：headline mAP@0.5:0.95 0.5397 出自倉內評估產物，訓練日誌峰值另列標明；資料集 DsPCBSD+ 查到正式出處（Figshare DOI `10.6084/m9.figshare.24970329.v1`、Scientific Data 11:811，CC BY 4.0）。2026-12-01 核心 7 項＋推論端 13 項測試通過（CI 雙 job 全綠）；權重在 [Hugging Face](https://huggingface.co/LawrenceBai/rfdetr-l-pcb-defect)，成果以**免費靜態** Space [`pcb-defect-results`](https://huggingface.co/spaces/LawrenceBai/pcb-defect-results) 展示（Gradio／Docker Space 的 `cpu-basic` 需要 PRO，因此不做付費硬體示範）。倉庫不含任何 PCB 影像，示範用的推論端刻意不接外部資料上傳。 |

## 轉為私有的六個倉庫（2026-11-29）

對外足跡從 12 個倉庫收斂到 6 個，以下六個改為私有，不提供連結：

- `2024graphicsb`、`2025_Introduction_to_Interaction`、`messengerbot` —— 課程練習與不再維護的模板，先前是「公開歸檔」，現在連內容一併收回私有。
- `AFAD_Age_Gender_Identify`、`2026_AIoT` —— 研究前置資產，各自涉及第三方資料集與未經授權的發話者錄音，先收回私有，再決定對外形式。
- `BloomWareApp` —— 團隊專題，授權與成果歸屬仍待隊友確認，程式碼不公開；專案敘事保留在網站上，並標明倉庫未公開、無連結。

這六站的發佈面也一併檢查過：只有 `2026_AIoT` 原本有已發佈的 GitHub Pages 展示頁，已取消發佈（Pages API 回 404、匿名抓取回 404、`X-Cache: MISS`），其餘五站沒有 Pages 發佈面。

## 授權

- 純個人程式碼的公開專案採 **MIT**。
- 含第三方資料或他人音影像的公開倉庫（`SignAR`、`Multi_SignView`）採
  **程式碼 MIT、資料與權重不在授權範圍**的寫法。
- 轉為私有的六個倉庫不對外授權；其內容仍含課程材料或第三人資料，是否重新公開另行評估。
- `chest-xray-radlora`、`cxr-grounded-report` 衍生自 `microsoft/rad-dino`（MSRLA，僅研究用途）與 MedGemma（閘門僅為 769 參數的邏輯迴歸，不含上游權重），因此 Hugging Face 模型卡以 `license: other` 老實標明上游限制，倉庫內程式碼仍採 MIT；`pcb-defect-detection` 的 RF-DETR 權重為 Apache-2.0，資料集 DsPCBSD+ 採 CC BY 4.0 需署名，倉庫只放自產權重與程式碼、不放原始影像。
- 另有進行中的私有研發倉庫（引擎線），不在公開組合裡；胸腔 X 光研究線已於 2026-12-01 以上面三個公開倉對外展示。
