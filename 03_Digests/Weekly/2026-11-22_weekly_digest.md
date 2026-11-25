# Weekly Digest — 2026-11-22

This digest covers submissions from 15 to 22 November 2026. The strongest item is Hypnos, an open-source "wake/sleep" continual-learning platform that splits adaptation between gradient-free prototype updates on a RISC-V MCU and rehearsal-based gradient consolidation on a smart charger, reporting state-of-the-art edge accuracy on CORe50 NICv2-391. It is joined by ReCIM-HD, a fabricated 40 nm on-device learning accelerator that combines gradient-free hyperdimensional computing with ReRAM analog compute-in-memory, by BeFit, which moves model capacity from weights into learnable Bernstein activations so that weights can be projected to multiplication-free codes on a Cortex-M4, and by a pre-registered two-MCU study showing that on-device INT8 outputs must be checked against reference kernels rather than inferred from host scores. Touches [[On-device_Learning]], [[Continual_Learning]], [[RISC-V]], [[FPGA]], [[NAS]], [[Distillation]], [[Quantization]], [[Compression]], [[Cortex-M]], [[TensorFlow_Lite_Micro]], [[CMSIS-NN]], [[MLPerf_Tiny]], [[Human_Activity_Recognition]] and [[Vision]].

Selection used an arXiv advanced search over the week (178 results across cs and eess for microcontroller / TinyML / on-device / edge-device / edge-inference / edge-AI terms in the abstract, cross-lists included), with ten abstract pages read in full. No full text was read for any item.

---

## 1. Hypnos: A Dual-Phase End-to-End Platform for Scalable Continual Learning at the Edge

**Source:** arXiv:2611.24637 (cs.AR; cs.AI, cs.CV) — submitted 18 Nov 2026.
**Authors:** Guilherme Guedes, Marco Apolinario Lainez, Charlotte Frenkel
**Link:** https://arxiv.org/abs/2611.24637

**Why it matters:** It names and resolves a tension that most [[Continual_Learning]] work for edge devices leaves implicit: online, one-sample-at-a-time adaptation must be cheap, while consolidation against forgetting needs back-propagation and memory. Hypnos splits the two in time and in hardware, which turns "where does training run" into a system-design variable rather than a fixed constraint. This is directly relevant to the Observatory's resource-accounted [[On-device_Learning]] thread.

**Technical summary:** In the wake phase, a low-footprint SoC built around a [[RISC-V]] MCU runs inference and lightweight gradient-free prototype updates. In the sleep phase (e.g. night-time charging, with wall-plug energy and more memory), a smart charger performs rehearsal-based gradient updates for consolidation. The system is deployed on a ZCU104 [[FPGA]] and synthesized in a 28 nm process. On CORe50 NICv2-391 it reports 78.6–81.6% accuracy, described as a new state of the art for edge CL systems, with 7.79–10.54 s on-device latency per sample depending on activation precision, 3.8x fewer learning steps and 22x less learning compute than quantized latent replay at higher accuracy and comparable latency. The platform is open source.

**Novelty assessment:** High at the system level. Prototype updates and latent replay are each known; the contribution is a principled dual-phase split with measured cost on both sides and a strong benchmark result. Caveats: the per-sample latency of several seconds limits the use cases; the 28 nm result is synthesis, not silicon; the sleep-phase device's energy and memory are outside the edge budget by design, so comparisons with fully on-device CL need care. Read at abstract level only.

**Relevance score:** 5/5 — open-source, benchmarked, and a reusable architectural pattern (split fast gradient-free adaptation from deferred gradient consolidation). Strong candidate for a `02_Papers/` deep-analysis record.

---

## 2. ReCIM-HD: A 40 nm On-Device Learning Accelerator with Hyperdimensional Computing via Importance-Based Hybrid Digital-ReRAM CIM

**Source:** arXiv:2611.23973 (cs.AR; cs.ET) — submitted 18 Nov 2026; ESSERC'26.
**Authors:** Keming Fan, Chang Eun Song, Soumil Jain, Weihong Xu, Gopabandhu Hota, Haichao Yang, Leo Liu, Meng-Fan Chang, Carlos H. Diaz, Gert Cauwenberghs, Tajana Rosing, Mingu Kang
**Link:** https://arxiv.org/abs/2611.23973

