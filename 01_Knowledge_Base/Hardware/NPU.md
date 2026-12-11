# NPU (Neural Processing Unit)

An NPU is a chip or chip block purpose-built to accelerate neural-network inference — matrix multiplication at high throughput and low power — increasingly included alongside the CPU in modern edge SoCs, from mobile Cortex-A chips (see [[Cortex-A]]) to dedicated edge devices such as Google's Coral/Edge TPU products.

## Evolution of the concept

NPUs emerged as fixed-function, ASIC-class (application-specific integrated circuit) accelerators specifically designed for neural-network inference. The line starts with [[2014_Chen_DianNao|Chen]] et al.'s DianNao (2014), the first widely-cited small-footprint ASIC accelerator design specifically for machine-learning workloads, which established the basic architectural recipe — dedicated on-chip buffers and a fixed-function arithmetic datapath, to avoid the memory-bandwidth and energy cost of general-purpose CPU/GPU execution — that essentially all later NPU designs build on.

The following year, [[2017_Chen_Eyeriss|Chen]] et al.'s Eyeriss (2017) reframed the design problem around *data-movement energy* rather than raw compute, introducing the Row-Stationary dataflow and a general dataflow taxonomy (weight-stationary, output-stationary, no-local-reuse, row-stationary — different strategies for which values stay fixed in a compute unit's local memory while others stream past). This taxonomy became the standard vocabulary for reasoning about accelerator energy efficiency across the memory hierarchy, a framing later NPU papers, including hardware/software co-design work, implicitly build on. [[2017_Sze_EfficientProcessingDNNTutorialSurvey|Sze]], Chen, Yang, and Emer's tutorial and survey (2017) — by the same MIT lead authors behind Eyeriss, and the single most-cited reference in the entire field — presents this same dataflow taxonomy and the full efficient-DNN-processing design space at teaching depth.

Early evaluation of NPU hardware relied largely on vendor-reported peak-performance figures. The field's understanding deepened substantially with large-scale empirical characterization studies: Yazdanbakhsh et al. swept roughly 423,000 CNN variants across real Edge TPU hardware, surfacing interpretable microarchitectural bottlenecks and enabling learned performance/energy estimators that can substitute for exhaustive on-device measurement — a capability directly useful for hardware-aware neural architecture search (see [[NAS]]).

Recent industrial designs show the field converging on hardware/software co-design as the key lever beyond raw peak-throughput scaling. Samsung's 4-nanometer flagship-mobile NPU ([[2023_Park_MultiModeNPU|Park]] et al., 2023) tackles workload-precision diversity with a unified multi-precision datapath plus hardware-utilization-aware scheduling. NXP's eIQ Neutron ([[2025_Bamberg_eIQNeutron|Bamberg]] et al., 2025) attacks the same general utilization problem from the compiler side, using constrained-programming-based scheduling co-designed with a flexible NPU datapath, reaching an average 1.8x (peak 4x) speedup over a comparable embedded NPU/compiler stack at equal peak throughput and memory.

A 2026 open-hardware example, Tanase's dual-core RISC-V edge-AI architecture, applies the same era's utilization-maximizing philosophy at a smaller scale: rather than a dedicated per-core NPU, two RISC-V cores share a single multiply-accumulate unit through priority-based arbitration, with a tightly coupled NPU opportunistically claiming idle cycles for CNN inference — evidence that the shared/opportunistic-resource idea from mobile-class NPU scheduling is now reaching lightweight, open-instruction-set edge cores.

