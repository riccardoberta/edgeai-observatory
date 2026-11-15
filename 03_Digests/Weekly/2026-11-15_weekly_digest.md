# Weekly Digest — 2026-11-15

This digest covers submissions from 8 to 15 November 2026. The strongest item is a fabricated 28 nm CNN training accelerator that fits on-device training inside a 95 KB on-chip SRAM budget, the clearest silicon-level data point so far for the Observatory's "resource-accounted on-device training" thread. It is joined by a Jetson-tier LLM paper arguing that edge LLM serving is bound by memory capacity on one board and memory bandwidth on the next, a cross-platform microcontroller study of continual acoustic anomaly detection with on-device prototype updates, and an STM32H747 closed-loop neural interface with sub-millisecond on-device decoding. Touches [[On-device_Learning]], [[Continual_Learning]], [[Pruning]], [[Quantization]], [[Compression]], [[Generative_EdgeAI]], [[Predictive_Maintenance]], [[Industrial_IoT]], [[TensorFlow_Lite_Micro]], [[Biosignals]] and [[Cortex-M]].

Selection used arXiv abstract pages (all four selected items read at abstract level) and an arXiv advanced search over the week (162 results across cs and eess for microcontroller / TinyML / on-device / edge-device / edge-inference terms), plus the cs.AR recent listing. No full text was read for any item.

---

## 1. Sub-100KB On-Device CNN Training via Dynamic Sparse Updates and Hardware–Software Co-Design

**Source:** arXiv:2611.15236 (cs.AR) — submitted 11 Nov 2026; published at AICAS 2026.
**Authors:** I-Hsuan Li, Tian-Sheuan Chang
**Link:** https://arxiv.org/abs/2611.15236

**Why it matters:** Most [[On-device_Learning]] work for tiny devices is software on existing MCUs. This is a fabricated training accelerator whose design goal is explicitly a memory budget (sub-100 KB on-chip SRAM, 95 KB in silicon), which makes the cost of training, not just its feasibility, the object of study. It combines sparse parameter updates and activation [[Pruning]] in a way that could transfer to MCU-NPU software stacks.

**Technical summary:** A dynamic sparse update mechanism selects which parameters to update using a random channel strategy, avoiding the cost of importance evaluation. Combined with activation pruning, activation storage drops to 3.4% of the original. The hardware uses a fused forward dataflow that processes group normalization and convolution concurrently; computation reordering and zero-skipping cut training time by 45%. Implemented in TSMC 28 nm at FP8, it runs at 800 MHz with 8 TOPS peak, 31.13 TOPS/W, 14.8 TOPS/mm², and 257–272 mW.

**Novelty assessment:** Moderate-to-high. Sparse updates and activation pruning exist separately in the TinyML training literature; the contribution is the co-design that turns them into a silicon SRAM budget, with group normalization fused into the forward dataflow. The abstract does not name the datasets or accuracy impact of the random channel strategy, and no code is listed. Read at abstract level only.

**Relevance score:** 4/5 — silicon-level evidence for budgeted on-device training; the accuracy side needs the full text.

---

## 2. LazyWeights: Decode-on-Demand Edge LLMs

**Source:** arXiv:2611.17108 (cs.LG; cross-listed cs.AR, cs.CL, cs.IT) — submitted 12 Nov 2026.
**Authors:** Arnab Sanyal, Gourav Datta, Sandeep P. Chinchali
**Link:** https://arxiv.org/abs/2611.17108

**Why it matters:** It frames edge LLM deployment as a memory problem with two different binding constraints on two adjacent boards: capacity on a 4 GB Jetson Nano, bandwidth on an 8 GB Jetson Orin Nano Super. Instead of a new [[Quantization]] format, it adds lossless entropy coding on top of existing ones (GPTQ, AWQ, llama.cpp K/I-quants), which is a reusable [[Compression]] idea for [[Generative_EdgeAI]].

**Technical summary:** GPTQ is modified so that integer codes become more compressible, then Huffman-coded in interleaved lanes and decoded on demand by a small unit between DRAM and L2; GPU kernels are unchanged and DRAM moves only compressed bytes. At 1% and 3.5% perplexity budgets, coded Phi-3-mini, Mistral-7B and SmolLM-1.7B are 5.7–31.4% smaller than the best llama.cpp format. A bit-exact 0.21 mm² ASIC decoder (7 nm, 1 GHz) cuts Orin latency and energy per token by up to 36% and 38% (54% and 44% with prompt-lookup speculation). On the Nano the method uses 58–64% less time and 53–57% less energy per token than CPU llama.cpp, and a streamed Mistral-7B runs 6.6x faster at 3.89 bits per weight. The decoder is also validated bit-exactly on a ZCU102 FPGA; Huffman beats rANS on rate and area at equal throughput.

