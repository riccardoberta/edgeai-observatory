# Weekly Digest — 2026-11-29

This digest covers submissions from 22 to 29 November 2026 (the arXiv listing for the week reaches 25 November; later submissions had not yet been announced at run time). The strongest item is Pando, from Marian Verhelst's group, which removes the block-size cap on parallel-drafter speculative decoding and reports a 5.3x speed-up and 4.2x energy reduction over autoregressive decoding on an edge device, together with a roofline normalisation that shows the best configurations stay memory-bound on every edge device modelled. It is joined by MixFold, which runs 3-bit and 2-bit LLM weights with native integer operations on the Qualcomm Hexagon NPU by aligning mixed precision to matrix-unit tiles, by a subject-level benchmark showing that NVFP4 with FP8 first and last layers brings 4-bit EEG sleep staging within 0.5 pp of FP32 without retraining, and by a pre-registered study showing that INT8 conversions through four mainstream converters keep accuracy while flipping more than 1% of individual decisions, with a probe set that catches it before deployment. Touches [[Generative_EdgeAI]], [[NPU]], [[Quantization]], [[Biosignals]], [[ONNX_Runtime]], [[ExecuTorch]] and [[TensorFlow_Lite_Micro]].

Selection used an arXiv advanced search over the week (137 results across cs and eess for microcontroller / TinyML / on-device / edge-device / edge-inference / edge-AI terms in the abstract, cross-lists included), with eleven abstract pages read in full. No full text was read for any item.

---

## 1. Pando: Noise-Coupled Parallel Draft Trees for Efficient Edge Speculative Decoding

**Source:** arXiv:2611.32269 (cs.LG) — submitted 24 Nov 2026.
**Authors:** Joren Dumoulin, Hyoukjun Kwon, Subhankar Pal, Steven Li, Vignesh Vivekraja, Marian Verhelst
**Link:** https://arxiv.org/abs/2611.32269

**Why it matters:** On-device LLM decoding is memory-bound: each token reloads the model while compute sits idle. Speculative decoding is the main way to spend that idle compute, and this paper turns it into an edge-specific design problem with an explicit cost model rather than a GPU technique ported down. Its observation that the best configurations remain memory-bound on every edge device modelled, so more compute does not reduce latency, is a useful hardware-design statement for the [[Generative_EdgeAI]] and [[NPU]] threads.

**Technical summary:** Parallel drafters (DFlash, DSpark) propose a whole block of draft tokens in one forward pass but are deployed as chains capped by the trained block size, leaving verification budget unused. Pando builds dynamic draft trees on top of a parallel drafter. Its noise-coupled pruning draws the target model's sampling noise before drafting and ranks candidate branches under that noise, so the tree keeps the branches the target will actually sample; this is lossless, needs no retraining and no extra model pass, and raises acceptance length by up to 8.4% on Qwen3-8B. To compare configurations across hardware, the authors normalise an operator-level roofline to autoregressive decoding, reducing each platform to its ridge point. On a representative edge device a 16-node tree gives 5.3x speed-up and 4.2x energy reduction over autoregressive decoding, 25% faster than DSpark's released chain, and 27% faster and 72% more energy-efficient than an EAGLE-3 tree.

**Novelty assessment:** Moderate-to-high. Draft trees and parallel drafters exist separately; noise-coupled pruning and the ridge-point normalisation are new as far as the abstract shows. Caveats: the abstract does not name the "representative edge device", and the cross-hardware results are modelled rather than measured on every platform. Read at abstract level only; Google Scholar also surfaced it (step 4), four days after posting.

**Relevance score:** 4/5 — the strongest edge-LLM decoding item this autumn, from a leading embedded-hardware group, with a reusable analysis method (ridge-point normalisation).

---

## 2. MixFold: Sub-4-Bit Mixed-Precision LLM Inference via Output-Channel Grouping on Mobile NPUs

**Source:** arXiv:2611.26976 (cs.AI) — v1 submitted 20 Nov 2026, v3 24 Nov 2026.
**Authors:** Vinnam Kim, Seong Hoon Seo, Junhan Kim, Jaeseong You, An Chen
**Link:** https://arxiv.org/abs/2611.26976

