# Edge GPU

An edge GPU is a system-on-chip that pairs a graphics processing unit (GPU) with application-class CPU cores on a single module drawing roughly ten to a hundred watts, typically marketed for robots, vehicles and smart cameras; NVIDIA's Jetson family (Orin, Thor) is the dominant example. Unlike a desktop GPU with its own video memory, the CPU and the integrated GPU share the same physical DRAM, so the CPU's work competes with the GPU for memory bandwidth. Some generations add fixed-function blocks such as deep-learning accelerators beside the GPU.

The tier sits above microcontrollers and smartphone NPUs and below servers. It is where most published robotics, vision-language and small language-model deployments at the edge are measured, and it runs full software stacks (CUDA, TensorRT, llama.cpp, PyTorch), so its behaviour depends heavily on which runtime is used. This concept covers characterization of the hardware tier itself; serving techniques for language models are in [[MoE_Edge_LLM_Serving]] and applications in [[Robotics]] and [[Generative_EdgeAI]].

## Evolution of the concept

Characterization studies of this tier, from four independent groups, converge on one finding: on edge GPU SoCs the GPU is rarely the whole story, because the host CPU, the shared memory bus and the runtime stack decide much of the observed latency and energy. [[2025_Chakraborty_ProfilingJetsonVisionInference|Chakraborty et al. (2025)]] profile concurrent vision inference on Jetson devices and report that headline GPU utilisation can reach 100% while the streaming multiprocessors and tensor cores are only 15-30% busy, with CPU-side thread scheduling and context switching often the bottleneck (the record is abstract-level). [[2026_Taherin_Hydra|Taherin et al. (2026)]] extend characterization to language-model inference across three Jetson generations (AGX Xavier, Orin, Thor), separating prefill and decode phases over 13 models, two backends and five numeric formats, and find that the backend changes where latency appears and that quantization reduces memory traffic and energy without predicting power monotonically.

[[2026_Do_EdgeGPULLMCharacterization|Do et al. (2026)]] give the clearest quantified form of the runtime effect. Across five inference frameworks on Jetson AGX Orin and AGX Thor, per-token GPU kernel time differs by at most about 1.3x at batch size 1, yet end-to-end per-token latency spans 3x on Orin (1.28x on Thor, whose host CPU is faster); energy per token varies more than sevenfold across execution paths; 4-bit paths that a framework does not support natively run slower than fp16; and the share of model families a framework can run at all ranges from 18% to 100%. Memory-heavy CPU work co-located with decoding slows it by 1.43-1.50x on Thor, a direct measurement of the shared-memory bandwidth tax, and a closed-form bandwidth-utilisation model predicts Thor from Orin within 2.7 percentage points. [[2026_Liao_VLMEnergyEdge|Liao et al. (2026)]], measuring vision-language-model inference with an external power meter, find that a Jetson Orin Nano Super GPU and a Raspberry Pi 5 with an add-on NPU reach statistically indistinguishable energy per token, but with different cost structure: the GPU has a 51-81% lower fixed cost per request and the NPU a roughly 30% lower cost per generated token, so which platform is cheaper depends on output length (crossover near 40 tokens); CPU contention cuts decode throughput by 41.5% on the CPU backend but only 8.3% on the GPU backend.

The tier is also the main deployment target for robot policies. [[2026_Ho_FoldQuantVLA|Ho et al. (2026)]] run 4-bit weights and activations natively through TensorRT on Jetson AGX Orin for vision-language-action models, and [[2026_Kim_PrunedVLARecovery|Kim et al. (2026)]] measure a pruned policy on the on-board Jetson Thor of a 6-DoF arm (see [[Robotics]]). In both, the speedup available on the board is bounded by what the runtime supports natively, the same pattern the characterization studies report. This mirrors, one tier up, the operator-set constraint documented for microcontroller NPUs in [[NPU]]: deployability is a property of the hardware-plus-toolchain contract, not of model size alone.

## Key papers

[[2025_Chakraborty_ProfilingJetsonVisionInference]] — microarchitecture-level profiling of concurrent vision inference on Jetson, showing low streaming-multiprocessor utilisation behind high headline GPU utilisation and CPU-side scheduling bottlenecks (abstract-level record).

[[2026_Taherin_Hydra]] — phase-aware characterization of language-model inference across three Jetson generations, backends and quantization levels, with a large released measurement set.

[[2026_Do_EdgeGPULLMCharacterization]] — cross-framework characterization of language-model inference on Jetson AGX Orin and Thor: runtime stack dominates batch-1 latency, model coverage and energy; quantified shared-memory bandwidth tax; closed-form performance models.

[[2026_Liao_VLMEnergyEdge]] — externally metered energy characterization of vision-language-model inference on a Jetson Orin Nano Super GPU versus a CPU-plus-NPU single-board computer, separating per-request and per-token cost.

[[2026_Ho_FoldQuantVLA]] — native 4-bit execution of vision-language-action models through TensorRT on Jetson AGX Orin, validated with real-robot trials.

[[2026_Kim_PrunedVLARecovery]] — pruned and distilled vision-language-action policy measured on the on-board Jetson Thor of a manipulator.

## Open problems

No study in this set uses the fixed-function deep-learning accelerators that some Jetson modules carry beside the GPU, so how much of the tier's efficiency they can deliver for current models is unknown. Thermal behaviour under sustained, enclosed or outdoor operation is rarely measured together with performance. Characterization results are tied to fast-moving framework versions; there is no shared, versioned benchmark for the tier comparable to [[MLPerf_Tiny]] at the microcontroller tier. Where the boundary between "edge GPU" and "laptop or workstation GPU" should be drawn for research claims (a power envelope, a memory budget, shared versus dedicated memory) is not settled.

## Research ideas

A versioned, open characterization harness for edge GPU SoCs that records framework version, power mode, clock locking and co-located CPU load with every measurement, so that results can be compared across papers. A placement study that offloads suitable layers to the fixed-function accelerators of an Orin module and measures the effect on end-to-end latency and energy under shared-memory contention.

## Possible thesis topics

Measuring how co-located CPU workloads (sensor preprocessing, planning) degrade neural inference on a Jetson module through shared memory bandwidth, and evaluating scheduling or memory-partitioning remedies (Master's). A cross-tier comparison of the same perception model on a microcontroller NPU, a smartphone-class NPU and an edge GPU, using a common energy-measurement protocol (Master's/PhD).

## Links

[[NPU]], [[Cortex-A]], [[MoE_Edge_LLM_Serving]], [[Generative_EdgeAI]], [[Robotics]], [[Quantization]], [[MLPerf_Tiny]]