**Novelty assessment:** Moderate-to-high. Entropy coding of quantized weights is known, but placing the decoder in the memory path so that unmodified kernels benefit, and quantifying it on two Jetson tiers, is a clean systems contribution. The ASIC numbers are from a proposed decoder, not a shipping part; no code is listed. Six-page paper. Read at abstract level only.

**Relevance score:** 4/5 — measured Jetson-tier results and a transferable "decode in the memory path" pattern.

---

## 3. On-Edge Acoustic Continual Anomaly Detection: A Cross-Platform Comparative Study

**Source:** arXiv:2611.15465 (cs.SD; cs.LG) — submitted 11 Nov 2026; accepted at JAC-ECC 2026.
**Authors:** Rami Zewail, Yehia Ehab, Karim Ali, Ahmed Mahrous, Mohamed Awad, Bassem Mokhtar
**Link:** https://arxiv.org/abs/2611.15465

**Why it matters:** Acoustic machine monitoring for [[Predictive_Maintenance]] is usually evaluated offline. This study runs the same [[TensorFlow_Lite_Micro]] encoder on two microcontroller boards with different microphone types and updates class prototypes on the device, a lightweight form of [[Continual_Learning]] that avoids backpropagation on the MCU.

**Technical summary:** A ShallowNet encoder with contrastive prototype learning maps spectrograms to a 32-dimensional embedding; prototypes are updated on-device with an exponential moving average. Boards: ESP32-S3 with an external I2S digital microphone and Arduino Nicla Vision with an onboard PDM microphone. A Firebase/MQTT cloud pipeline handles remote collection and retraining. Using controlled speaker replay of DCASE Task 2 machine sounds, accuracy is 82.35–95.00% (ESP32-S3) and 79.41–95.00% (Nicla Vision) across five machine types; the authors conclude the model transfers across hardware and sensor tiers.

**Novelty assessment:** Low-to-moderate. The method components are established; the value is a cross-board, cross-microphone measurement with on-device prototype adaptation. Evaluation uses speaker replay rather than live machines, and energy and latency are not reported in the abstract. Six-page conference paper; no code listed. Read at abstract level only.

**Relevance score:** 3/5 — a practical, reproducible template for [[Industrial_IoT]] thesis work; limited methodological novelty.

---

## 4. An Open-Architecture Dual-Core STM32-Based Neural Interface with Low-Latency On-Device AI for Neuromodulation Applications

**Source:** arXiv:2611.15942 (eess.SP) — submitted 11 Nov 2026; accepted at IEEE BioCAS 2026.
**Authors:** Sipeng Liang, Kun Cheng, Xiao Wu, Lyu Wang, Savanna Blade, Jiaxi Wei, Ruoheng Wang, Zhecheng Yin, Johnson Song, Tristan J. Lawson, Alisha Baldwin, Muhammad Shan Sohail, Luka Milosevic, Xilin Liu
**Link:** https://arxiv.org/abs/2611.15942

**Why it matters:** A concrete [[Biosignals]] deployment where the point of on-device inference is closed-loop latency, not privacy or bandwidth. It also shows a [[Cortex-M]] memory-hierarchy pattern (on-chip versus external-memory staging) for models of different size on the same MCU.

**Technical summary:** Built around a dual-core STM32H747 with Intan recording and stimulation front-ends: up to 128 recording channels at 20 kSps and 64 stimulation channels. A dual-core architecture with a two-stream memory hierarchy supports two decoders: a compact MLP run entirely from on-chip memory and a larger temporal decoder that stages weights from external memory. Both decode fingertip velocity from spiking activity. Spike-triggered stimulation reaches an end-to-end latency of 189 ± 14 µs, about three orders of magnitude faster than a host-PC-mediated loop.

**Novelty assessment:** Moderate as a system: open architecture and sub-millisecond closed loop on a commodity MCU. The ML models are small and decoding accuracy is not quantified in the abstract. Read at abstract level only.

**Relevance score:** 3/5 — strong application exemplar for the Biosignals node; limited algorithmic content.

---

## Also noted this week (not selected, kept for provenance)

