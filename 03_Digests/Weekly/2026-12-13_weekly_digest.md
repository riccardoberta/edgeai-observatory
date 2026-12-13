# Weekly Digest — 2026-12-13

This digest covers submissions from 6 to 13 December 2026 (the arXiv search window was 3 to 13 December, to catch items announced after last week's run; listings reach 10 December). The strongest item is MicroHAR: by profiling int8 CMSIS-NN kernels on a Cortex-M33, the authors build a kernel cost model that predicts the latency of unseen models with 4.5% median error, against 46% for MAC counts, and use it to design a HAR network that is 6.26x faster than the most accurate baseline at the same macro-F1. It is joined by a paper that turns the idle graphics engine of display-equipped microcontrollers into an inference accelerator, with an open-source compiler; by Sparrow (DATE 2027), which adapts a controller on an STM32L476RG from limited outcome information; by Reflact, the first hardware deployment of fault-tolerant decentralized federated learning on 48 ultra-low-power mesh nodes; and by an MDPI cross-stack study on three STM32 boards showing that INT8 quantization does not consistently reduce latency and that the runtime and kernels decide. Touches [[Cortex-M]], [[CMSIS-NN]], [[Human_Activity_Recognition]], [[NPU]], [[On-device_Learning]], [[Federated_Learning]], [[TensorFlow_Lite_Micro]] and [[Quantization]].

Selection used an arXiv advanced search over the window (276 results across cs and eess for microcontroller / TinyML / on-device / edge-device / edge-inference / edge-AI terms in the abstract, cross-lists included; roughly a quarter are revisions of older papers), with fifteen abstract pages read in full. Two MDPI articles were read at full-text level (the first 100,000 characters of each page, which covers the body but may miss the final appendix and references). No full text was read for any arXiv item.

---

## 1. MicroHAR: Kernel-Aware Design for Efficient Human Activity Recognition on Resource-Constrained Microcontrollers

**Source:** arXiv:2612.11125 (cs.LG) — submitted 7 Dec 2026; preprint, 21 pages.
**Authors:** Maximilian Burzer, Tobias King, Till Riedel, Michael Beigl, Tobias Röddiger
**Link:** https://arxiv.org/abs/2612.11125

**Why it matters:** The Observatory has collected a month of evidence that MAC counts mispredict edge cost, but almost none of it tested a replacement predictor on a plain Cortex-M. This paper does: it measures where MACs fail on the Cortex-M33 of an nRF5340, replaces them with a cost model of the actual CMSIS-NN kernels, quantifies the gap (4.5% vs 46% median error on unseen models), and then shows the model is useful for design, not only for diagnosis. All code, firmware and measurements are released.

**Technical summary:** Latency sets energy per inference on wearables, and models are usually designed to minimise MACs. Profiling int8 CMSIS-NN kernels shows the cost per MAC depends on the kernel and on each layer's shape, so operators with few MACs can dominate latency. The authors fit a cost model of these kernels and use it to design MicroHAR, a convolutional architecture built from the cheap kernels that views each window at two time scales (brief and sustained patterns). On 16 datasets it matches the most accurate of seven baselines, TinierHAR, in macro-F1 (80.6 vs 80.3%) with 6.26x lower measured latency and 12x lower peak RAM, and is 2.65x faster on the board than the fastest neural baseline, LITEWAY-Light, at higher macro-F1 (80.6 vs 79.0%).

**Novelty assessment:** High for the MCU tier. Per-kernel latency models exist for other platforms, but a released, measured CMSIS-NN cost model with an explicit head-to-head against MAC-based prediction and a design that exploits it is new as far as the abstract shows. Caveats: one core (Cortex-M33) and one library; the abstract does not say whether the per-kernel differences come from memory access, SIMD coverage or loop overhead, which matters for how this evidence is filed (see Signals). Read at abstract level only.

**Relevance score:** 5/5 — directly reusable for any Cortex-M model design in the lab; the strongest MCU-tier evidence so far for the `memory-traffic-as-edge-cost-model` candidate, and a candidate for a `02_Papers/` record.

---

## 2. Repurposing Microcontroller Graphics Engines for Deep Learning Inference

**Source:** arXiv:2612.10988 (cs.AR, cs.LG) — submitted 7 Dec 2026 (v2 8 Dec); under review.
**Authors:** Savitha Viswanadh Kandala, Rajashekar Reddy Chinthalapani, Supun Kuruppu, Aditya Anirudh Jonnalagadda, Ambuj Varshney
**Link:** https://arxiv.org/abs/2612.10988

**Why it matters:** Wearables and appliances with a display already carry a graphics engine on the MCU, and it sits idle whenever the screen is off or static. The paper treats it as a free accelerator: no new silicon, and it works alongside an on-chip NPU rather than competing with it. To the authors' knowledge (and the Observatory's records) this is unexplored.