**Why it matters:** A fabricated chip that brings together two open threads in the Observatory: gradient-free [[On-device_Learning]] and in-memory computing with emerging non-volatile memory (a known gap in the Hardware branch). Non-volatile class hypervectors also allow power-gating during idle periods without data loss, a deployment property that SRAM-based ODL accelerators lack.

**Technical summary:** Learning uses hyperdimensional computing, avoiding back-propagation. Class hypervectors are stored in ReRAM, which also performs analog CIM similarity search. A hybrid digital-analog inference flow keeps a small accuracy-critical subset of the computation in digital logic to protect accuracy. A Kronecker HD encoder reduces encoding overhead and a custom ISA provides programmability. Fabricated in 40 nm, it reports 44.17 TOPS/W in hybrid mode and 75.8 TOPS/W in ReRAM-CIM mode, up to 20.1x higher energy efficiency than the state-of-the-art accelerator cited by the authors.

**Novelty assessment:** Moderate-to-high. HDC learning and ReRAM CIM exist separately; the contribution is the importance-based hybrid split and measured silicon. The abstract names no task, dataset or accuracy figure, so the efficiency numbers cannot yet be weighed against task quality. Read at abstract level only.

**Relevance score:** 4/5 — silicon evidence on two candidate threads at once; the accuracy side needs the full text.

---

## 3. BeFit: Shifting Complexity from Weights to Bernstein Activations for Resource-Constrained Sensing

**Source:** arXiv:2611.23520 (cs.AI; cs.AR) — submitted 17 Nov 2026.
**Authors:** Malak Gamal El-Din, Yasser Shoukry, Salma Elmalaki
**Link:** https://arxiv.org/abs/2611.23520

**Why it matters:** Most MCU compression trades accuracy for fewer or cheaper weights. BeFit instead moves capacity into learnable activations, then uses those activations to recover the accuracy lost when weights are forced to multiplication-free codes. It is an end-to-end pipeline ([[NAS]], [[Distillation]], weight projection, kernel generation) with a measured comparison against the [[MLPerf_Tiny]] DS-CNN reference running on [[TensorFlow_Lite_Micro]] with [[CMSIS-NN]], which makes the claim checkable.

**Technical summary:** Hardware-aware NAS finds compact Bernstein-activated CNNs (BeCNNs), trained by knowledge distillation. Weights are then projected to multiplication-free codes and frozen; the learnable Bernstein polynomial activations absorb the accuracy loss; model-specific kernels exploit the projected weights. On [[Human_Activity_Recognition]], BeCNNs are on average 2.75 pp more accurate than ReLU CNNs of identical architecture. On a TI CC3220SF ([[Cortex-M]]4), projection gives 2.2x speed-up at 0.8 pp loss (versus 2.4 pp for ReLU CNNs). Against DS-CNN, the unprojected BeCNN is 1.0 pp more accurate, 2.2x faster and uses 6.4x less flash; the projected model stays within 1.0 pp and is 5.9x faster. In emulation on a [[RISC-V]] core without a hardware multiplier, the instruction-count reduction versus DS-CNN grows from 5.2x (Cortex-M4) to 147x. The method extends to transformers and MLPs, staying within 1.56 pp of float32 teachers on average.

**Novelty assessment:** Moderate-to-high. Learnable polynomial activations and multiplication-free weights each have precedents; the idea of using one to pay for the other, with measured MCU results against a standard reference, is new as far as the abstract shows. The RISC-V figure is emulated instruction count, not measured latency or energy; no code is listed. Read at abstract level only.

**Relevance score:** 4/5 — a reusable [[Quantization]]/[[Compression]] idea with direct relevance to multiplier-less RISC-V MCUs; good thesis material.

---

## 4. Does Synthetic Pre-Training Pay Off on a Microcontroller? Accuracy, Latency and Energy across Two MCUs

