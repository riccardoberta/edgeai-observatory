# Weekly Digest — 2026-12-06

This digest covers submissions from 29 November to 6 December 2026 (the arXiv search window was 26 November to 6 December, to catch items announced after last week's run; listings reach 3 December). The strongest item is Glimpse, again from Marian Verhelst's group and accepted at HPCA 2027: it uses the draft model's attention scores to load only the important parts of the KV cache during speculative verification, adds a small selection unit to an edge NPU (2.7% area), and reports 1.33–1.74x speed-up over EAGLE-3 at 2K–64K context. It is joined by DIAPASON, a quantization-aware self-distillation method whose fully integer students run on the GAP9 microcontroller and keep on average 97.6% of the teacher's metric at 2-bit weights; by a 47-device study of looped models showing that FLOP estimates miss on-device cost by up to 97x and that 94 of 280 builds run without error yet compute wrong answers; by a DATE 2027 paper that places LLM matrix multiplications between CPU and a Rockchip NPU by shape under the NPU's memory limit; and by a 65 nm sleep-monitoring IC with an on-chip mixed-precision accelerator. Touches [[Generative_EdgeAI]], [[NPU]], [[Quantization]], [[Distillation]], [[RISC-V]], [[Biosignals]] and [[Cortex-A]].

Selection used an arXiv advanced search over the window (275 results across cs and eess for microcontroller / TinyML / on-device / edge-device / edge-inference / edge-AI terms in the abstract, cross-lists included; about a quarter are revisions of older papers), with eleven abstract pages read in full. No full text was read for any item.

---

## 1. Glimpse: Exploiting Draft Attention for Bandwidth-Efficient Verification in Mobile Edge Speculative Decoding

**Source:** arXiv:2611.39994 (cs.AR) — submitted 29 Nov 2026; to appear at HPCA 2027.
**Authors:** Chao Fang, Xiaodong Liu, Robin Geens, Xiaoling Yi, Arne Symons, Yuqi Jiang, Marian Verhelst
**Link:** https://arxiv.org/abs/2611.39994

**Why it matters:** Last week's Pando (same group) showed that edge LLM decoding stays memory-bound; Glimpse addresses the next consequence. With tree-based speculative decoding, the bottleneck moves to verification, which reloads the whole prefix KV cache at every step, and this gets worse as agentic workloads grow the context. The paper treats KV traffic, not arithmetic, as the cost to cut, and does so with both an algorithm and a small hardware change to an edge NPU. It is peer-reviewed at a top architecture venue, which most of the edge-LLM decoding evidence so far has not been.

**Technical summary:** Most prefix tokens contribute little to verification but cost the same to load. Glimpse uses the draft model's attention scores, which are available at no extra cost, to rank prefix chunks. Verification then runs in two passes: a lossy pass that loads only the top-ranked chunks (by accumulated draft scores), and a periodic lossless pass that merges the lossy-accepted chain with a reduced draft tree into one full-attention re-verification. This restores the target model's greedy output and spreads the bandwidth cost of full verification over many accepted tokens. In hardware, a lightweight Importance Selection Unit accumulates scores and selects the top-K chunks on chip. Across six target LLMs and three benchmarks, Glimpse gives 1.33–1.74x speed-up and 1.40–1.76x energy efficiency over EAGLE-3 at 2K–64K context, for 2.7% area over the baseline edge NPU.

**Novelty assessment:** High. Using draft attention as a free importance signal for KV loading, with a lossless correction pass, is a new combination as far as the abstract shows, and the hardware cost is quantified. Caveats: results are against a modelled edge NPU (the abstract does not name a silicon device), and the targets are smartphone-tier LLMs, not MCU-class models. Read at abstract level only; Google Scholar also surfaced it (step 4), seven days after posting.

**Relevance score:** 5/5 — peer-reviewed, algorithm–hardware co-design aimed squarely at the memory-bandwidth limit of edge NPUs; strengthens the `memory-traffic-as-edge-cost-model` candidate.

---

## 2. DIAPASON: Quantization-Aware Self-Distillation for Classification and Dense Prediction on the GAP9 Microcontroller

**Source:** arXiv:2611.39696 (cs.CV) — submitted 29 Nov 2026.
**Authors:** Eugenio Lomurno, Greta Corti, Giacomo Bossi, Manuel Pariente, Matteo Matteucci
**Link:** https://arxiv.org/abs/2611.39696

**Why it matters:** Most MCU quantization work stops at classification. This paper applies quantization-aware distillation to segmentation and depth estimation as well, and deploys fully integer students on a real RISC-V microcontroller (GAP9). It quantifies how badly post-training quantization can fail on dense tasks and shows a 2-bit operating point with a measured speed-up, which is useful evidence for the [[Quantization]] and [[Distillation]] concepts at the core MCU tier.

**Technical summary:** A full-precision teacher guides a quantized student, which learns from both the teacher's outputs and the task labels. For segmentation and depth estimation, distillation applies to every pixel and includes pairwise feature affinities; segmentation also adds an adversarial term over the full output map. On CIFAR-10 and CIFAR-100 it improves over prior self-distillation methods. Deployed as fully integer students on GAP9: with 8-bit weights the students match or exceed their teachers, while post-training quantization can lose up to 85% of the teacher's task metric; with 2-bit weights the students keep on average 97.6% of their teachers' metric in classification and segmentation and run up to 2.82x faster than with 8-bit weights.

**Novelty assessment:** Moderate. Quantization-aware distillation is well established (Scholar shows several 2026 MCU uses, e.g. FTerViT on ESP32-S3 and Nano-U); the contribution is extending it to dense prediction with affinity and adversarial terms, and measuring it on GAP9. The abstract does not report energy, and the datasets named for the dense tasks are not given. Read at abstract level only.

**Relevance score:** 4/5 — directly usable at the [[RISC-V]] MCU tier; a good starting point for a Master's thesis on low-bit dense prediction.

---

## 3. Intelligence per Iteration: Auditing the Cost of Looped Models on Edge Devices

**Source:** arXiv:2611.39471 (cs.LG) — submitted 29 Nov 2026.
**Authors:** Steven Kolawole, Pearse Jim, Opegbemi M. Busoye, Virginia Smith
**Link:** https://arxiv.org/abs/2611.39471

**Why it matters:** Two findings travel beyond looped models. First, FLOP estimates miss the on-device cost of a run by up to 97x across 47 devices, from microcontroller NPUs to datacenter GPUs, while the measured energy and duration of one iteration on the device predict it. Second, 94 of 280 builds run without error yet compute wrong answers. Both point the same way as recent Observatory evidence: cost and correctness are properties of the device and its build, not of the model description.

**Technical summary:** Looped models apply one block of weights repeatedly to the hidden state, gaining capability by iterating rather than growing. The authors study seven looped models on 47 devices. A model's intelligence per joule depends on the energy, count and correctness of its iterations, and a few iterations on the device reveal all three. Given a model's intelligence per iteration (measured once on a host), the energy of one on-device iteration predicts the cost of every run, and its duration predicts accuracy within any latency budget. To check correctness, they compare the hidden state with the host's after two iterations, which catches every held-out broken build without labels. The resulting procedure, FirstLight, measures a model once on a host, then prices, checks and repairs its build on each device in a few iterations.

**Novelty assessment:** Moderate-to-high. The scale (47 devices, 280 builds) and the label-free two-iteration correctness check are new and practical. Caveat: the abstract does not name the MCU NPUs or the toolchains behind the broken builds. The same group's earlier "What Survives When You Compress a Recursive Reasoner for the Edge?" (Scholar, about five months old, INT4 fitting a 4 MB microcontroller) is related context. Read at abstract level only.

**Relevance score:** 4/5 — a deployment-validation method and a strong data point against FLOP-based cost estimates.

---

## 4. Optimizing LLM Inference on Heterogeneous Edge SoCs with Operator-Level Controls

**Source:** arXiv:2612.05714 (cs.AR, cs.SE) — submitted 3 Dec 2026; accepted at DATE 2027.
**Authors:** Hanzhang Ma, Qianjun Zheng, Bohua Zou, Debayan Roy, Sudeep Kanav, Binqi Sun, Lin Wang, Yutao Liu
**Link:** https://arxiv.org/abs/2612.05714

**Why it matters:** Edge SoCs combine CPU cores with an NPU, but using both for LLMs is hard: matrix-multiplication speed varies widely with tensor shape and accelerator configuration, and the NPU can address only limited memory. The paper turns this into an explicit placement problem and ships a working open-runtime backend, a practical counterpart to the NPU-constraint evidence the Observatory has gathered at the MCU and smartphone tiers.

**Technical summary:** A two-stage framework. Stage 1 profiles each unique matrix-multiplication shape on the CPU and on NPU configurations. Stage 2 chooses which instances run on the NPU within a memory budget, accounting for activation buffers shared by multiplications of the same shape. It is implemented as a Rockchip NPU backend for llama.cpp (about 3,000 lines), with fine-grained placement, multi-core NPU execution, and memory and layout management. Across 18 model–quantization pairs, shape-aware placement improves average prefill throughput by 32.9% and decode throughput by 20.2% over shape-unaware first-come-first-served placement, and by 253.8% (prefill) and 12.6% (decode) over CPU-only execution, beating both baselines on every pair.

**Novelty assessment:** Moderate. Profile-then-place is a known pattern; the contribution is the memory-budgeted, shape-sharing-aware formulation and a usable llama.cpp backend for a widely available NPU. The small decode gain over CPU-only (12.6%) is itself informative: decode remains bandwidth-limited. Energy is not reported in the abstract. Read at abstract level only.

**Relevance score:** 3/5 — useful for [[Cortex-A]]-class SoC deployment and as teaching material on heterogeneous scheduling; peer-reviewed at a core venue.

---

## 5. A 65 nm Sleep Monitoring IC with Integrated Multi-Modal Neural Interface and Mixed-Precision Deep Learning Accelerator

**Source:** arXiv:2612.01100 (eess.SP) — submitted 1 Dec 2026; accepted at IEEE BioCAS 2026.
**Authors:** Yuhan Hou, Yaqian Xu, Xinyu Chen, Savanna Blade, He Jia, Andrew Abdel Malak, Andrew G. Richardson, Xilin Liu
**Link:** https://arxiv.org/abs/2612.01100

**Why it matters:** Last week's EEG 4-bit study was emulation only; this is silicon. It integrates the analog front ends and the classifier on one chip, builds it into a miniature wearable and tests it overnight, which is the full stack a closed-loop sleep-modulation device needs. A concrete reference point for [[Biosignals]] hardware.

**Technical summary:** A multi-modal IC in 65 nm CMOS combines a low-noise EEG amplifier (0.9 µVrms input-referred noise over 0.5–70 Hz), a PPG front end (95.9 dB dynamic range) and a mixed-precision deep-learning accelerator (6.42 TOPS/W peak). The model, MS-EEGNet, is a lightweight mixed-precision network for sleep staging focused on deep-sleep detection. In a miniature wearable over four nights of custom recordings, the quantized model detected deep sleep with 95.59% average sensitivity and 90.76% specificity, reported as comparable to results on a public dataset.

**Novelty assessment:** Moderate. Sleep-staging SoCs exist; the integration of EEG and PPG front ends with an on-chip mixed-precision accelerator and an overnight wearable test is a solid systems contribution. Caveats: four nights (subject count not given in the abstract), detection of deep sleep only rather than full five-stage staging, and peak rather than workload efficiency. Read at abstract level only.

**Relevance score:** 3/5 — good hardware reference for the wearable-biosignal thread and for thesis work combining the previous week's quantization recipe with real silicon.

---

## Also noted this week (not selected, kept for provenance)

- **Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?** — arXiv:2612.01766 (Ahad et al.). Abstract read: seven VLM token-reduction methods re-measured on up to six platforms including an 8 GB Jetson Orin Nano and a phone-class NPU; the same unpruned model varied 2.7x in latency across containers on one rented A100; published accuracy drops reproduce in 14 of 15 cases where code accepts a token budget and 0 of 6 where citing papers adapted it; one method's selection step needs 9.0 GiB vs 1.3 GiB for a reordering of the same arithmetic. Recommends "measure-then-select" on target hardware. [[Vision]] / Benchmarks. https://arxiv.org/abs/2612.01766
- **Tartar: A Lightweight Raw-Waveform Keyword Spotting Model** — arXiv:2611.38733 (Bezaitis, Själander, Liu, Umuroglu). Abstract read: tunable raw-waveform KWS on FPGA via FINN; non-MAC layers dominate hardware cost, addressed with a lossless compression technique; 95.93% on Speech Commands v2 with 4,028 LUTs, 8 DSPs, 16 BRAMs (7x fewer LUTs, 10x fewer DSPs than the closest competitor). [[Keyword_Spotting]] / [[FPGA]]. https://arxiv.org/abs/2611.38733
- **Multiplier-less Neural Network Inference for Low-Power Embedded LSTMs** — arXiv:2611.38224 (Tena et al.). Abstract read: Constrained-Hamming Quantization caps nonzero bits per weight, shift-and-add arithmetic unit, automated RTL flow to FPGA; 25% energy reduction vs a conventional hardware baseline. [[Quantization]] / [[FPGA]]. https://arxiv.org/abs/2611.38224
- **Deploying and Optimizing SmolVLA Base on AMD XDNA 2** — arXiv:2612.04387 (Zhang; technical report). Abstract read: 450M VLA policy ported to the XDNA 2 NPU; needed corrected kernel interfaces, data layouts and memory allocation, persistent layer programs and buffer reuse; all core forward arithmetic on the NPU at 1.473 s end-to-end; final actions pass a fixed tolerance in all test cases, but some internal Vision tensors do not. https://arxiv.org/abs/2612.04387
- **Exact Embedding Verification on an Edge NPU: Measurements and Deployment Constraints** — arXiv:2611.37400 (Feretzakis, Papaspyridis; 5 pages). Abstract read: on a Raspberry Pi 5 with a Hailo-8L, verifying 8 text–vector pairs/s costs a concurrent LLM 1.3% decode speed vs 23–31% on CPU; INT8 NPU embeddings have median cosine 0.917 to FP32, and a tolerance loose enough to accept them lets an attacker displace the correct document for nearly all queries; the chip is bit-deterministic, so exact same-device comparison is recommended. Security branch / [[NPU]]. https://arxiv.org/abs/2611.37400
- Listing-level only: **PalmEV** event-based vision on a palm-sized drone (arXiv:2612.05193), **TriSpark** sparse ternary spiking transformer on edge FPGAs (arXiv:2612.01314), **NAS for in-memory-computing accelerators** (arXiv:2612.03598), **near-sensor hyperdimensional speech intelligence** (arXiv:2612.03244), **EdgeWizard** motion-resilient EEG wearable (arXiv:2611.40625), **memristive SNNs for continual myoelectric decoding** (arXiv:2611.39011), **ReCoNav** compensation for quantized vision-and-language navigation (arXiv:2611.39103), **scaling context down for on-device tabular foundation models** (arXiv:2611.36830), **Toward Secure AI at the Edge** survey (arXiv:2611.41515).
- **Search coverage this cycle:** arXiv via the advanced search described above (two result pages read; abstracts fetched through WebFetch until it hit a rate limit on arxiv.org, then through Claude in Chrome). The `site:` WebSearch queries for IEEE Xplore, ACM DL, MDPI, ScienceDirect and SpringerLink (one query each) again returned almost entirely arXiv, PMC and aggregator pages and no new dated publisher items; this is thin coverage, not evidence of absence. **Google Scholar ran** through Claude in Chrome with five date-sorted queries (Algorithms / Hardware / Benchmarks_Datasets / Applications branches: quantization-aware distillation on microcontrollers; edge-NPU speculative decoding and KV bandwidth; cross-hardware benchmark reproducibility; raw-waveform KWS on FPGA; wearable EEG sleep-staging chips). Two returned no results from the past year. The only result from the past week was Glimpse (item 1); older hits noted but not evaluated include NATS-Bench-MCU (tabular NAS hardware benchmark on microcontrollers, AutoML 2026, about 80 days old), a standardized benchmarking protocol for neuro-wearables (SSRN, about a month old) and an IEEE IoT Journal paper on fetal-compromise detection on the MAX78002. No institutional full-text check was performed.

---

## Signals for the knowledge base

- **Memory traffic as the edge cost model** (`memory-traffic-as-edge-cost-model`, `watching`): Glimpse is the first peer-reviewed anchor (HPCA 2027) that designs explicitly around KV-cache bytes loaded, with a quantified hardware unit; the looped-model audit adds that FLOP estimates miss on-device cost by up to 97x across 47 devices including MCU NPUs, although its replacement is a measured per-iteration energy rather than a bytes-moved model. Evidence appended. Status unchanged: the candidate's own bar (a memory-traffic cost model tested against MAC-based prediction on Cortex-M or MCU-NPU hardware) is still not met, and Glimpse is at smartphone tier from the same group as last week's Pando. If one MCU-tier test appears, this looks ready for review.
- **Restricted operator sets / NPU constraints** (`restricted-operator-set-codesign-mcu-npu`, already `ready_for_review`): the DATE 2027 Rockchip paper shows NPU deployability governed by shape-dependent kernel speed and limited addressable memory, solved in the runtime (llama.cpp backend), not in the model. SoC tier, so cross-tier support only. Evidence appended; status unchanged.
- Not appended: the looped-model audit's two-iteration correctness check and "Measured Once" both argue that published or host-side numbers do not transfer to the target device. That is the measurement question closed in `consolidation_history.yaml` (`mcu-npu-measurement-infrastructure`), so it is recorded here only and not reopened. DIAPASON and the sleep IC are single strong data points for [[Quantization]]/[[Distillation]] and [[Biosignals]].

Strongest candidate for a `02_Papers/` deep-analysis record: item 1 (Glimpse), read together with last week's Pando as a pair; item 2 (DIAPASON) if the lab wants an MCU-tier quantization reference deployed on GAP9.

---

## Suggested thesis / research hooks

- **Draft-attention KV selection at the MCU-NPU tier:** test whether Glimpse's lossy/lossless verification still pays off for a small language model on an STM32N6 or GAP9, where the KV cache may fit on chip and the bottleneck could move back to flash weight traffic.
- **Low-bit dense prediction on GAP9 with energy:** reproduce DIAPASON's 2-bit segmentation students and add measured energy per inference, comparing against post-training quantization with the per-subject/per-image analysis style of last week's EEG study.
- **FirstLight-style build checks for TinyML toolchains:** apply the two-iteration hidden-state comparison (adapted to feed-forward models as a small reference-input check) to TFLite Micro, CMSIS-NN and vendor NPU toolchains, combined with last week's smallest-margin probe set.
