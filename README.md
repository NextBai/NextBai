<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.svg">
  <img src="assets/profile-banner-light.svg" alt="Decorative computer-vision and evaluation banner with nested detection frames, monogram seal, and geometric tiles" width="100%">
</picture>

# Lawrence Bai

**Computer vision and multimodal systems.**
Marine debris · PCB inspection · chest X-ray · sign language.

CS master's student at National Taiwan Ocean University. I build systems whose numbers can be rerun.

<img src="assets/badge-public-systems.svg" alt="6 public systems" height="20">
<img src="assets/badge-live-demos.svg" alt="5 live demos" height="20">
<img src="assets/badge-public-models.svg" alt="5 public models" height="20">
<img src="assets/badge-papers.svg" alt="7 papers" height="20">
<img src="assets/badge-essays.svg" alt="5 bilingual essays" height="20">

[Portfolio](https://nextbai.github.io/en/) · [Writing](https://nextbai.github.io/en/writing/) · [Live demos](#live-demos) · [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) · [Hugging Face](https://huggingface.co/LawrenceBai)

</div>

---

## Now

**Focus.** Evaluation-first computer vision for marine debris, PCB inspection, chest X-ray, and sign language.

**Shipping.** Six public systems, five live demos, five public models, and five bilingual engineering essays.

**Open to.** Computer-vision and ML engineering roles in Taiwan.

<sub>Last updated 2026-12-10.</sub>

---

## Products & systems

Research systems and applied tools. The medical-imaging entries are research artefacts, not medical devices.

### 01 — SeaTrash

**34-class marine-debris detection, built as a three-detector ensemble.**
D-FINE-X, ECDet-X, and RF-DETR-L fused with weighted box fusion at 2:2:1 on MDImageNet. The post-competition record keeps every refuted route in the repository.

**Proof** — val macro mAP@0.5 **0.7659** · test submission 0.7416315 · 1,000-replicate bootstrap CI [+0.0019, +0.0122]
**Try** — [Results board](https://huggingface.co/spaces/LawrenceBai/seatrash-results) · [Model weights](https://huggingface.co/LawrenceBai/seatrash) · [Code](https://github.com/NextBai/seatrash)

### 02 — BoardEye

**Nine-class defect detection that runs in the visitor's browser.**
RF-DETR-L at 640, exported to ONNX and executed with ONNX Runtime Web (WebGPU first, WASM fallback). Images never leave the device.

**Proof** — mAP@0.5:0.95 **0.5397** · mAP@0.5 0.8677 · 2,051 validation images
**Try** — [Browser demo](https://huggingface.co/spaces/LawrenceBai/boardeye-demo) · [Results board](https://huggingface.co/spaces/LawrenceBai/boardeye-results) · [Model](https://huggingface.co/LawrenceBai/boardeye) · [Code](https://github.com/NextBai/boardeye)

### 03 — ChestEye

**A single-detector budget pushed with a seven-way ensemble.**
A RAD-DINO stage-1 gate plus seven YOLO26l detectors fused by WBF. The submission file stays in the repository for byte-level checks.

**Proof** — private mAP@0.4 **0.274** · public 0.253 · +23% over the single-detector baseline
**Try** — [Results board](https://huggingface.co/spaces/LawrenceBai/chesteye-results) · [Model](https://huggingface.co/LawrenceBai/chesteye) · [Code](https://github.com/NextBai/chesteye)

### 04 — ChestTag

**Fourteen-label chest X-ray classification with 3.08% trainable parameters.**
A frozen RAD-DINO backbone with rank-16 LoRA adapters and an attention-pooling head, trained on NIH ChestX-ray14.

**Proof** — macro AUROC **0.8462** on the official 25,596-image test split
**Try** — [Model](https://huggingface.co/LawrenceBai/chesttag) · [Code](https://github.com/NextBai/chesttag)

### 05 — ChestNote

**Decide whether an abnormality exists before writing a report.**
A 769-parameter gate short-circuits normal films; only studies that pass reach MedGemma for grounded report generation.

**Proof** — structural score **78.0%** · gate-only 76.2% · 132 tests · four failed attempts documented
**Try** — [Gate weights](https://huggingface.co/LawrenceBai/chestnote-gate) · [Code](https://github.com/NextBai/chestnote)

### 06 — SignTalk

**Sign-language recognition you can try in the browser.**
MediaPipe crops the signer and extracts landmarks; MobileNetV3-Large RGB features and the landmark stream feed a BiGRU that returns five candidate words per sliding window. 15-class vocabulary.

**Proof** — **15-Class** sign vocabulary · public Gradio Space, running
**Try** — [Live demo](https://huggingface.co/spaces/LawrenceBai/signtalk) · [Code](https://github.com/NextBai/signtalk)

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

Browse all five topics by category: [English archive](https://nextbai.github.io/en/writing/) · [中文文章索引](https://nextbai.github.io/zh/writing/)

- **2026-12-10** — **Your Model Didn't Forget. It Learned Not to Say It.** — English · [Medium](https://medium.com/@lawrens.pai/your-model-didnt-forget-it-learned-not-to-say-it-00cde6f3a6e4)
- **2026-12-10** — **模型沒有忘記，只是學會不提** — 中文 · [Medium](https://medium.com/@lawrens.pai/%E6%A8%A1%E5%9E%8B%E6%B2%92%E6%9C%89%E5%BF%98%E8%A8%98-%E5%8F%AA%E6%98%AF%E5%AD%B8%E6%9C%83%E4%B8%8D%E6%8F%90-b1c814d0f1e3)
- **2026-12-09** — **Cohere Transcribe 2 vs WhisperX: Same Taiwanese Audio, One Less Tool?** — English · [Medium](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-same-taiwanese-audio-one-less-tool-7067d5578c2f)
- **2026-12-09** — **Cohere Transcribe 2 vs WhisperX：同一段台灣腔音檔，誰能少接一個工具？** — 中文 · [Medium](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-%E5%90%8C%E4%B8%80%E6%AE%B5%E5%8F%B0%E7%81%A3%E8%85%94%E9%9F%B3%E6%AA%94-%E8%AA%B0%E8%83%BD%E5%B0%91%E6%8E%A5%E4%B8%80%E5%80%8B%E5%B7%A5%E5%85%B7-3cc9e473a190)
- **2026-12-07** — **Why Cloudflare Moved Its Post-Quantum Deadline Up by Two Years** — English · [Medium](https://medium.com/@lawrens.pai/why-cloudflare-moved-its-post-quantum-deadline-up-by-two-years-52d3b8fb3209)
- **2026-12-07** — **AI 找到了加密弱點，為什麼 Cloudflare 把遷移提前兩年？** — 中文 · [Medium](https://medium.com/@lawrens.pai/ai-%E6%89%BE%E5%88%B0%E4%BA%86%E5%8A%A0%E5%AF%86%E5%BC%B1%E9%BB%9E-%E7%82%BA%E4%BB%80%E9%BA%BC-cloudflare-%E6%8A%8A%E9%81%B7%E7%A7%BB%E6%8F%90%E5%89%8D%E5%85%A9%E5%B9%B4-5dbaf5f1ea11)
- **2026-12-05** — **Qwen4-35B-A3B: 3B Active, 114 GB of Weights** — English · [Medium](https://medium.com/@lawrens.pai/qwen4-35b-a3b-3b-active-114-gb-of-weights-976443330377)
- **2026-12-05** — **Qwen4-35B-A3B 的 3B 不是 3B** — 中文 · [Medium](https://medium.com/@lawrens.pai/qwen4-35b-a3b-%E7%9A%84-3b-%E4%B8%8D%E6%98%AF-3b-1cc808a39f13)
- **2026-12-03** — **Marine Debris Detection: Three Detectors, One 0.7659** — English · [Medium](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad)
- **2026-12-03** — **34 類海廢偵測：0.7659 之後，我先去修了評估** — 中文 · [Medium](https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9)

## Research

Seven papers, including a TANET 2026 conference paper and three preprints. The publication record uses the legal name **Tung-Chu Bai**.

[Publications](https://nextbai.github.io/en/publications/) · [Google Scholar](https://scholar.google.com/citations?user=9VRL85sAAAAJ) · [ORCID](https://orcid.org/0009-0006-3031-2373) · [OpenReview](https://openreview.net/profile?id=~TUNG-CHU_BAI1)

## Stack

`PyTorch` · `D-FINE` · `RF-DETR` · `YOLO` · `RAD-DINO` · `LoRA` · `Weighted box fusion` · `ONNX Runtime Web` · `Hugging Face Spaces` · `Flask` · `Astro`

## How I work

- Every public number maps to a file, script, model card, or results board.
- Negative results stay in the repository: seven rejected routes in SeaTrash, four failed attempts in ChestNote.
- Fix the evaluation before tuning the model. A score you cannot rerun is a story, not evidence.

## Elsewhere

[Portfolio](https://nextbai.github.io/en/) · [Writing](https://nextbai.github.io/en/writing/) · [Medium](https://medium.com/@lawrens.pai) · [Hugging Face](https://huggingface.co/LawrenceBai) · [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) · [X](https://x.com/Mrwhite1221)

---

<sub>Publication record uses the legal name Tung-Chu Bai (白東衢). Everything else uses Lawrence Bai.</sub>