**Technical summary:** The authors characterise five graphics engines on four commodity MCUs and show how their drawing operations can implement core layers (convolutions, activations, pooling). A compiler then maps model operations across the CPU and the graphics engine to optimise latency, energy or CPU busy time within an accuracy limit. Across eight sensing models (audio, vision, motion), execution is 1.16–1.47x faster, uses 1.17–1.30x less energy and cuts CPU busy time by 1.28–1.80x on average, depending on the board, against SIMD-optimised CPU-only execution. A camera-and-display prototype shows that inference offload does not contend with display operations. In a smart-glasses use case the graphics engine prepares camera frames for an on-chip NPU, raising the frame rate 5.2x while leaving the CPU free 96% of the time. The compiler is open source.

**Novelty assessment:** High. A new accelerator class at the MCU tier, with a working compiler and measurements on commodity boards. Caveats: gains over SIMD CPU code are modest (under 1.5x), the "within a specified accuracy limit" wording implies the drawing-operation mapping is not always exact, and the abstract does not name the MCUs or engines. Read at abstract level only.

**Relevance score:** 4/5 — a fresh hardware idea for [[Cortex-M]]-class devices and a good match for STM32 boards with a graphics accelerator already in the lab.

---

## 3. Sparrow: Resource-Efficient On-Device Learning from Limited Outcome Information

**Source:** arXiv:2612.14958 (cs.LG) — submitted 9 Dec 2026; accepted at DATE 2027 (regular paper).
**Authors:** Hongbo Liu, Nasrin Razmi, Andres Gomez
**Link:** https://arxiv.org/abs/2612.14958

**Why it matters:** Most MCU on-device learning work assumes labels or a reward signal and adapts a classifier. Sparrow targets cyber-physical controllers that only observe coarse outcomes after deployment, and accounts explicitly for the adaptation state it keeps in memory. It runs the whole loop, inference and adaptation, on an STM32L476RG, and is peer-reviewed at a core venue.

**Technical summary:** An algorithm–system co-design. Physical behaviour is represented by an application-defined categorical distribution; the desired redistribution of probability mass is mapped to controller-parameter updates through local sensitivity. Restricting which parameters are updated and updating intermittently keeps overhead small. Evaluated on three control benchmarks and in hardware-in-the-loop. In a simulated driving benchmark Sparrow stays within 4.14 percentage points of a reward-based reinforcement-learning baseline in mean success across the tested event budgets, while the baseline needs 78.6x as much accounted adaptation-state memory. With actor inference and all adaptation computation on the STM32L476RG, success rises from 57.1% to 81.5%.

**Novelty assessment:** Moderate-to-high. Learning from outcome categories through local sensitivity, with memory accounted, is a distinct route from last-layer gradient updates or forward-only training. Caveats: control benchmarks only, the driving result is simulated, and the abstract gives no energy or time per update. Read at abstract level only. Google Scholar also surfaced it (step 4).

**Relevance score:** 4/5 — extends [[On-device_Learning]] from classification to control at the Cortex-M4 tier with explicit resource accounting.

---

## 4. Reflact: Resilient Decentralized Federated Learning for Embedded Intelligence in Wireless Mesh Networks

**Source:** arXiv:2612.10705 (cs.LG) — submitted 7 Dec 2026; preprint.
**Authors:** Alexander Gräfe, Carsten Herrmann, Marco Zimmerling, Sebastian Trimpe
**Link:** https://arxiv.org/abs/2612.10705