**Why it matters:** It states precisely why fewer bits do not automatically mean faster decoding on an NPU: the matrix units support only a few native integer datatypes, converting other weight formats on the vector unit can cancel the gain, and each matrix-unit tile can use only one datatype. The method is designed around those constraints rather than around accuracy alone, which is the same "the accelerator's datatype and operator set decide deployability" pattern the Observatory is tracking at the MCU-NPU tier.

**Technical summary:** MixFold executes 3-bit and perfectly symmetric 2-bit weights with native integer operations, without expanding weights to wider datatypes during decoding. Mixed precision is assigned to output-channel groups aligned with the matrix-unit tiles, giving finer-than-layer assignment without disrupting matrix-unit execution. Compared with the llama.cpp Hexagon backend on the Hexagon NPU of a Snapdragon 8 Elite Gen 5, across the Qwen3 family, it reaches comparable or higher accuracy at matched bits per weight while decoding 1.16–1.41x faster and producing 1.5–4.3x more tokens per joule.

**Novelty assessment:** Moderate. Mixed-precision LLM quantization is crowded; the contribution is the tile-aligned grouping and native low-bit execution on a commercial NPU, with a measured baseline. Smartphone tier rather than MCU. No code is mentioned in the abstract. Read at abstract level only.

**Relevance score:** 4/5 — concrete, measured [[Quantization]]/[[NPU]] co-design with energy per token reported; supports an existing ready-for-review candidate.

---

## 3. Is 4 Bits Enough for EEG Sleep Staging? A Subject-Level Benchmark of MXFP4, NVFP4 and FP8

**Source:** arXiv:2611.31436 (cs.LG) — submitted 23 Nov 2026.
**Authors:** Emese Batizi, Hossein Valavi
**Link:** https://arxiv.org/abs/2611.31436

**Why it matters:** Block-scaled 4-bit formats (MXFP4, NVFP4) are arriving in edge accelerators, but almost all evidence on them comes from LLMs. This is a careful [[Biosignals]] study with subject-wise cross-validation, multiple seeds and per-subject paired statistics, and it gives a cheap, retraining-free recipe for wearable sleep staging. Its finding that 4-bit losses concentrate on the same subjects across architectures matters for clinical deployment, where average accuracy can hide who is harmed.

**Technical summary:** Thirteen post-training quantization configurations, from FP16 to MXFP4 and NVFP4, were tested for five-stage sleep staging from single-channel Fpz-Cz EEG on Sleep-EDF-78 with value-exact emulation. All 8- and 16-bit formats stay within 0.45 pp of FP32 Macro-F1. With 4-bit weights and activations, an epoch-wise CNN loses 1.98–3.04 pp and a temporal-context network at most 1.19 pp. NVFP4 beats MXFP4 at equal block size. The first layer, which quantizes the raw EEG, is the most sensitive; keeping the first and last layers in FP8 brings both 4-bit formats within 0.48 pp of FP32 for at most 2.1% extra weight storage, equivalent to QAT within an exploratory 1-pp margin. 4-bit losses fall on the same subjects across architectures (Spearman 0.69–0.79) and reduce N3 recall most. On Sleep-EDF-20 the NVFP4 recipe holds (within 0.25 pp), but under MXFP4 the architecture ranking reverses and the FP8 first/last layers do not fully recover two of three models.

**Novelty assessment:** Moderate on method (PTQ benchmarking), high on rigour and on the per-subject analysis. All results are emulated; no hardware latency or energy is reported. Read at abstract level only.

**Relevance score:** 4/5 — directly usable for wearable [[Biosignals]] work and for teaching how to evaluate [[Quantization]] beyond averages; good Master's thesis material.

---

## 4. One Checkpoint, Four Converters: Per Input Disagreement After On Device Conversion and a Probe Set That Catches It

**Source:** arXiv:2611.29661 (cs.LG) — submitted 22 Nov 2026; also archived on Zenodo (doi:10.5281/zenodo.24433993).
**Author:** Sharven Rane
**Link:** https://arxiv.org/abs/2611.29661