- **TQIR: Trellis Quantization with Integer Reconstruction for Bandwidth-Efficient Edge LLM Acceleration** — arXiv:2611.15231 (Huang, Chang). Abstract read: trellis codewords constrained to INT8/INT4 for integer GEMM, reverse Hadamard moved to the activation side; 16 nm decoder at 307.2 Gweights/s in 0.0509 mm². Synthesis only. Same group as item 1 and same "weights are bandwidth-bound" theme as item 2. [[Quantization]]. https://arxiv.org/abs/2611.15231
- **To SIMD or Not to SIMD: Comparing RVV vs. CGRA SoCs for Non-Linear Functions in AI** — arXiv:2611.12435 (Deshmukh, Mizuki, Honda; SC'26 H2RC workshop). Abstract read: CGRA up to 7.12x faster on point-wise activations (SiLU), RVV up to 9.8x faster on softmax. [[RISC-V]]. https://arxiv.org/abs/2611.12435
- **The World Model Planning Accelerator (WMPA)** — arXiv:2611.10316 (Ramkumar, Bharadwaj, Hameed). Abstract read: DreamerV3-style RSSM rollouts are memory-bandwidth bound; proposed near-memory architecture evaluated by analysis and thermal simulation only, so not counted as robotics-candidate evidence. https://arxiv.org/abs/2611.10316
- **Understanding Spike Encoding across IoT Sensing Modalities: An Empirical Study** — arXiv:2611.11317 (Hou, Yu, Jiang, Zhang). Abstract read: encoder choice for SNNs across wireless, inertial, sEMG and tactile sensing, with measured rail energy on Jetson AGX Orin; direct input can beat event encoders on measured energy even when estimated arithmetic energy is higher. [[Event-Driven_Neuromorphic_Accelerators]] / [[Human_Activity_Recognition]]. https://arxiv.org/abs/2611.11317
- **picoEmergencyNet: Attention-Enhanced Ultra-Small Deep Learning Model for Aerial Image Classification** — arXiv:2611.13638 (Kyrkou; IJCNN 2026). Listing-level only. [[Vision]].
- **Federated learning for remote IoT over LPWAN: Preliminary insights from structural health monitoring** — arXiv:2611.11156 (Bandaru et al.). Listing-level only. [[Federated_Learning]].
- **A Proof-of-Concept Study of Wi-Fi CSI-Based Fall Detection Using ESP32 Devices** — arXiv:2611.15532. Listing-level only. [[Human_Activity_Recognition]].
- **Tideway: Phase-Aware Tiered Memory Management for MoE Inference on Consumer Devices** — arXiv:2611.14848 (Wang et al.). Listing-level only. [[MoE_Edge_LLM_Serving]].
- **MNN-Pocket-0.3B Technical Report** — arXiv:2611.12311 (MNN Team). Listing-level only. [[Generative_EdgeAI]].
- **Search coverage this cycle:** arXiv via the advanced search described above and the cs.AR recent listing (first 50 of 75 entries); several direct arXiv abstract fetches were rate-limited and were re-read through the in-app browser. The `site:` WebSearch queries for IEEE Xplore, ACM DL, MDPI, ScienceDirect and SpringerLink (one query each) again returned almost entirely arXiv, preprint and aggregator pages and no new dated publisher items; this is thin coverage, not evidence of absence. **The Google Scholar pass did not run:** Claude in Chrome was not connected, and the in-app browser received Scholar's "unusual traffic" verification page (HTTP 429) on the first query, which was not bypassed. No institutional full-text check was performed.

---

## Signals for the knowledge base

- **Resource-accounted on-device training** (`integer-only-npu-constrained-on-device-training-mcu`, already `ready_for_review`): the sub-100 KB training accelerator adds the first fabricated-silicon point to a thread that so far had MCU software, FPGA and Jetson measurements. It is ASIC-tier and FP8 rather than integer-only, so it widens the "explicit SRAM budget" side of the sub-regime rather than the "integer-only / NPU-constrained" side. Evidence appended; status unchanged.
- **Edge-GPU tier** (`mcu-npu-tier-edge-gpu-hardware-gap`, `watching`): LazyWeights gives measured per-token latency and energy on two Jetson boards and a claim about which memory resource binds on each. It is a method paper, not a hardware characterization study, so it is recorded as partial evidence; the bar for review is still unmet.
- **Data hygiene note for the reviewer:** last week's run recorded the memory-wall benchmark (arXiv:2611.03392) as evidence under both `restricted-operator-set-codesign-mcu-npu` (intended) and `in-memory-computing-emerging-nvm-hardware-gap` (the latter looks misfiled: the benchmark has no in-memory-computing device). Left as is; the weekly task does not remove evidence.
- Recurring cross-paper pattern this week, not yet a candidate: three independent papers (LazyWeights, TQIR, WMPA) treat weight or state traffic, not arithmetic, as the binding cost, echoing last week's memory-wall benchmark. If this continues, it may justify a "memory traffic as the cost model" candidate; for now it is noted only.

Strongest candidate for a `02_Papers/` deep-analysis record: item 1 (sub-100 KB training accelerator), once the full text confirms datasets and accuracy.

---

## Suggested thesis / research hooks

- **Random-channel sparse updates on an MCU:** port the random channel update strategy to a software training stack on a Cortex-M or MCU-NPU board and measure accuracy versus peak SRAM against importance-based sparse updates.
- **Entropy-coded weights for MCU inference:** test whether Huffman coding of int8/int4 weight codes, decoded on the fly into SRAM, reduces flash traffic enough to matter on an XIP-flash microcontroller.
- **Prototype-based continual anomaly detection:** replicate the ESP32-S3 / Nicla Vision study with live machines and report energy per update and drift behaviour over weeks.
