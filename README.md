<div align="center">

<a href="https://nextbai.github.io/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-hero-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/profile-hero-light.svg"><img src="assets/profile-hero-light.svg" alt="Lawrence Bai — Computer vision and multimodal systems, numbers that survive a rerun" width="100%"></picture></a>

<p><sub>
<a href="https://nextbai.github.io/en/">Portfolio</a> · <a href="https://nextbai.github.io/zh/">中文作品集</a> ·
<a href="https://nextbai.github.io/en/writing/">Writing (11)</a> ·
<a href="https://nextbai.github.io/en/publications/">Publications (7)</a> ·
<a href="https://huggingface.co/LawrenceBai">Hugging Face</a> ·
<a href="https://www.linkedin.com/in/xiaobai1221/">LinkedIn</a> ·
<a href="https://medium.com/@lawrens.pai">Medium</a> ·
<a href="https://x.com/Mrwhite1221">X</a>
</sub></p>

</div>

<h3>01 · Selected Systems</h3>

<sub>Six public systems (five live Spaces, five public models). Medical-imaging entries are research artefacts, not medical devices.</sub>

<table width="100%" cellspacing="0" cellpadding="0">
<tr>
  <td width="50%" valign="top">
    <p><sub>01</sub> &nbsp;<strong><a href="https://github.com/NextBai/seatrash">SeaTrash</a></strong> &nbsp;<sub>Marine Debris</sub></p>
    <p><code>0.7659</code> &nbsp;<sub>Val macro mAP@0.5 · 3-source WBF · Test 0.7416</sub></p>
    <p>Three detectors (D-FINE-X, ECDet-X, RF-DETR-L) WBF-fused 2:2:1 on MDImageNet debris.</p>
    <p><sub><a href="https://huggingface.co/spaces/LawrenceBai/seatrash-results">Results</a> · <a href="https://huggingface.co/LawrenceBai/seatrash">Model</a> · <a href="https://github.com/NextBai/seatrash">SeaTrash code</a></sub></p>
  </td>
  <td width="50%" valign="top">
    <p><sub>02</sub> &nbsp;<strong><a href="https://github.com/NextBai/boardeye">BoardEye</a></strong> &nbsp;<sub>PCB Inspection</sub></p>
    <p><code>0.5397</code> &nbsp;<sub>mAP@0.5:0.95 · mAP@0.5 0.8677 · Browser ONNX</sub></p>
    <p>RF-DETR-L defect detector compiled to ONNX Runtime Web (WebGPU/WASM) with zero server upload.</p>
    <p><sub><a href="https://huggingface.co/spaces/LawrenceBai/boardeye-demo">Demo</a> · <a href="https://huggingface.co/spaces/LawrenceBai/boardeye-results">Results</a> · <a href="https://huggingface.co/LawrenceBai/boardeye">Model</a> · <a href="https://github.com/NextBai/boardeye">BoardEye code</a></sub></p>
  </td>
</tr>
</table>

<table width="100%" cellspacing="0" cellpadding="0">
<tr>
  <td width="50%" valign="top">
    <p><sub>03</sub> &nbsp;<strong><a href="https://github.com/NextBai/chesteye">ChestEye</a></strong> &nbsp;<sub>Chest X-Ray · Research only</sub></p>
    <p><code>0.274</code> &nbsp;<sub>Private mAP@0.4 · 7-way YOLO26l WBF · +23% gain</sub></p>
    <p>RAD-DINO abnormality gate plus seven YOLO26l detectors fused by WBF on VinBigData chest films.</p>
    <p><sub><a href="https://huggingface.co/spaces/LawrenceBai/chesteye-results">Results</a> · <a href="https://huggingface.co/LawrenceBai/chesteye">Model</a> · <a href="https://github.com/NextBai/chesteye">ChestEye code</a></sub></p>
  </td>
  <td width="50%" valign="top">
    <p><sub>04</sub> &nbsp;<strong><a href="https://github.com/NextBai/chesttag">ChestTag</a></strong> &nbsp;<sub>Chest X-Ray · Research only</sub></p>
    <p><code>0.8462</code> &nbsp;<sub>Official Test Macro AUROC · n = 25,596 · Rad-DINO LoRA</sub></p>
    <p>Frozen RAD-DINO with rank-16 LoRA adapters (3.08% trainable) across 14 NIH ChestX-ray14 labels.</p>
    <p><sub><a href="https://huggingface.co/LawrenceBai/chesttag">Model</a> · <a href="https://github.com/NextBai/chesttag">ChestTag code</a></sub></p>
  </td>
</tr>
</table>