**Why it matters:** Converted models usually ship once top-1 accuracy matches the source. This paper shows that matching accuracy can hide many changed decisions, that the converter, its INT8 recipe and even the calibration draw each move them, and that a small probe set chosen in advance detects the problem. It extends last week's finding (on-chip INT8 outputs differing from reference kernels) from microcontroller kernels to the mainstream conversion toolchains.

**Technical summary:** Five public checkpoints (four ImageNet classifiers and a sentiment model) were converted with the documented FP32 and INT8 recipes of [[ExecuTorch]], LiteRT, [[ONNX_Runtime]] and TensorRT, and every top-1 decision was compared with the PyTorch source on 7,854 images and 1,938 sentences. All 34 strict FP32 conversions reproduce every decision. Each of the four vision INT8 recipes that keep accuracy equivalent flips more than 1% of decisions; ONNX Runtime static INT8 flips 4.07% (95% CI 3.65–4.53) of ResNet-50 decisions while accuracy moves by −0.15 points, and two builds from different calibration draws disagree on 3.44%. Flipped inputs are those the source model barely decides (AUROC of source margin 0.90–0.97 on ResNet-50). A pre-registered claim that this holds for every recipe fails on the two mobile networks, where INT8 breaks accuracy outright. A probe set of the 200 training inputs with the smallest source margin, chosen before any conversion, flags all 40 vision stacks and all 6 text stacks that flip at least 0.5% of decisions, and none of the exact FP32 conversions.

**Novelty assessment:** Moderate. Decision-level disagreement after quantization is known in principle; the systematic cross-converter measurement, the calibration-draw effect and the simple margin-based probe set are useful and practical. Single author, 6 pages; desktop/server runtimes rather than MCU runtimes. Read at abstract level only.

**Relevance score:** 3/5 — a ready-to-adopt validation practice for any deployment pipeline in the lab.

---

## Also noted this week (not selected, kept for provenance)

- **Time Series Foundation Models on the Edge** — arXiv:2611.30404 (Pichler, Podest, Klambauer, Hochreiter; NeurIPS 2026 TS-LIMITS workshop). Abstract read: nine TSFM configurations tested for incremental refresh on streams of up to one million steps; KV caches make latency and memory grow linearly; only TiRex-2 meets all three requirements (refresh in 120 ms on a Raspberry Pi 5, constant latency, energy and memory). Relevant to [[Predictive_Maintenance]] / [[Industrial_IoT]] forecasting at the edge. https://arxiv.org/abs/2611.30404
- **MixMoMo: Mixed-Precision GPU–NPU Execution of Extra-Large MoE on Mobile Devices** — arXiv:2611.33981 (Zou et al.). Abstract read: expert bit-width assignment from offline profiles plus runtime risk estimates, precision-structured GPU/NPU expert allocation, HVX-parallel dequantization; 3.72x decoding speed-up over uniform Q4_0. [[MoE_Edge_LLM_Serving]]. https://arxiv.org/abs/2611.33981
- **Any-Rate: Half-Bit Multi-Precision LLM Quantization with Coded Bit-Planes** — arXiv:2611.34402 (Lee et al.). Abstract read: 2–8 bits from one checkpoint in half-bit steps via extended-Hamming-coded bit-planes; 69% of FP16 accuracy at 2 bits; code available; energy only from an LPDDR model. https://arxiv.org/abs/2611.34402
- **Toward Energy-Efficient and Low-Power Arrhythmia Detection for Wearable Devices** — arXiv:2607.14747 v2 (Bulten et al.). Abstract read: approximate multipliers and reduced precision in a synthesized ECG classifier; 3.07 µW at 12 kHz (64.9% below the reference design) at 93.7% accuracy on MIT-BIH. Synthesis only. [[Biosignals]]. https://arxiv.org/abs/2607.14747
- **Decoupling the clocks of learning and computing in spiking neural networks (ChronoProp)** — arXiv:2611.34381 (Pagkalos, Poirazi). Abstract read: weight updates from binned spike counts instead of BPTT; about 3x less training time and 20x less memory, more tolerant of simulated hardware defects. Context for neuromorphic training. https://arxiv.org/abs/2611.34381
- **SoK: When FL Clients Cannot Train — Delegated Federated Learning for IoT** — arXiv:2611.34876 (Alkharsh et al.). Abstract read: audit of 29 systems; privacy, attribution and residual owner cost are rarely established over the same delegated transition; Raspberry Pi case studies. [[Federated_Learning]] / Security branch. https://arxiv.org/abs/2611.34876
- Listing-level only: **Edge-AI condition monitoring for a dairy rotary valve** (arXiv:2611.34563, [[Predictive_Maintenance]]), **FedTumor-IoMT** (arXiv:2611.32952), **Wi-Fi edge intelligence with low-power IoT cameras** (arXiv:2611.32517), **Harvesting Apple's Orchard: security analysis of on-device CoreML models** (arXiv:2611.31688), **MobileGrail** compact on-device guardrails (arXiv:2611.29847), **One UWB Radar, Many Views** for HAR (arXiv:2611.30033).
- **Search coverage this cycle:** arXiv via the advanced search described above. The `site:` WebSearch queries for IEEE Xplore, ACM DL, MDPI, ScienceDirect and SpringerLink (one query each) again returned almost entirely arXiv, preprint and aggregator pages and no new dated publisher items; this is thin coverage, not evidence of absence. **Google Scholar ran** through Claude in Chrome with four date-sorted queries (Frameworks / Applications / Algorithms / Security branches: INT8 conversion disagreement on-device; EEG sleep staging quantization wearable; speculative decoding edge energy; TinyML security on microcontrollers). The only result from the past week was Pando (item 1); older hits noted but not evaluated include Edge-Drafter (energy-constrained speculative decoding, ResearchGate, about a month old), EdgeXpert (arXiv:2608.05303), PanLUNA (edge biosignal model on a RISC-V MCU) and a Sensors 2026 paper on security-by-design for TinyML. No institutional full-text check was performed.

