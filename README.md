<a href="https://nextbai.github.io/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-hero-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/profile-hero-light.svg"><img src="assets/profile-hero-light.svg" alt="Lawrence Bai — Computer vision and agent memory" width="100%"></picture></a>

[Portfolio](https://nextbai.github.io/en/) · [中文作品集](https://nextbai.github.io/zh/) · [Publications](https://nextbai.github.io/en/publications/) · [Hugging Face](https://huggingface.co/LawrenceBai) · [LinkedIn](https://www.linkedin.com/in/xiaobai1221/)

I'm **Lawrence Bai (白東衢)**, a computer science master's student at National Taiwan Ocean University. I build vision systems and study how AI agents use evidence over time.

### What should an agent remember when the evidence changes?

Suppose I correct a project deadline today. Tomorrow, the agent should use the new date. If I ask why we made a decision last week, it should still be able to show me the old one.

My current research asks how to keep both answers traceable to their sources. I use the same principle in computer vision: a score is only useful if someone else can reproduce it.

## Selected work

### [SeaTrash](https://github.com/NextBai/seatrash) · Marine debris detection

Three detectors, 34 classes of marine debris. My part of the team project covered training, merging predictions and checking the evaluator. On MDImageNet, the ensemble scored **0.7659** validation macro mAP@0.5 and **0.7416** on the competition test set.

[Results](https://huggingface.co/spaces/LawrenceBai/seatrash-results) · [Model](https://huggingface.co/LawrenceBai/seatrash) · [Code DOI](https://doi.org/10.5281/zenodo.25675392) · [How I checked the score](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad)

### [BoardEye](https://github.com/NextBai/boardeye) · Circuit board inspection

Try the nine-class defect detector with a board image. ONNX Runtime Web runs the model in your browser, so the image stays on your device. The RF-DETR-L model scored **0.5397 mAP@0.5:0.95**.

[Demo](https://huggingface.co/spaces/LawrenceBai/boardeye-demo) · [Results](https://huggingface.co/spaces/LawrenceBai/boardeye-results) · [Model](https://huggingface.co/LawrenceBai/boardeye) · [Code DOI](https://doi.org/10.5281/zenodo.25675514)

### [SignTalk](https://github.com/NextBai/signtalk) · Sign recognition

The [live demo](https://huggingface.co/spaces/LawrenceBai/signtalk) combines video frames with hand landmarks to rank five candidate signs from a 15-class vocabulary.

### [Avatar Live](https://github.com/NextBai/realtime-translator-avatar-live) · Speech translation

Hold a key to speak, then release it to translate into one of 16 languages. The [archived source code](https://doi.org/10.5281/zenodo.25675243) includes the browser audio pipeline and offline tests.

<details>
<summary><strong>Chest X-ray research</strong> · Detection, classification and reporting</summary>

These are research artefacts, not medical devices.

- **[ChestEye](https://github.com/NextBai/chesteye)** combines a RAD-DINO gate with seven detectors on VinBigData. Private mAP@0.4 was **0.274**. [Results](https://huggingface.co/spaces/LawrenceBai/chesteye-results) · [Model](https://huggingface.co/LawrenceBai/chesteye)
- **[ChestTag](https://github.com/NextBai/chesttag)** uses LoRA adapters for 14 labels on NIH ChestX-ray14. Macro AUROC was **0.8462** on 25,596 test images. [Model](https://huggingface.co/LawrenceBai/chesttag)
- **[ChestNote](https://github.com/NextBai/chestnote)** tests a 769-parameter gate before report generation. On 500 images, the structural score was **78.0%** against a gate-only baseline of **76.2%**. [Gate weights](https://huggingface.co/LawrenceBai/chestnote-gate)

</details>

## Writing

I write in [English](https://nextbai.github.io/en/writing/) and [繁體中文](https://nextbai.github.io/zh/writing/) about what model evaluations can tell us and what they leave out.

- [Your Model Didn't Forget. It Learned Not to Say It.](https://medium.com/@lawrens.pai/your-model-didnt-forget-it-learned-not-to-say-it-00cde6f3a6e4) · [中文](https://medium.com/@lawrens.pai/%E6%A8%A1%E5%9E%8B%E6%B2%92%E6%9C%89%E5%BF%98%E8%A8%98-%E5%8F%AA%E6%98%AF%E5%AD%B8%E6%9C%83%E4%B8%8D%E6%8F%90-b1c814d0f1e3)
- [Seventeen AI Agents Held a Wedding. The Real Story Is Governance.](https://medium.com/p/e879c0c69d35) · [中文](https://medium.com/p/3058011c308d)
- [Radiology AI Passes the Checklist, Fails the Full Report](https://medium.com/p/2875e3ab0850) · [中文](https://medium.com/p/77a79baa5ae4)

<details>
<summary>Browse the essay archive · English and 繁體中文</summary>

- **2026-12-28** — **When Pushed Back, AI Gives Up the Right Answer: All 13 Models Folded** · [English](https://medium.com/p/556407a4ac25) · [中文 (AI 被反駁後就放棄正確答案：13 個模型全數翻盤)](https://medium.com/p/bde4b6575ae1)
- **2026-12-27** — **Someone in Taiwan Noticed Your Work** · [English](https://medium.com/p/df0c597bf8a7) · [中文 (在遙遠的台灣，有人看見了你的努力)](https://medium.com/p/1275655d6915)
- **2026-12-26** — **Nine Tech Firms Just Moved Post-Quantum Cryptography Forward** · [English](https://medium.com/p/240c3542ecfd) · [中文 (九家大廠聯手，後量子密碼的時程為什麼突然提前？)](https://medium.com/p/f47dc7c63853)
- **2026-12-25** — **Seventeen AI Agents Held a Wedding. The Real Story Is Governance.** · [English](https://medium.com/p/e879c0c69d35) · [中文 (17 個 AI agent 辦了一場婚禮，真正在談的是治理)](https://medium.com/p/3058011c308d)
- **2026-12-18** — **Who will publish the misses from Claude Conjectures?** · [English](https://medium.com/p/6413d63aa792) · [中文 (AI 提了數萬個假說，半年後誰會公布沒猜中的？)](https://medium.com/p/5e7b211a4306)
- **2026-12-16** — **Radiology AI Passes the Checklist, Fails the Full Report** · [English](https://medium.com/p/2875e3ab0850) · [中文 (放射科 AI：窄清單漂亮，完整報告近全錯)](https://medium.com/p/77a79baa5ae4)
- **2026-12-15** — **Google ATLAS 2.0: 9 in 10 AI Chats Aren’t About Work** · [English](https://medium.com/p/26c3fdee6a76) · [中文 (Google ATLAS 2.0：6,000 萬筆 AI 對話，近九成不在工作)](https://medium.com/p/ccbd415350cc)
- **2026-12-14** — **DeepSeek-V4.1-Flash-1214: A 475 GB Model Called Flash** · [English](https://medium.com/p/00ff618f46c0) · [中文 (DeepSeek V4.1-Flash-1214：475 GB 的 Flash)](https://medium.com/p/d32226a38401)
- **2026-12-13** — **Which 64? The GPT-6.3 Astra Score Nobody Shows You** · [English](https://medium.com/p/3c0a451009be) · [中文 (GPT-6.3 Astra：哪一個 64 分？)](https://medium.com/p/02b9b23f8e48)
- **2026-12-10** — **Your Model Didn't Forget. It Learned Not to Say It.** · [English](https://medium.com/@lawrens.pai/your-model-didnt-forget-it-learned-not-to-say-it-00cde6f3a6e4) · [中文 (模型沒有忘記，只是學會不提)](https://medium.com/@lawrens.pai/%E6%A8%A1%E5%9E%8B%E6%B2%92%E6%9C%89%E5%BF%98%E8%A8%98-%E5%8F%AA%E6%98%AF%E5%AD%B8%E6%9C%83%E4%B8%8D%E6%8F%90-b1c814d0f1e3)
- **2026-12-09** — **Cohere Transcribe 2 vs WhisperX: Same Taiwanese Audio, One Less Tool?** · [English](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-same-taiwanese-audio-one-less-tool-7067d5578c2f) · [中文 (Cohere Transcribe 2 vs WhisperX：同一段台灣腔音檔，誰能少接一個工具？)](https://medium.com/@lawrens.pai/cohere-transcribe-2-vs-whisperx-%E5%90%8C%E4%B8%80%E6%AE%B5%E5%8F%B0%E7%81%A3%E8%85%94%E9%9F%B3%E6%AA%94-%E8%AA%B0%E8%83%BD%E5%B0%91%E6%8E%A5%E4%B8%80%E5%80%8B%E5%B7%A5%E5%85%B7-3cc9e473a190)
- **2026-12-07** — **Why Cloudflare Moved Its Post-Quantum Deadline Up by Two Years** · [English](https://medium.com/@lawrens.pai/why-cloudflare-moved-its-post-quantum-deadline-up-by-two-years-52d3b8fb3209) · [中文 (AI 找到了加密弱點，為什麼 Cloudflare 把遷移提前兩年？)](https://medium.com/@lawrens.pai/ai-%E6%89%BE%E5%88%B0%E4%BA%86%E5%8A%A0%E5%AF%86%E5%BC%B1%E9%BB%9E-%E7%82%BA%E4%BB%80%E9%BA%BC-cloudflare-%E6%8A%8A%E9%81%B7%E7%A7%BB%E6%8F%90%E5%89%8D%E5%85%A9%E5%B9%B4-5dbaf5f1ea11)
- **2026-12-05** — **Qwen4-35B-A3B: 3B Active, 114 GB of Weights** · [English](https://medium.com/@lawrens.pai/qwen4-35b-a3b-3b-active-114-gb-of-weights-976443330377) · [中文 (Qwen4-35B-A3B 的 3B 不是 3B)](https://medium.com/@lawrens.pai/qwen4-35b-a3b-%E7%9A%84-3b-%E4%B8%8D%E6%98%AF-3b-1cc808a39f13)
- **2026-12-03** — **Marine Debris Detection: Three Detectors, One 0.7659** · [English](https://medium.com/@lawrens.pai/marine-debris-detection-three-detectors-one-0-7659-16fbc67ed6ad) · [中文 (34 類海廢偵測：0.7659 之後，我先去修了評估)](https://medium.com/@lawrens.pai/34-%E9%A1%9E%E6%B5%B7%E5%BB%A2%E5%81%B5%E6%B8%AC-0-7659-%E4%B9%8B%E5%BE%8C-%E6%88%91%E5%85%88%E5%8E%BB%E4%BF%AE%E4%BA%86%E8%A9%95%E4%BC%B0-316600ec33c9)

Browse by topic: [English writing archive](https://nextbai.github.io/en/writing/) · [中文文章總覽](https://nextbai.github.io/zh/writing/)

</details>

## Research & contact

I publish as **Tung-Chu Bai**. My [publication list](https://nextbai.github.io/en/publications/) distinguishes conference papers, preprints and submissions.

[Google Scholar](https://scholar.google.com/citations?user=9VRL85sAAAAJ) · [ORCID](https://orcid.org/0009-0006-3031-2373) · [OpenReview](https://openreview.net/profile?id=~TUNG-CHU_BAI1) · [Medium](https://medium.com/@lawrens.pai) · [X](https://x.com/Mrwhite1221)