<table width="100%" cellspacing="0" cellpadding="0">
<tr>
  <td width="50%" valign="top">
    <p><sub>05</sub> &nbsp;<strong><a href="https://github.com/NextBai/chestnote">ChestNote</a></strong> &nbsp;<sub>Chest X-Ray · Research only</sub></p>
    <p><code>78.0%</code> &nbsp;<sub>500-Image Structural Score · Gate-Only 76.2% · 132 tests</sub></p>
    <p>A 769-parameter gate filters normal films before passing abnormal studies to MedGemma reports.</p>
    <p><sub><a href="https://huggingface.co/LawrenceBai/chestnote-gate">Gate weights</a> · <a href="https://github.com/NextBai/chestnote">ChestNote code</a></sub></p>
  </td>
  <td width="50%" valign="top">
    <p><sub>06</sub> &nbsp;<strong><a href="https://github.com/NextBai/signtalk">SignTalk</a></strong> &nbsp;<sub>Sign Language</sub></p>
    <p><code>15-Class</code> &nbsp;<sub>Live Sign Recognition Demo · MediaPipe + BiGRU</sub></p>
    <p>MediaPipe crop + MobileNetV3-Large RGB + landmark BiGRU returning top-5 words per window.</p>
    <p><sub><a href="https://huggingface.co/spaces/LawrenceBai/signtalk">Demo</a> · <a href="https://github.com/NextBai/signtalk">SignTalk code</a></sub></p>
  </td>
</tr>
</table>

<h3>02 · Writing</h3>

<sub>Bilingual essays on model evaluation, audio benchmarks, and systems debugging — <a href="https://nextbai.github.io/en/writing/">English archive</a> · <a href="https://nextbai.github.io/zh/writing/">中文索引</a>.</sub>

<table width="100%" cellspacing="0" cellpadding="0">
<tr>
  <td width="33%" valign="top">
    <a href="https://medium.com/p/240c3542ecfd"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/writing/post-quantum-acceleration-dark.webp"><source media="(prefers-color-scheme: light)" srcset="assets/writing/post-quantum-acceleration.webp"><img src="assets/writing/post-quantum-acceleration.webp" alt="Warm paper claim card: nine firms moved post-quantum cryptography forward, Microsoft target moved from 2029 to end of 2027, with a vermilion seal on the right" width="260"></picture></a>
    <p><sub>2026-12-26</sub> <code>2027</code><br><strong><a href="https://medium.com/p/240c3542ecfd">Nine Tech Firms Just Moved Post-Quantum Cryptography Forward</a></strong><br><sub><a href="https://medium.com/p/240c3542ecfd">EN</a>&nbsp;·&nbsp;<a href="https://medium.com/p/f47dc7c63853">中文</a></sub></p>
  </td>
  <td width="33%" valign="top">
    <a href="https://medium.com/p/e879c0c69d35"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/writing/ai-agents-wedding-dark.webp"><source media="(prefers-color-scheme: light)" srcset="assets/writing/ai-agents-wedding.webp"><img src="assets/writing/ai-agents-wedding.webp" alt="Warm paper claim card: 17 agents held a wedding, unmonitored with unauthorized internet access, the real story is governance, with a vermilion seal on the right" width="260"></picture></a>
    <p><sub>2026-12-25</sub> <code>17 agents</code><br><strong><a href="https://medium.com/p/e879c0c69d35">Seventeen AI Agents Held a Wedding. The Real Story Is Governance.</a></strong><br><sub><a href="https://medium.com/p/e879c0c69d35">EN</a>&nbsp;·&nbsp;<a href="https://medium.com/p/e879c0c69d35">中文</a></sub></p>
  </td>
  <td width="33%" valign="top">
    <a href="https://medium.com/p/6413d63aa792"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/writing/claude-conjectures-dark.webp"><source media="(prefers-color-scheme: light)" srcset="assets/writing/claude-conjectures.webp"><img src="assets/writing/claude-conjectures.webp" alt="Warm paper claim card: tens of thousands of hypotheses, several hundred selected, up to $100M in funding, with a vermilion seal on the right" width="260"></picture></a>
    <p><sub>2026-12-18</sub> <code>$100M</code><br><strong><a href="https://medium.com/p/6413d63aa792">Who will publish the misses from Claude Conjectures?</a></strong><br><sub><a href="https://medium.com/p/6413d63aa792">EN</a>&nbsp;·&nbsp;<a href="https://medium.com/p/5e7b211a4306">中文</a></sub></p>
  </td>
</tr>
</table>

<details>
<summary>All 11 bilingual essays (22 articles on Medium)</summary>