**Source:** arXiv:2611.19931 (cs.LG; cs.AR, cs.CV) — submitted 15 Nov 2026; under review. Analysis plan pre-registered on OSF (doi:10.17605/OSF.IO/BPQGA).
**Author:** Achintya Yadav
**Link:** https://arxiv.org/abs/2611.19931

**Why it matters:** The headline question (synthetic pre-training) is secondary for the Observatory. The important finding is methodological: the deployed model's INT8 outputs matched [[TensorFlow_Lite_Micro]] reference kernels exactly only after a memory overrun in a vendor kernel was patched, and neither the RP2040 nor the host interpreter used for scoring reproduced the reference arithmetic. This is concrete evidence that host-side accuracy is not a reliable proxy for on-chip behaviour, which matters for every MCU deployment paper the Observatory reads.

**Technical summary:** Five models, from MobileNetV2 at 224 px down to a 61K-parameter CNN, were fine-tuned on a six-class scene dataset with and without a synthetic stage against thresholds fixed in advance, and deployed on an ESP32-S3 and an RP2040. With full real data, the synthetic stage gave no detectable gain (+0.312 pp INT8 for the main model, below the +1.6 pp of the source study); with 10% of the real data, it helped the small CNN (+2.715 pp over three seeds). On the ESP32-S3 the main model took 152.7 ms and 16.3 mJ above idle per inference; on the RP2040 it took 1.80 s and 27.3 mJ, about 12x slower, and the largest 96 px model exceeded the RP2040's flash limit.

**Novelty assessment:** Low on method, high on rigour: pre-registration, preset thresholds, multi-seed reporting and bit-level kernel checks are rare in [[Vision]] TinyML papers. Single author; 43 pages with ancillary material. Read at abstract level only.

**Relevance score:** 3/5 — limited algorithmic content, but a model for how MCU deployment results should be validated and reported; useful for teaching and thesis supervision.

---

## Also noted this week (not selected, kept for provenance)

- **blaris: Windowless Random-Access LZSS for Constrained Microcontrollers** — arXiv:2611.22900 (Lukianov). Abstract read: windowless LZSS decompressor for execute-in-place random access; 548–784 B flash and 104–112 B RAM on RV32IMC; code available. Not ML-specific, but a ready-made component for the "entropy-coded weights on XIP flash" hook in last week's digest. [[Compression]] / [[RISC-V]]. https://arxiv.org/abs/2611.22900
- **CECAR: Cache & Expert Co-Aware Routing Accelerates On-Device Inference of MoE LLMs** — arXiv:2611.20119 (Kim et al.; NeurIPS 2026). Abstract read: ML-predicted expert reuse distance drives both routing and caching; Qwen3-30B-A3B at 12.5 tokens/s on a 16 GB consumer GPU with SSD-fetched experts, 4.5x over conventional MoE inference; code available. Consumer-GPU tier rather than edge. [[MoE_Edge_LLM_Serving]]. https://arxiv.org/abs/2611.20119
- **Building Fully On-Device GUI Agents with Mobile NPUs (DroidPrefill)** — arXiv:2611.20772 (Dong, Cai, Jiang, Wang). Abstract read: reshapes GUI-agent inference to be prefill-centric to match mobile-NPU throughput and fixed compiled context sizes; up to 85.0% lower per-step latency and up to 24.6% higher task success than an autoregressive baseline on commercial smartphones. [[NPU]] / [[Generative_EdgeAI]]. https://arxiv.org/abs/2611.20772
- **Efficient and Variation-Tolerant Tree Inference via Compact and Scalable Mapping in Analog CAMs (ACTIVAR)** — arXiv:2611.26567 (Xu et al.). Abstract read: FeFET analog CAM with a compact subtree mapping and variation-enhanced training; up to 99% lower hardware overhead than prior analog-CAM soft trees; 3.7% accuracy drop on MNIST under realistic noise versus 49.6% for the baseline. The abstract does not state that the design was fabricated, so it is context, not a hardware anchor. https://arxiv.org/abs/2611.26567
- **A Hardware-Aware Comprehensive Study of Edge Vision Deployment with a Unified Hardware-Model-Runtime Mapping Framework** — arXiv:2611.23705 (Le, Le, Vo). Abstract read: survey with a three-tier hardware taxonomy (GPU/NPU, embedded MPU/SoC, MCU) and model-selection matrices from aggregated benchmarks. Possibly useful as a teaching reference. [[Vision]]. https://arxiv.org/abs/2611.23705
- **TuringPAI: A Foundation for On-Device Physical AI** — arXiv:2611.25474 (Wu et al., XPeng). Abstract read: 0.65B vision-language base for driving and manipulation VLAs; trajectories at 12 Hz on a single NVIDIA Orin-X SoC. Industry report; robotics / edge-GPU context only. https://arxiv.org/abs/2611.25474
- Listing-level only: **MoMoVL** (arXiv:2611.23695, modality-aware compression for on-device sparse VLMs), **ZoionNET** (arXiv:2611.26112, low-power acoustic animal-intrusion classifier), **RespCCT/FreqCCT** (arXiv:2611.24323, compact convolutional transformers for respiratory sound), **The Vocabulary Tax** (arXiv:2611.19913, trimming unused LLM tokens for on-device use), **LEDGE** (arXiv:2611.24085, simulator for distributed LLM serving on heterogeneous edge devices).
- **Search coverage this cycle:** arXiv via the advanced search described above. The `site:` WebSearch queries for IEEE Xplore, ACM DL, MDPI, ScienceDirect and SpringerLink (one query each) again returned almost entirely arXiv, preprint and aggregator pages and no new dated publisher items; this is thin coverage, not evidence of absence. **Google Scholar ran** through Claude in Chrome with four date-sorted queries (Hardware / Algorithms / Benchmarks branches: compute-in-memory + on-device learning; multiplication-free networks on microcontrollers; continual learning on RISC-V microcontrollers; TinyML INT8 deployment energy benchmarks). No result was newer than about six weeks, so nothing from Scholar was selected; the most relevant older hits (Cerberus continual on-device object detection, IEEE Sensors 2026; FEMBA-Tiny on GAP9, IEEE Transactions 2026) were not re-evaluated here. No institutional full-text check was performed.