**Why it matters:** Federated learning papers for IoT are numerous and mostly simulated (this week's listing alone has half a dozen). Reflact is a hardware result: 48 ultra-low-power devices in an eight-hop mesh, no server and no single point of failure. That makes it one of the few data points in [[Federated_Learning]] where the communication protocol and the learning method were designed together and run on real nodes.

**Technical summary:** The key idea is to carry advanced server-oriented federated methods into a decentralized, server-less multi-hop setting. Reflact combines a communication protocol tailored to this kind of decentralized learning with federated methods adapted to low-power wireless constraints, giving privacy preservation and fault tolerance. The authors report the first hardware implementation of resilient embedded decentralized federated learning at scale and state that it reaches server-level performance and integrity.

**Novelty assessment:** Moderate-to-high on the systems side. The abstract gives no numbers beyond the deployment size (48 devices, eight hops): the models, tasks, energy per round and the fault model are not stated, so the "server-level" claim cannot be weighed yet. Read at abstract level only; Google Scholar also surfaced it.

**Relevance score:** 4/5 — a rare real-hardware federated result at the ultra-low-power tier; worth a full read before citing figures.

---

## 5. A Cross-Stack Evaluation of Embedded Neural Network Inference on Three Cortex-M Platforms: Quantization and Runtime Effects

**Source:** MDPI Electronics 2026, 15(24), 5812 — published 11 Dec 2026; open access.
**Authors:** Viviane Ishimwe, Mirco Mongilli, Guido Matrella, Paolo Ciampolini (University of Parma), Eraste Rukundo (INES–Ruhengeri)
**Link:** https://doi.org/10.3390/electronics15245812 (page: https://www.mdpi.com/2079-9292/15/24/5812)

**Why it matters:** A small, controlled, peer-reviewed counterpart to item 1: one fixed model, three Cortex-M cores, three software stacks. It shows that "quantize to INT8 and it gets faster" is not safe on microcontrollers, and that neither clock frequency nor bit width predicts latency without knowing the runtime and its kernels. Useful as teaching material and as a citable data point for [[TensorFlow_Lite_Micro]] and [[CMSIS-NN]].

**Technical summary:** A dense ECG classifier (140–32–16–5, 5,125 parameters, ECG5000) is deployed in five configurations on each of three STM32 boards: NUCLEO-L4R5ZI (Cortex-M4, 120 MHz), STM32F746G-DISCO (Cortex-M7, 216 MHz) and STM32H573I-DK (Cortex-M33, 250 MHz), using STM32Cube.AI, reference TFLM and TFLM with CMSIS-NN, in Float32 and full INT8 (post-training). All 15 deployments match their host-side class predictions on 1,000 test records. INT8 cuts latency by 37–39% with STM32Cube.AI, but reference TFLM gets slower with INT8 on the M4 and M33. CMSIS-NN cuts TFLM INT8 latency by 41–55% for about 25–29% more flash. STM32Cube.AI INT8 is fastest on every board, with CMSIS-NN-backed TFLM 1.8–10.3% behind. The M7 board beats the higher-clocked M33 board in four of five configurations.

**Novelty assessment:** Low-to-moderate. The findings are consistent with known behaviour of reference TFLM kernels, but a clean cross-stack table with released firmware, link maps and per-record outputs is useful. The authors state the limits: one tiny fully-connected network, one run per configuration, energy estimated from assumed power profiles (not measured), no operator-level profiling, and a non-standard data split with about 57.7% balanced accuracy. The original training and split scripts were not recovered. Read at full-text level.

**Relevance score:** 3/5 — modest scope, but peer-reviewed, reproducible and on boards the lab uses.

---

## Also noted this week (not selected, kept for provenance)

- **RegLUT: Register-Blocked Lookup for Batched Ternary LLM Inference on Edge CPUs** — arXiv:2612.08817 (Tran, Do). Abstract read: on an Apple M1 a 4-bit multiply kernel that reads more than twice the weight bytes beats the best batched lookup-table kernel; the authors argue lookup kernels optimise the wrong cost, since partial sums kept in memory spill out of L1, and give a cost model from measured instruction rates. RegLUT keeps partial sums in vector registers: up to 1.69x faster prefill than Vec-LUT and up to 28% less energy across four models and four edge CPUs, bit-exact. [[Generative_EdgeAI]] / [[Cortex-A]]. https://arxiv.org/abs/2612.08817
- **When FLOP-based Latency Rankings Reverse Across Accelerator Generations** — arXiv:2612.08656 (Kumar et al.; 4 pages). Abstract read: a roofline crossover predicts when a workload with fewer operations but more bytes of traffic becomes slower; a two-stage projection is faster than a dense one on TPU v5p (ratios 0.74–0.83) and slower on TPU v6e (1.05–1.18). Datacenter accelerators, not edge; recorded as a clean statement of the bytes-versus-FLOPs argument. https://arxiv.org/abs/2612.08656
- **From Dynamic Gating to Static Masks: Learned Channel Pruning for YOLO, Measured from Consumer GPUs to the Edge** — arXiv:2612.06692 (Acosta Pozo, Jung). Abstract read: what removed channels buy depends on the device — nothing at batch 1 on consumer GPUs, 1.5–7% in FP16 on a Jetson Orin Nano, up to 13% faster and 15% less energy on the older Jetson TX2; dynamic gating is reported as a negative result. [[Pruning]] / [[Edge_GPU]]. https://arxiv.org/abs/2612.06692
- **ASIQ: Adaptive-Scale Integer Quantization and FeFET-RRAM Computing-in-Memory Co-Design** — arXiv:2612.16186 (Yao et al.; DATE 2027). Abstract read: low-bit integer mantissas with per-weight discrete scales, stored in a 1FeFET-1RRAM cell; at a 5-bit budget, L2 quantization error falls 24.5% on ViT-Base and 28.4% on Qwen2.5-7B against INT5; evaluated with CIM simulators and measured FeFET characteristics. [[In-Memory_Computing]] / [[Quantization]]. https://arxiv.org/abs/2612.16186
- **From Offline Pretraining to In-Situ Adaptation: Feedback Control Optimizer for Spiking Neural Networks** — arXiv:2612.13175 (Wen, Yang, Schiek, Strachan). Abstract read: recurrent SNN pretrained offline with BPTT, readout adapted on chip with a local feedback-control rule; recovers most accuracy lost to aggressive post-training quantization and stabilises accuracy under simulated device mismatch. [[Event-Driven_Neuromorphic_Accelerators]] / [[On-device_Learning]]. https://arxiv.org/abs/2612.13175
- **Locality and redundancy: attempts at learning without end-to-end back-propagation** — arXiv:2612.09117 (Rubbi, Garau, Conci, Yildirim, Iacca). Abstract read: a candid report of five lines of work; greedy local training of vision transformers saturates after three or four blocks (37% vs 60% on ImageNet-100). A useful negative result for memory-light on-device training. https://arxiv.org/abs/2612.09117
- **LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs** — arXiv:2612.08874 (Park et al.). Abstract read: 3.30–5.72x over autoregressive decoding and 2.22–3.88x over self-speculative baselines on two smartphones, identical outputs; names KV-cache access across loop depths as a cost. https://arxiv.org/abs/2612.08874
- **SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment** — arXiv:2612.11081 (Kalra, Bieman, Sapra; ASP-DAC 2027). Abstract read: nested sub-transformers from a pretrained ViT with incremental parameter loading; up to 2x faster and 65% lower energy per inference on Jetson Orin. [[Vision]] / [[Edge_GPU]]. https://arxiv.org/abs/2612.11081
- **An Energy Efficient Reconfigurable Edge AI Engine for Autonomous Imaging Satellites** — arXiv:2612.09430 (IEEE Aerospace 2027). Abstract read: dynamic partial reconfiguration with ILP slot mapping on a Kria KV260; about 2.75x lower power than a static design for 8% more inference time. [[FPGA]]. https://arxiv.org/abs/2612.09430
- **Myla** (MoE inference on older CPU–GPU systems, arXiv:2612.13878) and **the Raspberry Pi 5 anomaly-detector audit** (arXiv:2612.08434; a one-line rolling z-score beat the learned detector, 0.91 vs 0.54 average precision on synthetic data) — abstracts read, outside the core tier or scope.
- **MDPI, full text read, not selected:** *Developing Explainable TinyML Models for Early Fault Detection in Industrial Machinery* (Computers 15(12), 879; published 1 Dec 2026; https://doi.org/10.3390/computers15120879). A decision tree on the device refers low-confidence samples to an edge MLP; latency on ESP32 and Cortex-M4 is estimated analytically, not measured, and logistic regression alone matches the hybrid on two of three datasets. [[Predictive_Maintenance]].
- **Google Scholar, snippet level only:** *On-Device Learning on Extreme-Edge Platforms* (G. C. Cioflan, ETH Zurich doctoral thesis, added about 3 days ago; https://www.research-collection.ethz.ch) — a likely reference text for [[On-device_Learning]]; *Gradient-Free On-Device Calibration for Cross-Subject Gym-Exercise Recognition on a Cortex-M4F* (Ardy, Putro, Leu; IEEE Embedded Systems Letters, about 12 days ago); *CEReBrO: Compact Encoder for Representations of Brain Oscillations* (Bucagu, Ingolfsson, Dimofte et al.; IEEE journal, about 18 days ago). Not evaluated.
- Listing-level only: **Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection** (arXiv:2612.17247), **Federated Learning with Locally Learned Spiking Neural Networks** (arXiv:2612.14881), **VoxNexus-ASR-v1** compact on-device streaming ASR (arXiv:2612.14803), **Query-Aware Layer Pruning for On-Device Video VLMs** (arXiv:2612.12571), **EdgeWAM** one-step world action model for low-cost edge manipulation (arXiv:2612.08581), **Physics-based Analytical+Neural Model of Current-based CiM Arrays** (arXiv:2612.14123), **W3-PPG** multi-wearable PPG dataset (arXiv:2612.15102), **Open Industrial IoT Datasets for Smart Manufacturing** (arXiv:2612.16578; Internet of Things journal), and a revision of **Efficiency of 16-Bit Quantization for Temporal Convolutional Networks on ARMv7E-M Microcontrollers** (arXiv:2610.03402).
- **Search coverage this cycle:** arXiv via the advanced search described above (both result pages read). For IEEE Xplore, ACM DL, MDPI, ScienceDirect and SpringerLink, the `site:` operator inside the query again returned mostly arXiv and aggregator pages; restricting the search tool to each publisher's domain worked much better and returned publisher pages directly (nine queries in total). Only MDPI yielded items that could be dated to the last two weeks; IEEE, ACM, Elsevier and Springer results could not be dated from the listing and none was selected, which is thin coverage, not evidence of absence. **Google Scholar ran** through Claude in Chrome with six date-sorted queries (Frameworks, Algorithms, Security, Hardware/Applications branches: CMSIS-NN latency prediction, two phrasings; on-device learning on microcontrollers; side-channel model extraction on microcontrollers; decentralized federated learning on low-power mesh; HAR on microcontrollers). One returned nothing; the Security query returned nothing newer than 55 days. Results from the past week were Sparrow (item 3), Reflact (item 4) and the ETH thesis above. No institutional full-text check was performed.

---

## Signals for the knowledge base

- **Memory traffic as the edge cost model** (`memory-traffic-as-edge-cost-model`, `watching`): this is the week the MCU tier answered. MicroHAR tests MAC-based latency prediction against a kernel cost model on a Cortex-M33 (46% vs 4.5% median error), and the Parma cross-stack study shows on three Cortex-M cores that bit width and clock frequency do not predict latency without the runtime and kernels. RegLUT (edge CPUs) and the TPU roofline note argue the same point in explicitly memory-hierarchy terms. Evidence appended. Status left at `watching` for one reason: the candidate's bar asks for a memory-traffic cost model tested against MACs on Cortex-M, and MicroHAR's abstract shows a *kernel- and shape-dependent* cost model without saying that memory access is what drives it. A full read of MicroHAR would settle whether the bar is met; it may also show that the candidate is better framed as "kernel-level cost models, not MACs" with memory traffic as one mechanism. This evidence feels unusually strong, and the candidate looks close to `ready_for_review`.
- Not appended, recorded here only: Sparrow, the gradient-free Cortex-M4F calibration paper (Scholar, snippet), the SNN feedback-control optimizer and the negative results on local learning all concern training on the device without full back-propagation. That thread was resolved in `consolidation_history.yaml` on 2026-12-11 (`integer-only-npu-constrained-on-device-training-mcu`), so it is not reopened; the new papers are natural additions to [[On-device_Learning]] at the next consolidation.
- Single data points, no candidate: idle graphics engines as MCU accelerators (item 2) is a new idea with one paper; Reflact is one hardware result for [[Federated_Learning]]. No new candidate was created this week.

Strongest candidates for a `02_Papers/` deep-analysis record: item 1 (MicroHAR), because its full text decides the status of the cost-model candidate; then item 2 (graphics engines) for its novelty.

---

## Suggested thesis / research hooks

- **Is the CMSIS-NN kernel cost model a memory model?** Re-fit MicroHAR's released measurements with bytes loaded and stored per kernel as the only predictors, and compare with the kernel model and with MACs; repeat on a Cortex-M4 and M7 using the Parma study's boards. A well-scoped Master's thesis that would directly resolve an open Observatory question.
- **Graphics-engine offload on STM32 boards:** port one MLPerf Tiny model to the released compiler on a board with a 2D graphics accelerator, and measure where the accuracy limit binds and how the gain compares with CMSIS-NN alone.
- **Outcome-driven adaptation beyond control:** test whether Sparrow's categorical-outcome update can personalise a wearable classifier (HAR or biosignals) from sparse user feedback, with its adaptation-state accounting, against last-layer gradient updates.
- **Decentralized federated learning under real radio conditions:** reproduce a small Reflact-style mesh on lab nodes and report energy per round and behaviour under node loss, the figures the abstract does not give.