**Operator-set compatibility as the binding deployment constraint.** At the microcontroller tier, where NPUs such as ST's Neural-ART (on the STM32N6, beside a Cortex-M55) are now integrated on-chip, the question that decides whether a model benefits from the accelerator is often not its parameter count or MAC count but whether every operator in its graph belongs to the accelerator's supported set and fits its static, integer execution model. Unsupported operators fall back to the host CPU, and tensors that exceed the on-chip activation memory cannot be placed at all. [[2026_Panahi_NPLSD|Panahi et al. (2026)]] make this explicit operator by operator for a transformer line-segment detector on the STM32N6: only the convolutional backbone and the linear projections map to the NPU, while softmax, LayerNorm, grid-sampling and top-k selection fall back to the Cortex-M55 and an attention score tensor of roughly 39 MB cannot be placed in the roughly 4.2 MB activation SRAM; the remedy is to rebuild the model exclusively from supported operators (convolution, ReLU/Clip, add, concat, nearest resize, max-pool). Their accuracy results are simulation-level (int8 graphs executed in ONNX Runtime), so the paper documents the constraint rather than on-silicon performance. [[2026_Laroche_LiSenNetEmbedded|Laroche and Olsson (2026)]] provide the measured counterpart on the same NPU for speech enhancement: a frequency-axis recurrent layer cannot be imported as a supported operator (unrolling it stalls the compiler), so it is replaced by convolutional mixers, LayerNorm by folded batch normalization and unsupported activations by ReLU6, yielding a fully int8 graph with no host fallback that runs at a real-time factor of 0.30 on device; recomputing the receptive field statelessly instead of carrying state between calls is an order of magnitude slower with identical weights, so execution structure, not arithmetic, sets latency. [[2026_Capogrosso_TinyMLCubeSat|Capogrosso and Magno (2026)]] restrict an Earth-observation pipeline for CubeSats to convolutional networks precisely because they maximize Neural-ART operator coverage, reporting 0.68-6.45 mJ and roughly 3-30 ms per inference on an STM32N6 board; there the operator mapping is the vendor toolchain's own partitioning rather than a measured design variable.

The same constraint extends beyond inference: because the Neural-ART exposes no backward-pass primitives, [[2026_Amaral_QScheduler|Amaral et al. (2026)]] train on it with zeroth-order (forward-only) gradient estimates, leaving perturbation generation and weight updates to the Cortex-M55 (see [[On-device_Learning]]). One tier up, [[2026_Shin_INT8Portability|Shin (2026)]] shows that vendor NPUs also "own" quantization: an externally quantized graph is silently mis-executed on one NPU and rejected at compile time on another, so only the vendor-native quantization path works. Read together, these papers move the practical definition of an edge NPU away from a throughput figure toward a contract made of a supported operator set, native datatypes, static graph shapes and an activation-memory ceiling, enforced by the vendor compiler. Analog in-memory accelerators, which compute inside non-volatile memory arrays rather than in a digital datapath, are treated separately in [[In-Memory_Computing]], and Jetson-class GPU SoCs in [[Edge_GPU]].

## Key papers

[[2014_Chen_DianNao]] — the foundational fixed-function neural-network accelerator ASIC architecture, establishing the dedicated-buffer/fixed-datapath design pattern that essentially all subsequent NPUs (including mobile and edge NPUs) descend from.

[[2017_Chen_Eyeriss]] — silicon-validated 65 nm CNN accelerator introducing the Row-Stationary dataflow and a general dataflow taxonomy, establishing data-movement energy (not raw compute) as the central NPU design metric.

[[2017_Sze_EfficientProcessingDNNTutorialSurvey]] — the field's single most-cited reference, a comprehensive tutorial covering DNN hardware fundamentals through the full dataflow taxonomy, by the same MIT authors behind Eyeriss.

[[2021_Yazdanbakhsh_EdgeTPUEvaluation]] — large-scale empirical characterization of Edge TPU accelerators across roughly 423,000 CNN variants, producing microarchitectural insights and learned latency/energy estimators.

[[2023_Park_MultiModeNPU]] — silicon-validated 4-nanometer mobile NPU with a unified multi-precision datapath and hardware-utilization-aware scheduling for an 8K multiply-accumulate array.

[[2025_Bamberg_eIQNeutron]] — NPU/compiler co-design using constrained-programming-based scheduling, reaching 1.8x average (4x peak) speedup over a comparable embedded NPU/compiler stack.

[[2019_Ignatov_AIBenchmarkSmartphones]] — vendor-neutral benchmark suite covering mobile NPUs/AI accelerators across major commercial Cortex-A SoCs, giving an apples-to-apples view that complements single-vendor characterization studies.

[[2025_Chen_HeteroInfer]] — heterogeneous GPU+NPU parallel execution for on-device LLM inference, splitting compute-bound "prefill" and bandwidth-bound "decode" phases across both accelerators on shared SoC memory.

