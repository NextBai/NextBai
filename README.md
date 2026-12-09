<div align="center">

<img src="assets/profile-banner.svg" alt="Abstract computer-vision banner: detection frames, a grid, and teal and ochre signal lines" width="100%">

# Lawrence Bai

**Computer vision and multimodal systems.**
Marine debris 繚 PCB inspection 繚 chest X-ray 繚 sign language.

CS master's student at National Taiwan Ocean University. I build systems whose numbers can be rerun.

<img src="https://img.shields.io/badge/6-public_systems-2BD4C4?style=flat-square&amp;labelColor=0B1220&amp;v=2" alt="6 public systems">
<img src="https://img.shields.io/badge/5-live_demos-E0A458?style=flat-square&amp;labelColor=0B1220&amp;v=2" alt="5 live demos">
<img src="https://img.shields.io/badge/5-public_models-2BD4C4?style=flat-square&amp;labelColor=0B1220&amp;v=2" alt="5 public models">
<img src="https://img.shields.io/badge/7-papers-8A8F98?style=flat-square&amp;labelColor=0B1220&amp;v=2" alt="7 papers">

[Portfolio](https://nextbai.github.io/en/) 繚 [Live demos](#live-demos) 繚 [Writing](#writing) 繚 [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) 繚 [Hugging Face](https://huggingface.co/LawrenceBai)

</div>

---

## Now

**Focus.** Evaluation-first computer vision for marine debris, PCB inspection, chest X-ray, and sign language.

**Shipping.** Six public systems, five live demos, and five public models.

**Open to.** Computer-vision and ML engineering roles in Taiwan.

<sub>Last updated 2026-12-09.</sub>

---

## Products & systems

Research systems and applied tools. The medical-imaging entries are research artefacts, not medical devices.

### 01 ??SeaTrash

**34-class marine-debris detection, built as a three-detector ensemble.**
D-FINE-X, ECDet-X, and RF-DETR-L fused with weighted box fusion at 2:2:1 on MDImageNet. The post-competition record keeps every refuted route in the repository.

**Proof** ??val macro mAP@0.5 **0.7659** 繚 test submission 0.7416315 繚 1,000-replicate bootstrap CI [+0.0019, +0.0122]
**Try** ??[Results board](https://huggingface.co/spaces/LawrenceBai/seatrash-results) 繚 [Model weights](https://huggingface.co/LawrenceBai/seatrash) 繚 [Code](https://github.com/NextBai/seatrash)

### 02 ??BoardEye

**Nine-class defect detection that runs in the visitor's browser.**
RF-DETR-L at 640, exported to ONNX and executed with ONNX Runtime Web (WebGPU first, WASM fallback). Images never leave the device.

**Proof** ??mAP@0.5:0.95 **0.5397** 繚 mAP@0.5 0.8677 繚 2,051 validation images
**Try** ??[Browser demo](https://huggingface.co/spaces/LawrenceBai/boardeye-demo) 繚 [Results board](https://huggingface.co/spaces/LawrenceBai/boardeye-results) 繚 [Model](https://huggingface.co/LawrenceBai/boardeye) 繚 [Code](https://github.com/NextBai/boardeye)

### 03 ??ChestEye

**A single-detector budget pushed with a seven-way ensemble.**
A RAD-DINO stage-1 gate plus seven YOLO26l detectors fused by WBF. The submission file stays in the repository for byte-level checks.

**Proof** ??private mAP@0.4 **0.274** 繚 public 0.253 繚 +23% over the single-detector baseline
**Try** ??[Results board](https://huggingface.co/spaces/LawrenceBai/chesteye-results) 繚 [Model](https://huggingface.co/LawrenceBai/chesteye) 繚 [Code](https://github.com/NextBai/chesteye)

### 04 ??ChestTag

**Fourteen-label chest X-ray classification with 3.08% trainable parameters.**
A frozen RAD-DINO backbone with rank-16 LoRA adapters and an attention-pooling head, trained on NIH ChestX-ray14.

**Proof** ??macro AUROC **0.8462** on the official 25,596-image test split
**Try** ??[Model](https://huggingface.co/LawrenceBai/chesttag) 繚 [Code](https://github.com/NextBai/chesttag)

### 05 ??ChestNote

**Decide whether an abnormality exists before writing a report.**
A 769-parameter gate short-circuits normal films; only studies that pass reach MedGemma for grounded report generation.

**Proof** ??structural score **78.0%** 繚 gate-only 76.2% 繚 132 tests 繚 four failed attempts documented
**Try** ??[Gate weights](https://huggingface.co/LawrenceBai/chestnote-gate) 繚 [Code](https://github.com/NextBai/chestnote)

### 06 ??SignTalk

**Sign-language recognition you can try in the browser.**
MediaPipe crops the signer and extracts landmarks; MobileNetV3-Large RGB features and the landmark stream feed a BiGRU that returns five candidate words per sliding window. 15-class vocabulary.

**Proof** ??**15-Class** sign vocabulary 繚 public Gradio Space, running
**Try** ??[Live demo](https://huggingface.co/spaces/LawrenceBai/signtalk) 繚 [Code](https://github.com/NextBai/signtalk)

---

## Live demos

| Demo | What you can do | Runtime |
| --- | --- | --- |
| [SignTalk](https://huggingface.co/spaces/LawrenceBai/signtalk) | Upload a sign-language clip and get predictions | Gradio |
| [BoardEye browser demo](https://huggingface.co/spaces/LawrenceBai/boardeye-demo) | Run RF-DETR-L on your own image without uploading it | Static + ONNX Runtime Web |
| [SeaTrash results](https://huggingface.co/spaces/LawrenceBai/seatrash-results) | Read the metric chain, per-class AP, and refuted routes | Static |
| [BoardEye results](https://huggingface.co/spaces/LawrenceBai/boardeye-results) | Read the metric chain, per-class AP, and 11 archived paths | Static |
| [ChestEye results](https://huggingface.co/spaces/LawrenceBai/chesteye-results) | Read the metric chain, submission checksums, and negative results | Static |

## Writing

- **2026-12-07** ??**Why Cloudflare Moved Its Post-Quantum Deadline Up by Two Years** ??English 繚 [Medium](https://medium.com/@lawrens.pai/why-cloudflare-moved-its-post-quantum-deadline-up-by-two-years-52d3b8fb3209)
- **2026-12-07** ??**AI ?曉鈭?撖摹暺??箔?暻?Cloudflare ?蝘餅??撟湛?** ??銝剜? 繚 [Medium](https://medium.com/@lawrens.pai/ai-%E6%89%BE%E5%88%B0%E4%BA%86%E5%8A%A0%E5%AF%86%E5%BC%B1%E9%BB%9E-%E7%82%BA%E4%BB%80%E9%BA%BC-cloudflare-%E6%8A%8A%E9%81%B7%E7%A7%BB%E6%8F%90%E5%89%8D%E5%85%A9%E5%B9%B4-5dbaf5f1ea11)
- **2026-12-05** ??**Qwen4-35B-A3B: 3B Active, 114 GB of Weights** ??English 繚 [Medium](https://medium.com/@lawrens.pai/qwen4-35b-a3b-3b-active-114-gb-of-weights-976443330377)
- **2026-12-05** ??**Qwen4-35B-A3B ??3B 銝 3B** ??銝剜? 繚 [Medium](https://medium.com/@lawrens.pai/qwen4-35b-a3b-%E7%9A%84-3b-%E4%B8%8D%E6%98%AF-3b-1cc808a39f13)
- **2026-12-03** ??**Marine Debris Detection: Three Detectors, One 0.7659** ??English 繚 [Medium](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad)
- **2026-12-03** ??**34 憿絲撱Ｗ皜穿?0.7659 銋?嚗??靽桐?閰摯** ??銝剜? 繚 [Medium](https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9)

## Research

Seven papers, including a TANET 2026 conference paper and three preprints. The publication record uses the legal name **Tung-Chu Bai**.

[Publications](https://nextbai.github.io/en/publications/) 繚 [Google Scholar](https://scholar.google.com/citations?user=9VRL85sAAAAJ) 繚 [ORCID](https://orcid.org/0009-0006-3031-2373) 繚 [OpenReview](https://openreview.net/profile?id=~TUNG-CHU_BAI1)

## Stack

`PyTorch` 繚 `D-FINE` 繚 `RF-DETR` 繚 `YOLO` 繚 `RAD-DINO` 繚 `LoRA` 繚 `Weighted box fusion` 繚 `ONNX Runtime Web` 繚 `Hugging Face Spaces` 繚 `Flask` 繚 `Astro`

## How I work

- Every public number maps to a file, script, model card, or results board.
- Negative results stay in the repository: seven rejected routes in SeaTrash, four failed attempts in ChestNote.
- Fix the evaluation before tuning the model. A score you cannot rerun is a story, not evidence.

## Elsewhere

[Portfolio](https://nextbai.github.io/en/) 繚 [Medium](https://medium.com/@lawrens.pai) 繚 [Hugging Face](https://huggingface.co/LawrenceBai) 繚 [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) 繚 [X](https://x.com/Mrwhite1221)

---

<sub>Publication record uses the legal name Tung-Chu Bai (?賣銵?. Everything else uses Lawrence Bai.</sub>