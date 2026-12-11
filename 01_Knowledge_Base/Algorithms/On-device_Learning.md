# On-device Learning

On-device learning asks whether a deployed device can update its own model from locally collected data — for personalization, adaptation to drift, or privacy (no raw data leaves the device) — instead of the usual approach of training in the cloud and deploying a frozen model. The main obstacle is memory: standard backpropagation needs to store activations, gradients, and optimizer state, which together can be orders of magnitude larger than the SRAM available on a microcontroller.

## Evolution of the concept

[[2022_Saha_MLMicrocontrollerClassHardwareReview|Saha]], Sandha, and Srivastava's review (IEEE Sensors Journal, 2022) covers the full microcontroller-class machine-learning pipeline end to end — algorithm, compression, runtime, hardware — and treats on-device training and adaptation as one explicit stage of that pipeline rather than an isolated topic, making it a useful general entry point.

[[2020_Cai_TinyTL|Cai]] et al.'s TinyTL (2020) identifies *activations*, not weights, as the real memory bottleneck for on-device training, and freezes the network's backbone while training only a small, memory-efficient bias or "lite-residual" module, cutting training memory by up to 12.9x. [[2022_Lin_OnDeviceTraining256KB|Lin]] et al. (2022) build on this insight to make a first concrete, hardware-validated case that full training — not just inference — is possible within a 256 KB memory budget: an algorithm-system co-design combining Quantization-Aware Scaling (keeping training numerically stable in low precision without needing normalization layers), a Sparse Update scheme (updating only a selected subset of weights rather than the whole network), and a dedicated lightweight training engine, validated on real microcontroller hardware. [[2024_Deutel_OnDeviceTrainingQuantizedCortexM|Deutel]] et al. (2024) push further still, keeping the *entire* training loop — forward pass, backward pass, and weight update — in a fully quantized integer representation with dynamic partial-gradient updates, demonstrated across three Cortex-M variants (M0+, M4, M7).

TinyTrain ([[2024_Kwon_TinyTrain|Kwon]] et al., ICML 2024) tackles a second constraint the memory-focused work above leaves open: data scarcity at the edge. It combines task- and memory-aware sparse-update selection with a meta-learning pre-training phase, so that on-device fine-tuning needs less labeled data, validated on real microcontroller and mobile hardware under few-shot conditions.

[[2022_Freitag_OnDeviceTrainingMCUFederated|Freitag]] et al. (2022) provide an earlier, real-hardware data point specifically for combining on-device training with federated learning: implementing the full training loop directly on microcontrollers for a keyword-spotting task, and characterizing — through physical-device experiments rather than simulation — how federated-round frequency trades off against bandwidth usage and training time (see also [[Federated_Learning]]).

**Training under an inference-only runtime.** A newer line of work starts from a different constraint: the deployed device may have a runtime or accelerator that executes only integer forward passes. Three regimes can be distinguished. The first keeps back-propagation but makes it integer-only or memory-budgeted, as in the fully quantized Cortex-M training loop of [[2024_Deutel_OnDeviceTrainingQuantizedCortexM|Deutel et al. (2024)]] and the sparse updates of [[2024_Kwon_TinyTrain|TinyTrain]]. The second avoids the backward pass altogether. Here two sub-cases differ in what is updated: [[2026_Amaral_QScheduler|Amaral et al. (2026)]] update weights with zeroth-order gradient estimates computed from INT8 forward passes on the STM32N6 Neural-ART NPU, which has no backward-pass primitives, and show that the perturbation must be at least one quantization step or the estimate collapses (only the last layer is trained, the accuracy tables are fake-quantization simulations, and the on-device run reports training curves without energy); [[2026_Rehan_FORGE|Rehan et al. (2026)]] instead adapt no weights at all, re-centering per-channel statistics of a batch-norm-folded integer model at test time, recovering 20.9 points on CIFAR-10-C at a measured cost of 8.3 mJ (6.8% overhead) per inference on an ESP32-S3. The third regime splits learning across time and devices: [[2026_Guedes_Hypnos|Guedes et al. (2026)]] run cheap gradient-free prototype updates on a RISC-V microcontroller during daily use and defer rehearsal-based gradient consolidation to a smart charger, reaching 78.6-81.6% on CORe50 NICv2-391 with 22x less learning compute per step than quantized latent replay (FPGA prototype and 28 nm post-synthesis estimates, not silicon). On the hardware side, [[2026_Fan_ReCIMHD|Fan et al. (2026)]] show a fabricated 40 nm chip that learns with hyperdimensional computing in a ReRAM compute-in-memory macro, a gradient-free learning rule that maps naturally onto analog in-memory hardware (see [[In-Memory_Computing]]). Across these papers the cost of adaptation, not its feasibility, is the object of study, yet measured on-device energy for training is still reported by only a minority of them.

## Key papers

[[2022_Saha_MLMicrocontrollerClassHardwareReview]] — broad, full-pipeline review of microcontroller-class machine learning (algorithm, compression, runtime, hardware) treating on-device training and adaptation as one explicit pipeline stage.

[[2022_Lin_OnDeviceTraining256KB]] — algorithm-system co-design (Quantization-Aware Scaling, Sparse Update, and a dedicated Tiny Training Engine) enabling on-device transfer learning within 256 KB of memory, validated on real microcontroller hardware.

