# Lawrence Bai

CS master's student at National Taiwan Ocean University. I build and evaluate computer-vision systems — marine-debris detection, PCB inspection, chest X-ray analysis, sign-language recognition — and care whether the numbers survive a rerun.

海大資工所碩士生，做電腦視覺與多模態系統；每個公開數字都盡量對得到一個檔案或腳本。

**Portfolio:** [nextbai.github.io](https://nextbai.github.io/en/) · **Writing:** [Medium](https://medium.com/@lawrens.pai) · **Models:** [Hugging Face](https://huggingface.co/LawrenceBai) · **LinkedIn:** [xiaobai1221](https://www.linkedin.com/in/xiaobai1221/)

## Selected work

| Project | What it is | Result |
| --- | --- | --- |
| [seatrash-marine-debris](https://github.com/NextBai/seatrash-marine-debris) | 34-class marine-debris detection; D-FINE-X, ECDet-X, RF-DETR-L fused with weighted box fusion at 2:2:1 | val macro mAP@0.5 **0.7659**; test submission 0.7416315; 1,000-replicate bootstrap CI [+0.0019, +0.0122] |
| [pcb-defect-detection](https://github.com/NextBai/pcb-defect-detection) | 9-class PCB surface-defect detection with RF-DETR-L; Flask API and a browser demo | mAP@0.5:0.95 **0.5397**; ONNX Runtime Web (WebGPU/WASM), no image upload |
| [vinbigdata-cxr-detection](https://github.com/NextBai/vinbigdata-cxr-detection) | Chest X-ray abnormality detection; RAD-DINO gate plus seven YOLO26l detectors fused by WBF | private **0.274** / public 0.253; submission CSV kept in-repo |
| [chest-xray-radlora](https://github.com/NextBai/chest-xray-radlora) | 14-label chest X-ray classification; frozen RAD-DINO with rank-16 LoRA | macro AUROC **0.8462** on the official 25,596-image test split |
| [cxr-grounded-report](https://github.com/NextBai/cxr-grounded-report) | Detect-then-generate chest X-ray report pipeline with a gate before generation | gate val AUC 0.9826; four failed attempts documented |
| [SignAR](https://github.com/NextBai/SignAR) | Sign-language video recognition and translation; MediaPipe + ResNet + BiGRU + LLM | 15-word vocabulary; [live demo](https://huggingface.co/spaces/LawrenceBai/SignAR) |

## Writing

- **Marine Debris Detection: Three Detectors, One 0.7659** — English, Medium: https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad
- **34 類海廢偵測：0.7659 之後，我先去修了評估** — 中文, Medium: https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9

## How I work

- Every public number maps to a file, script, model card, or results board.
- Negative results stay in the repository. Seven rejected routes are documented in SeaTrash; four failed attempts in the CXR report project.
- Fix the evaluation before tuning the model. A score you cannot rerun is a story, not evidence.

## Elsewhere

- [Portfolio site](https://nextbai.github.io/en/) — bilingual project pages, publications, timeline
- [Medium](https://medium.com/@lawrens.pai) — AI tools, research notes, paper notes
- [Hugging Face](https://huggingface.co/LawrenceBai) — models, weights, Spaces
- [Google Scholar](https://scholar.google.com/citations?user=9VRL85sAAAAJ) · [ORCID](https://orcid.org/0009-0006-3031-2373) · [OpenReview](https://openreview.net/profile?id=~TUNG-CHU_BAI1)
- [LinkedIn](https://www.linkedin.com/in/xiaobai1221/) · [X](https://x.com/Mrwhite1221)

---

<sub>Publication record uses the legal name Tung-Chu Bai (白東衢). Everything else uses Lawrence Bai.</sub>