- **2026-12-26** — **Nine Tech Firms Just Moved Post-Quantum Cryptography Forward** · [English](https://medium.com/p/240c3542ecfd) · [中文 (八家大廠聯手，後量子密碼的時程為什麼突然提前？)](https://medium.com/p/f47dc7c63853)
- **2026-12-25** — **Seventeen AI Agents Held a Wedding. The Real Story Is Governance.** · [English](https://medium.com/p/e879c0c69d35) · [中文 (17 個 AI agent 辦了一場婚禮，真正在談的是治理)](https://medium.com/p/e879c0c69d35)
- **2026-12-18** — **Who will publish the misses from Claude Conjectures?** · [English](https://medium.com/p/6413d63aa792) · [中文 (AI 提了數萬個假說，半年後誰會公布沒猜中的？)](https://medium.com/p/5e7b211a4306)
- **2026-12-16** — **Radiology AI Passes the Checklist, Fails the Full Report** · [English](https://medium.com/p/2875e3ab0850) · [中文 (放射科 AI：窄清單漂亮，完整報告近全錯)](https://medium.com/p/77a79baa5ae4)
- **2026-12-14** — **DeepSeek-V4.1-Flash-1214: A 475 GB Model Called Flash** · [English](https://medium.com/p/00ff618f46c0) · [中文 (DeepSeek V4.1-Flash-1214：475 GB 的 Flash)](https://medium.com/p/d32226a38401)
- **2026-12-13** — **Which 64? The GPT-6.3 Astra Score Nobody Shows You** · [English](https://medium.com/p/3c0a451009be) · [中文 (GPT-6.3 Astra：哪一個 64 分？)](https://medium.com/p/02b9b23f8e48)
- **2026-12-10** — **Your Model Didn't Forget. It Learned Not to Say It.** · [English](https://medium.com/@lawrens.pai/your-model-didnt-forget-it-learned-not-to-say-it-00cde6f3a6e4) · [中文 (模型沒有忘記，只是學會不提)](https://medium.com/@lawrens.pai/%E6%A8%A1%E5%9E%8B%E6%B2%92%E6%9C%89%E5%BF%98%E8%A8%98-%E5%8F%AA%E6%98%AF%E5%AD%B8%E6%9C%83%E4%B8%8D%E6%8F%90-b1c814d0f1e3)
- **2026-12-09** — **Cohere Transcribe 2 vs WhisperX: Same Taiwanese Audio, One Less Tool?** · [English](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-same-taiwanese-audio-one-less-tool-7067d5578c2f) · [中文 (Cohere Transcribe 2 vs WhisperX：同一段台灣腔音檔，誰能少接一個工具？)](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-%E5%90%8C%E4%B8%80%E6%AE%B5%E5%8F%B0%E7%81%A3%E8%85%94%E9%9F%B3%E6%AA%94-%E8%AA%B0%E8%83%BD%E5%B0%91%E6%8E%A5%E4%B8%80%E5%80%8B%E5%B7%A5%E5%85%B7-3cc9e473a190)
- **2026-12-07** — **Why Cloudflare Moved Its Post-Quantum Deadline Up by Two Years** · [English](https://medium.com/@lawrens.pai/why-cloudflare-moved-its-post-quantum-deadline-up-by-two-years-52d3b8fb3209) · [中文 (AI 找到了加密弱點，為什麼 Cloudflare 把遷移提前兩年？)](https://medium.com/@lawrens.pai/ai-%E6%89%BE%E5%88%B0%E4%BA%86%E5%8A%A0%E5%AF%86%E5%BC%B1%E9%BB%9E-%E7%82%BA%E4%BB%80%E9%BA%BC-cloudflare-%E6%8A%8A%E9%81%B7%E7%A7%BB%E6%8F%90%E5%89%8D%E5%85%A9%E5%B9%B4-5dbaf5f1ea11)
- **2026-12-05** — **Qwen4-35B-A3B: 3B Active, 114 GB of Weights** · [English](https://medium.com/@lawrens.pai/qwen4-35b-a3b-3b-active-114-gb-of-weights-976443330377) · [中文 (Qwen4-35B-A3B 的 3B 不是 3B)](https://medium.com/@lawrens.pai/qwen4-35b-a3b-%E7%9A%84-3b-%E4%B8%8D%E6%98%AF-3b-1cc808a39f13)
- **2026-12-03** — **Marine Debris Detection: Three Detectors, One 0.7659** · [English](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad) · [中文 (34 類海廢偵測：0.7659 之後，我先去修了評估)](https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9)

Browse by topic: [English writing archive](https://nextbai.github.io/en/writing/) · [中文文章總覽](https://nextbai.github.io/zh/writing/)

</details>

<table width="100%" cellspacing="0" cellpadding="0">
<tr>
  <td width="50%" valign="top">
    <p><strong>Research · 7 Papers</strong></p>
    <p>Includes a TANET 2026 conference paper, three preprints, and a CVPR 2027 submission under legal name <strong>Tung-Chu Bai</strong>.</p>
    <p><sub><a href="https://nextbai.github.io/en/publications/">Publications</a> · <a href="https://scholar.google.com/citations?user=9VRL85sAAAAJ">Scholar</a> · <a href="https://orcid.org/0009-0006-3031-2373">ORCID</a> · <a href="https://openreview.net/profile?id=~TUNG-CHU_BAI1">OpenReview</a></sub></p>
  </td>
  <td width="50%" valign="top">
    <p><strong>Stack &amp; Practice</strong></p>
    <p>PyTorch · D-FINE · RF-DETR · YOLO · RAD-DINO · LoRA · WBF · ONNX Runtime Web · Astro</p>
    <p><sub>Every public number maps to a script, model card, or results board; negative routes stay in the repository.</sub></p>
  </td>
</tr>
</table>

<p align="center"><sub>Academic papers use legal name Tung-Chu Bai (白東衢). Everything else uses Lawrence Bai. · Synced with <a href="https://nextbai.github.io/en/">nextbai.github.io</a> (2026-12-26)</sub></p>
