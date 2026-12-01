# Lawrence Bai

海大資工所碩士生。做手語辨識與語音系統，從資料前處理、模型訓練到部署都自己走一遍。

**網站：** [nextbai.github.io](https://nextbai.github.io/) — 著作、專案與時間線的完整敘事。
這個頁面是倉庫索引；[個人學術網站](https://nextbai.github.io) 用同一套分層與驗證標籤，兩邊互相連結。

> 這裡只列**公開的十一個倉庫**（2026-12-01 研究線五倉全數對外）。課程材料、團隊專題，以及尚未去識別的資料都已轉為私有，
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
| [chest-xray-radlora](https://github.com/NextBai/chest-xray-radlora) | T3 · 研究宣稱（頭號數字已重跑） | NIH ChestX-ray14 的 14 類多標籤分類：凍結 `microsoft/rad-dino` 骨幹插入 rank-16 LoRA。2026-12-01 複核：macro AUROC 完整精度 0.8461682051163447（倉內與網站一律引用四位小數 0.8462）取自 `eval_reproduce.json` 的 `reproduced_mean_auc`（官方 test split，25,596 張），與同 run 訓練記錄的 `test_mean_auc` 逐位相同，三份 `best.pt` 副本 SHA256 相同；這兩份 eval JSON 含逐筆影像陣列與檔名，**不隨倉發布**，欄位值由 `docs/results.md` 2 原文引述。公開倉 41 項測試（核心 8＋推論端 33）與 CI 實跑通過，其中推論端橋接兩項需 torch＋真實 checkpoint，公開發布環境由 conftest 跳過。_adapter 權重發布在 [Hugging Face](https://huggingface.co/LawrenceBai/radlora-chestxray14)。外部資料 seen／held-out AUROC 差距 0.0973 與 NIH 標籤雜訊都寫在正文；「超越官方 linear probe 0.8354」屬文件引用，未獨立重跑。 |
| [cxr-grounded-report](https://github.com/NextBai/cxr-grounded-report) | T3 · 研究宣稱 | 「先偵測、再生成」的閘門式胸腔 X 光報告產生，文件誠實記錄架構天花板與四次失敗嘗試。2026-11-30 查證：500 張的結構分數逐檔比對一致；部署閘門門檻 0.0557／val AUC 0.9826 出自倉內校準檔，早期文件的 0.0425 與 ADR 的 AdamW 寫法（實作為 sklearn `LogisticRegression`）保留為勘誤而非覆寫。2026-12-01 核心 18 項＋推論端 113 項＝131 項測試通過（CI 雙 job 全綠）；閘門權重在 [Hugging Face](https://huggingface.co/LawrenceBai/cxrxvlm-gate)。 |
| [pcb-defect-detection](https://github.com/NextBai/pcb-defect-detection) | T3 · 研究宣稱 | RF-DETR-L 訓練 640／推理 704 做 9 類 PCB 表面缺陷偵測，附 Flask 與 Gradio 兩種推論入口。2026-11-30 查證：headline mAP@0.5:0.95 0.5397 出自倉內評估產物，訓練日誌峰值另列標明；資料集 DsPCBSD+ 查到正式出處（Figshare DOI `10.6084/m9.figshare.24970329.v1`、Scientific Data 11:811，CC BY 4.0）。2026-12-02 複核：核心 14 項＋推論端 13 項＝27 項測試通過（CI 雙 job 全綠）；自產權重與瀏覽器端用的 `model.onnx` 都在 [Hugging Face](https://huggingface.co/LawrenceBai/rfdetr-l-pcb-defect)。展示走兩條免費路徑：**靜態**中英結果板 [`pcb-defect-results`](https://huggingface.co/spaces/LawrenceBai/pcb-defect-results)（2026-12-01 補上窄視窗表格橫向捲動修正），以及把推論整個搬到訪客瀏覽器的互動 Demo [`pcb-defect-demo`](https://huggingface.co/spaces/LawrenceBai/pcb-defect-demo)——同一份 fp32 ONNX 經 onnxruntime-web（WebGPU 優先、WASM 後備）執行，影像不上傳也不需付費硬體；實測冷載 14.3 秒就緒、單張 2.7～5.0 秒，fp16 因瀏覽器 WebGPU 下框數膨脹（33／24／18／26／8 對比基準 5／6／5／3／2）而被否決。倉庫不含資料集影像與權重，唯一刻意入倉的是五張 ≤55 KB 的 CC BY 4.0 示範圖，附逐檔 SHA-256 與六份訓練清單零命中的對帳紀錄，並由 torch-free 測試守住。 |
| [seatrash-marine-debris](https://github.com/NextBai/seatrash-marine-debris) | T3 · 研究宣稱 | MDImageNet 34 類海廢偵測：D-FINE-X（CNN）、EdgeCrafter-X（ViT）、RF-DETR-L（DINOv2）三架構以 2:2:1 加權 Box Fusion 融合，驗證集 macro mAP@0.5 **0.7659**、Kaggle 測試提交 **0.7416315**。2026-12-01 查證：42 項 torch-free 測試在本機全數實跑（0 跳過），Ubuntu／Windows 雙 job CI 全綠；評估器先過四項自洽閘門才允許引用分數（GT 當預測 1.0000、座標微擾 0.9422、類別亂序 0.00537、空預測 0，見 `docs/evidence/E4_self_consistency.json`），提交檔 SHA256 `ff8587d7…ffe58` 在四個檔案中一致且腳本拒絕覆寫。未獨立重跑的部分寫在文件裡：0.7416315 屬私有測試集成績、`archive/` 的 39 條已證偽實驗未重跑。團隊參賽作品，本倉對應偵測鏈那一段；程式碼 **Apache-2.0**，MDImageNet 由國家海洋研究院（NAMR）以 CC BY 4.0 發布需署名，SeaClear 因授權不明停用。約 11 GB 影像與 1.94 GB 權重不入 Git，權重在 [Hugging Face](https://huggingface.co/LawrenceBai/seatrash-marine-debris)，成果以**免費靜態** Space [`seatrash-results`](https://huggingface.co/spaces/LawrenceBai/seatrash-results) 展示。 |
| [vinbigdata-cxr-detection](https://github.com/NextBai/vinbigdata-cxr-detection) | T3 · 研究宣稱（提交檔可自行覆核） | VinBigData 胸腔 X 光異常偵測（PASCAL VOC all-points mAP@IoU>0.4）：RAD-DINO 只當 gate 判斷有無異常、從不產生框，YOLO26l 是唯一輸出框的模型，FINAL 為七條 YOLO26l 子模型的 WBF（`--iou 0.25`、每條 `--conf 0.005`，異質性來自訓練子集×檢查點世系×推論視圖），從單偵測器 0.222 累到 **private 0.274／public 0.253**（+23%）；距第一名 0.314 的 −0.040 被三模型上限擋住。2026-12-01 查證：該成績綁定的提交檔 `docs/evidence/sub_wbf7_raretta_iou025.csv`（SHA256 `157c0c99…af2bda`）就放在倉裡，重傳 Kaggle 即可覆核；89 passed／23 skipped 在本機 torch-free 環境重現，每條跳過都由檔案或套件存在性檢查觸發。最紮實的負結果留在正文：f1 gate 版公開榜 +0.038、private 卻退步 0.015，pub／priv 差距擴大 6.7 倍，因此全站以 private 與獨立驗證集（mAP@0.4 ≈ 0.1993）為錨。四支檢查點合計 212,278,852 bytes 逐檔 SHA256 後發佈在 [Hugging Face](https://huggingface.co/LawrenceBai/vinbigdata-cxr-yolo26l)，影像依競賽規則不入倉；程式碼 **AGPL-3.0**（衍生自 Ultralytics YOLO）。單一研究者獨立實作，不主張名次；結果板 [`vinbigdata-results`](https://huggingface.co/spaces/LawrenceBai/vinbigdata-results) 同時是這條線的 390px 響應式基準版。 |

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
- `chest-xray-radlora`、`cxr-grounded-report` 衍生自 `microsoft/rad-dino` 與 MedGemma（閘門僅為 769 參數的邏輯迴歸，不含上游權重）。上游授權查證為**兩處不一致**：`microsoft/rad-dino` 在 Hugging Face Hub 隨倉附 **MIT** `LICENSE`（2026-12-01 直接抓 raw 檔驗證），但 Microsoft 的 Azure ML 模型目次把同一權重標示為僅研究用途；因此兩個模型卡都以 `license: other` 標明**僅研究用途**（採較嚴立場），倉庫內程式碼仍採 MIT；`pcb-defect-detection` 的 RF-DETR 權重為 Apache-2.0，資料集 DsPCBSD+ 採 CC BY 4.0 需署名，倉庫不放原始影像與模型權重（權重改由 Hugging Face 託管）；唯一例外是互動 Demo 用的五張 ≤55 KB 示範圖，同樣屬 DsPCBSD+ 的 CC BY 4.0 資產，已在倉內 `demo/examples/provenance.json` 逐檔記錄出處、SHA-256 與零命中對帳。
- `seatrash-marine-debris` 採 **Apache-2.0**（上游 D-FINE 與 EdgeCrafter 亦為 Apache-2.0，以留存 clone 的授權原文逐字驗證）；資料集 MDImageNet 由國家海洋研究院（NAMR，海洋委員會）以 **CC BY 4.0** 發布、需署名，SeaClear 因授權狀態不明而在發布版中停用。
- `vinbigdata-cxr-detection` 因建立在 Ultralytics YOLO 之上而採 **AGPL-3.0**，四支釋出的檢查點權重同樣以 AGPL-3.0 發佈；但釋出權重**不**轉移原始競賽影像的授權，使用者仍需自行依 Kaggle 規則取得 DICOM，倉庫與 Hugging Face 兩邊都不含任何影像。
- 另有進行中的私有研發倉庫（引擎線），不在公開組合裡。研究線已於 2026-12-01 以**五個**公開倉對外展示：胸腔 X 光三倉（多標籤分類、報告產生、異常偵測）＋ PCB 缺陷與海廢偵測各一倉，每個 headline 數字都附來源檔案。
- 三個醫療影像倉（`chest-xray-radlora`、`cxr-grounded-report`、`vinbigdata-cxr-detection`）都是研究或競賽產出，各自在 README 與文件明確標示**不得用於臨床診斷**；外部資料上的劣化（如 ChestX-ray14 seen／held-out AUROC 差距 0.0973）也寫在正文而非附錄。