[[2026_Absar_HexagonMLIR]] — MLIR-based compilation stack targeting Hexagon NPUs, reusing MLIR's dialect/lowering infrastructure instead of a bespoke NPU toolchain.

[[2026_Bryngelson_AppleNeuralEngine]] — reverse-engineered architecture, programming model, and measured roofline (compute ceiling, bandwidth ceiling, dispatch-latency floor, energy efficiency) of Apple's Neural Engine across the A11–A18/M1–M5 chip families, since Apple publishes no official specification.

[[2026_Tanase_DualCoreRISCVEdgeAI]] — open, silicon-agnostic dual-core RISC-V edge-AI architecture sharing a single multiply-accumulate unit across cores via priority-based arbitration, with a tightly coupled NPU opportunistically claiming idle cycles for CNN inference.

[[2026_Razi_FALCON]] — Magnetic Tunnel Junction in-memory stochastic-computing architecture (evaluated by circuit simulation), an emerging-non-volatile-memory design point outside the fixed-function NPU mainstream; treated in [[In-Memory_Computing]].

[[2026_Panahi_NPLSD]] — operator-by-operator analysis of why a transformer line-segment detector cannot use the STM32N6 Neural-ART NPU, and two detectors rebuilt exclusively from the supported operator set (simulation-level accuracy results).

[[2026_Laroche_LiSenNetEmbedded]] — measured STM32N6 redesign of a speech-enhancement network around the NPU's supported operators (no recurrent layers, folded normalization, ReLU6), with a fully int8 graph at a real-time factor of 0.30 and an order-of-magnitude penalty for stateless execution.

[[2026_Capogrosso_TinyMLCubeSat]] — CubeSat Earth-observation pipeline on an STM32N6 restricted to convolutional networks to maximize Neural-ART operator coverage, with per-inference energy of 0.68-6.45 mJ.

[[2026_Amaral_QScheduler]] — zeroth-order on-device training on the STM32N6 Neural-ART, forced by the NPU's lack of backward-pass primitives.

[[2026_Shin_INT8Portability]] — cross-platform INT8 measurement study showing that vendor NPUs accept only their own quantization path, one silently mis-executing an externally quantized graph.

## Open problems

How well do learned latency/energy estimators generalize to non-CNN architectures (small transformers, RNNs) now common in TinyML research? How do Edge TPU's microarchitectural bottlenecks compare to other NPU families (Arm Ethos, CEVA NeuPro) on the same model set — is there a generalizable theory of NPU bottlenecks, or is it largely vendor-specific?

Operator coverage is documented per vendor and per toolchain release, but there is no portable way to state, before training, which architectures an MCU-class NPU will execute fully, how much falls back to the host, and at what cost. The operator-set evidence is so far concentrated on one accelerator family (ST Neural-ART) and partly simulation-level; whether Arm Ethos-U, NXP Neutron or RISC-V NPUs impose the same constraints, and whether attention-style operators will reach this tier in hardware or remain approximated by convolutional redesigns, is open.

## Research ideas

A machine-readable operator-coverage and activation-ceiling description for MCU-class NPUs (Neural-ART, Ethos-U, Neutron) that a hardware-aware [[NAS]] search could use as a hard constraint, validated by measuring host fallback and latency on device.

Building an analogous large-scale performance-characterization study for a different NPU family (for example Arm Ethos-U, used alongside Cortex-M) to test the generality of the learned-estimator approach.

## Possible thesis topics

A cross-vendor study of operator coverage on MCU-class NPUs: port the same small transformer and convolutional models to the STM32N6 Neural-ART and an Arm Ethos-U target, and measure which operators fall back, how much latency and energy the fallback costs, and which convolutional substitutions recover it (Master's).

Extending Edge-TPU-style empirical characterization to non-CNN model families. Using learned NPU performance proxies as a fast hardware-aware fitness function inside a [[NAS]] search loop.

## Links

[[NAS]], [[Cortex-A]], [[Cortex-M]], [[FPGA]], [[RISC-V]], [[On-device_Learning]], [[In-Memory_Computing]], [[Edge_GPU]]