---

## Signals for the knowledge base

- **Restricted operator sets / native datatypes on NPUs** (`restricted-operator-set-codesign-mcu-npu`, already `ready_for_review`): MixFold shows the same constraint at the Hexagon matrix-unit level for LLM weights: only a few native integer datatypes, one datatype per tile, and format conversion on the vector unit erasing the gain. A further unrelated group, smartphone tier like DCM-SAM. Evidence appended; status unchanged.
- **Pre-deployment prediction of quantization damage** (`predeployment-quantization-degradation-prediction`, `watching`): the converter study's margin-based probe set, chosen before conversion, catches every INT8 stack that flips at least 0.5% of decisions. This is a cheap pre-deployment detector from a fifth unrelated group, though single-author, preprint and on desktop/server runtimes, so it does not yet meet the candidate's own bar (MCU/NPU validation or a peer-reviewed positive result). Evidence appended; status unchanged.
- Not a candidate: Pando and MixMoMo belong to the already-promoted Generative EdgeAI material and the existing MoE edge-serving concept; the EEG 4-bit study is a single strong data point for [[Quantization]] in [[Biosignals]] and is recorded here only.

Strongest candidate for a `02_Papers/` deep-analysis record: item 1 (Pando), for its cross-hardware roofline method; item 3 is a good choice if the lab's interest is wearable biosignals.

---

## Suggested thesis / research hooks

- **Speculative decoding on an MCU-class NPU:** apply Pando's ridge-point analysis to a small language model on an STM32N6 or a GAP9-class device and test whether the "always memory-bound" conclusion still holds at that tier.
- **NVFP4 / FP8 recipe on real hardware:** port the "FP8 first and last layers, NVFP4 elsewhere" sleep-staging recipe to an accelerator with native MX/NV FP4 support (or an INT4 equivalent on Cortex-M) and measure energy per epoch alongside per-subject accuracy.
- **Probe-set conformance for TinyML converters:** repeat the four-converter study for TFLite Micro, CMSIS-NN, microTVM and a vendor NPU toolchain, and test whether a smallest-margin probe set also catches decision flips on MCU kernels (combining this week's item 4 with last week's INT8 conformance hook).