---

## Signals for the knowledge base

- **Resource-accounted on-device training** (`integer-only-npu-constrained-on-device-training-mcu`, already `ready_for_review`): Hypnos and ReCIM-HD both avoid back-propagation in the always-on path (prototype updates; hyperdimensional learning) and account for its cost explicitly. Together with last week's prototype-updating acoustic study, three independent groups in two weeks rely on gradient-free on-device adaptation; Hypnos additionally defers gradient consolidation to a better-provisioned device. Evidence appended; status unchanged. A reviewer may want the On-device_Learning extension to cover "gradient-free / deferred-gradient adaptation" explicitly.
- **In-memory computing with emerging NVM** (`in-memory-computing-emerging-nvm-hardware-gap`, already `ready_for_review`): ReCIM-HD is a further fabricated ReRAM analog-CIM chip from a group unrelated to the existing anchors, and its importance-based hybrid digital/analog split is a direct answer to analog non-idealities. Evidence appended; status unchanged. ACTIVAR (FeFET analog CAM) is noted in the digest only, since fabrication is not stated.
- Not a candidate: the synthetic pre-training study's finding that INT8 outputs on chip can differ from reference kernels belongs to the closed `mcu-npu-measurement-infrastructure` decision in `consolidation_history.yaml`; it is recorded here only as supporting context for the reviewer.

Strongest candidate for a `02_Papers/` deep-analysis record: item 1 (Hypnos), since it is open source and benchmarked on a standard protocol.

---

## Suggested thesis / research hooks

- **Wake/sleep CL on a commodity board:** reproduce the Hypnos split with a Cortex-M or RISC-V MCU for the wake phase and a Raspberry Pi-class "charger" for the sleep phase, and measure accuracy, forgetting and energy per day of operation.
- **Bernstein activations on a multiplier-less MCU:** port BeFit-style projected models to a real RV32I/RV32E core without a hardware multiplier and measure latency and energy, replacing the emulated instruction counts.
- **On-chip INT8 conformance checking:** build a small harness that compares on-device INT8 outputs layer by layer with TFLite Micro reference kernels across several vendor kernel libraries, and report where they diverge.