[[2020_Cai_TinyTL]] — identifies activations, not weights, as the real memory bottleneck for on-device training, and freezes the backbone while learning only a small memory-efficient bias/lite-residual module, cutting training memory up to 12.9x; an important precursor to the sparse-update approach above.

[[2024_Kwon_TinyTrain]] — task-adaptive sparse-update selection combined with meta-learning pre-training to jointly address compute/memory constraints and data scarcity, validated on real edge hardware under few-shot conditions.

[[2024_Deutel_OnDeviceTrainingQuantizedCortexM]] — keeps the entire training loop (forward pass, backward pass, weight update) in a fully quantized integer representation with dynamic partial-gradient updates, demonstrated across Cortex-M0+/M4/M7.

[[2021_David_TensorFlowLiteMicro]] — the inference runtime whose static-allocation, no-operating-system design underlies many on-device training implementations targeting the same microcontroller-class hardware.

[[2017_Kirkpatrick_OvercomingCatastrophicForgetting]] — Elastic Weight Consolidation, directly relevant to keeping on-device learning stable under non-stationary data (see Open problems below).

[[2025_Gao_TinyMLBearingFaultDiagnosis]] — transfer learning with limited target-domain labels, optimized and deployed directly on an ESP32-S3 microcontroller for industrial fault diagnosis.

[[2022_Freitag_OnDeviceTrainingMCUFederated]] — real-microcontroller implementation of on-device training combined with federated learning for keyword spotting, characterizing the round-frequency/bandwidth/training-time trade-off empirically rather than in simulation.

[[2026_Hubinet_RISCVFloat16Training]] — end-to-end on-device training on a single RISC-V core using the standard scalar/vector float16 ISA extensions; halves training memory versus float32 with minimal quality loss and quantifies the hardware cost of adding float16 support to an FPGA softcore at about +1% logic.

[[2026_Piechocki_Hailo8LAdaptation]] — repurposes a commercial inference-only accelerator (Hailo-8L) for the frozen, INT8-quantized backbone of an on-device training pipeline while a small FP32 head is fine-tuned on the host CPU; up to 15.4x faster wall-clock training than a Raspberry Pi 5 CPU baseline, with post-training-quantization restoration shown to be necessary to preserve feature quality.

[[2026_Chen_Lonic]] — algorithm-hardware co-design for fully local online training of spiking neural networks at INT4 precision, with multiplier-free integer processing arrays; reports 17x and 66x better energy efficiency than an Apple M4 and an Nvidia V100 respectively, and released code.

[[2026_Amaral_QScheduler]] — zeroth-order on-device training with an adaptive number of gradient samples on an INT8 NPU without backward-pass primitives (STM32N6 Neural-ART).

[[2026_Rehan_FORGE]] — forward-only test-time adaptation of batch-norm-folded integer vision models on a microcontroller by re-centering channel statistics, with measured adaptation energy on an ESP32-S3.

[[2026_Guedes_Hypnos]] — dual-phase continual learning: gradient-free prototype updates on a RISC-V microcontroller, deferred gradient consolidation on a charger-side device.

[[2026_Fan_ReCIMHD]] — fabricated 40 nm on-device learning accelerator using hyperdimensional computing on a hybrid digital/ReRAM compute-in-memory macro.

## Open problems

How to make on-device learning robust to non-stationary, continuously drifting data without unbounded memory growth — the intersection with [[Continual_Learning]]. How to extend memory-budgeted training beyond vision transfer learning to other modalities (audio, time series, biosignals). How to combine on-device training with federated aggregation ([[Federated_Learning]]) without compounding memory and communication costs. When the deployed accelerator executes only integer forward passes, which of the gradient-free options (zeroth-order weight updates, statistics re-centering, prototype updates, deferred consolidation) gives the best accuracy per joule, and how far zeroth-order training can go beyond the last layer before its sample cost explodes, has not been compared on common hardware with measured energy.

## Research ideas

A measured, same-board comparison of integer back-propagation, zeroth-order training on an NPU and forward-only adaptation (for example on an STM32N6, which has both a Cortex-M55 and the Neural-ART NPU), reporting accuracy, energy and latency per adaptation step.

A sparse-update training scheme specialized for streaming sensor data (audio, inertial-measurement-unit, biosignals) rather than vision transfer learning. Combining importance-aware weight protection, as in EWC-style continual learning, with a fixed training memory budget, so devices can keep adapting over months without forgetting or running out of memory.

## Possible thesis topics

Extending zeroth-order on-device training on an MCU-class NPU from the last layer to deeper layers, measuring energy per update with a power profiler and comparing against forward-only statistics adaptation (Master's/PhD).

Implementing and benchmarking on-device training for a non-vision EdgeAI task — for example keyword-spotting personalization, or Human Activity Recognition model adaptation to a new user — on real Cortex-M hardware, measuring memory, energy, and accuracy trade-offs against a cloud-trained baseline.

## Links

[[Continual_Learning]], [[Federated_Learning]], [[Quantization]], [[Cortex-M]], [[NPU]], [[RISC-V]], [[In-Memory_Computing]]
