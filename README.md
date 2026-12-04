<div align="center">

# Lawrence Bai

**Computer vision and multimodal systems.**
Marine debris · PCB inspection · chest X-ray · sign language.

CS master's student at National Taiwan Ocean University. I build systems whose numbers can be rerun.

[Portfolio](https://nextbai.github.io/en/) · [Live demos](#live-demos) · [Writing](#writing) · [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) · [Hugging Face](https://huggingface.co/LawrenceBai)

`6 public systems` · `5 live demos` · `5 public models` · `7 papers`

</div>

---

## Products & systems

Research systems and applied tools. The medical-imaging entries are research artefacts, not medical devices.

### 01 — SeaTrash

**34-class marine-debris detection, built as a three-detector ensemble.**
D-FINE-X, ECDet-X, and RF-DETR-L fused with weighted box fusion at 2:2:1 on MDImageNet. The post-competition record keeps every refuted route in the repository.

**Proof** — val macro mAP@0.5 **0.7659** · test submission 0.7416315 · 1,000-replicate bootstrap CI [+0.0019, +0.0122]
**Try** — [Results board](https://huggingface.co/spaces/LawrenceBai/seatrash-results) · [Model weights](https://huggingface.co/LawrenceBai/seatrash-marine-debris) · [Code](https://github.com/NextBai/seatrash-marine-debris)

### 02 — PCB Surface Defect

**Nine-class defect detection that runs in the visitor's browser.**
RF-DETR-L at 640, exported to ONNX and executed with ONNX Runtime Web (WebGPU first, WASM fallback). Images never leave the device.

**Proof** — mAP@0.5:0.95 **0.5397** · mAP@0.5 0.8677 · 2,051 validation images
**Try** — [Browser demo](https://huggingface.co/spaces/LawrenceBai/pcb-defect-demo) · [Results board](https://huggingface.co/spaces/LawrenceBai/pcb-defect-results) · [Model](https://huggingface.co/LawrenceBai/rfdetr-l-pcb-defect) · [Code](https://github.com/NextBai/pcb-defect-detection)

### 03 — VinBigData CXR

**A single-detector budget pushed with a seven-way ensemble.**
A RAD-DINO stage-1 gate plus seven YOLO26l detectors fused by WBF. The submission file stays in the repository for byte-level checks.

**Proof** — private mAP@0.4 **0.274** · public 0.253 · +23% over the single-detector baseline
**Try** — [Results board](https://huggingface.co/spaces/LawrenceBai/vinbigdata-results) · [Model](https://huggingface.co/LawrenceBai/vinbigdata-cxr-yolo26l) · [Code](https://github.com/NextBai/vinbigdata-cxr-detection)

### 04 — RadLoRA

**Fourteen-label chest X-ray classification with 3.08% trainable parameters.**
A frozen RAD-DINO backbone with rank-16 LoRA adapters and an attention-pooling head, trained on NIH ChestX-ray14.

**Proof** — macro AUROC **0.8462** on the official 25,596-image test split
**Try** — [Model](https://huggingface.co/LawrenceBai/radlora-chestxray14) · [Code](https://github.com/NextBai/chest-xray-radlora)

### 05 — Gate-Before-Generate

**Decide whether an abnormality exists before writing a report.**
A 769-parameter gate short-circuits normal films; only studies that pass reach MedGemma for grounded report generation.

**Proof** — structural score **78.0%** · gate-only 76.2% · 132 tests · four failed attempts documented
**Try** — [Gate weights](https://huggingface.co/LawrenceBai/cxrxvlm-gate) · [Code](https://github.com/NextBai/cxr-grounded-report)

### 06 — SignAR

**Sign-language recognition you can try in the browser.**
MediaPipe crops the signer and extracts landmarks; MobileNetV3-Large RGB features and the landmark stream feed a BiGRU that returns five candidate words per sliding window. 15-class vocabulary.

**Proof** — **15-Class** sign vocabulary · public Gradio Space, running
**Try** — [Live demo](https://huggingface.co/spaces/LawrenceBai/SignAR) · [Code](https://github.com/NextBai/SignAR)

---

## Live demos

| Demo | What you can do | Runtime |
| --- | --- | --- |
| [SignAR](https://huggingface.co/spaces/LawrenceBai/SignAR) | Upload a sign-language clip and get predictions | Gradio |
| [PCB browser demo](https://huggingface.co/spaces/LawrenceBai/pcb-defect-demo) | Run RF-DETR-L on your own image without uploading it | Static + ONNX Runtime Web |
| [SeaTrash results](https://huggingface.co/spaces/LawrenceBai/seatrash-results) | Read the metric chain, per-class AP, and refuted routes | Static |
| [PCB results](https://huggingface.co/spaces/LawrenceBai/pcb-defect-results) | Read the metric chain, per-class AP, and 11 archived paths | Static |
| [VinBigData results](https://huggingface.co/spaces/LawrenceBai/vinbigdata-results) | Read the metric chain, submission checksums, and negative results | Static |

## Writing

- **Marine Debris Detection: Three Detectors, One 0.7659** — English · [Medium](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad)
- **34 類海廢偵測：0.7659 之後，我先去修了評估** — 中文 · [Medium](https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9)

## Research

Seven papers, including a TANET 2026 conference paper and three preprints. The publication record uses the legal name **Tung-Chu Bai**.

[Publications](https://nextbai.github.io/en/publications/) · [Google Scholar](https://scholar.google.com/citations?user=9VRL85sAAAAJ) · [ORCID](https://orcid.org/0009-0006-3031-2373) · [OpenReview](https://openreview.net/profile?id=~TUNG-CHU_BAI1)

## Stack

`PyTorch` · `D-FINE` · `RF-DETR` · `YOLO` · `RAD-DINO` · `LoRA` · `Weighted box fusion` · `ONNX Runtime Web` · `Hugging Face Spaces` · `Flask` · `Astro`

## How I work

- Every public number maps to a file, script, model card, or results board.
- Negative results stay in the repository: seven rejected routes in SeaTrash, four failed attempts in Gate-Before-Generate.
- Fix the evaluation before tuning the model. A score you cannot rerun is a story, not evidence.

## Elsewhere

[Portfolio](https://nextbai.github.io/en/) · [Medium](https://medium.com/@lawrens.pai) · [Hugging Face](https://huggingface.co/LawrenceBai) · [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) · [X](https://x.com/Mrwhite1221)

---

<sub>Publication record uses the legal name Tung-Chu Bai (白東衢). Everything else uses Lawrence Bai.</sub>