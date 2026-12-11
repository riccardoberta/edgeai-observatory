# In-Memory Computing

In-memory computing (IMC), also called compute-in-memory (CiM), performs the multiply-accumulate operations of a neural network inside the memory array that stores the weights, instead of moving the weights to a separate arithmetic unit. In the analog form covered here, weights are stored as the conductance of non-volatile memory cells such as phase-change memory (PCM), resistive RAM (ReRAM, also called memristors) or magnetic tunnel junctions (MTJs); applying input voltages to the array produces currents that sum along each column, so a whole matrix-vector product is computed in one step, and analog-to-digital converters (ADCs) read the result. Because the weights never leave the array and survive power-off, the approach attacks the data-movement cost that dominates edge inference and allows idle power gating without reloading weights.

The price is imprecision: analog cells vary from device to device, drift over time and with temperature, and are read through ADCs of limited resolution, so the computed result is not exactly the digital one. The concept therefore covers both the hardware (arrays, peripheral circuits, the digital system around them) and the techniques that make imperfect analog compute usable. Digital compute-in-memory designs built from SRAM and fixed-function digital accelerators belong to [[NPU]]; event-driven and spiking hardware belongs to [[Event-Driven_Neuromorphic_Accelerators]].

## Evolution of the concept

Analog in-memory computing for edge AI has moved from device and circuit studies to fabricated systems-on-chip that embed an analog array inside a complete digital system, and three independent fabricated designs now span different memory technologies and workloads. [[2026_Song_MemristorIMCSoC|Song et al. (2026)]] report a 65 nm memristor-crossbar SoC whose zig-zag selection-line topology raises weight utilisation of depthwise-convolution layers to about 100%, measured at 21.3 TOPS/W at 100 MHz, and reach 80.36% on Visual Wake Words with a tailored MobileNetV1, on par with a 4-bit software model; this is the first anchor that addresses the lightweight convolution operators typical of TinyML vision rather than only dense layers (the record is based on the abstract, since the full text could not be retrieved). [[2026_Nadalini_MEGATRON|Nadalini et al. (2026)]] place a 4 Mi-cell PCM array (two cells per signed 4-bit weight, 512x512 matrix-vector products with 8-bit inputs) next to an eight-core RISC-V cluster and a digital accelerator for non-linearities in 28 nm FD-SOI, measuring 57.5 TOPS/W on matrix-matrix work; its language-model results are modeled on a larger hypothetical configuration rather than measured end to end, which marks how far analog IMC still is from running generative workloads on chip. [[2026_Fan_ReCIMHD|Fan et al. (2026)]] use a foundry 40 nm ReRAM macro for hyperdimensional computing and learning on chip, measuring 75.8 TOPS/W in ReRAM-only mode and 44.17 TOPS/W when 10% of dimensions are kept digital.

Earlier proposals were evaluated mainly by circuit simulation. [[2026_Razi_FALCON|Razi et al. (2026)]] combine MTJ-based in-memory arithmetic with stochastic computing, encoding values as bit-streams that tolerate localized errors, and evaluate the design with HSPICE simulations on a 14 nm FinFET model with Monte Carlo variation; it shows the device family is broader than PCM and ReRAM, but it is not fabricated evidence.

Read across these designs, four strategies for living with analog imperfection appear. The first is to *tolerate* errors architecturally: FALCON's stochastic encoding, and the differential multi-cell weight mappings of MEGATRON and ReCIM-HD. The second is to *calibrate* the hardware at run time, as MEGATRON does with an on-chip calibration controller. The third is *selective precision*: ReCIM-HD keeps the accuracy-critical 10% of dimensions digital and recovers 1.91-8.46 points of accuracy while staying 9.32x more efficient than an all-digital design, which turns the analog/digital split into a design variable rather than a fixed choice. A fourth strategy, statistically certifying which imperfect chip in a pool can be trusted for a given input, has so far been proposed only in simulation and is listed under open problems.

The concept connects to [[On-device_Learning]]: gradient-free learning rules such as hyperdimensional prototype updates map directly onto analog arrays, which is why the most complete learning-capable design (ReCIM-HD) is also the one that most explicitly manages analog error.

## Key papers

[[2026_Song_MemristorIMCSoC]] — fabricated 65 nm memristor in-memory-computing SoC with a zig-zag selection-line topology for depthwise convolution; 21.3 TOPS/W measured and 80.36% on Visual Wake Words (abstract-level record).

[[2026_Nadalini_MEGATRON]] — fabricated 28 nm SoC combining a PCM analog compute-in-memory array with a RISC-V cluster and digital accelerators, 57.5 TOPS/W on matrix-matrix work; generative-model results are modeled, not measured end to end.

[[2026_Fan_ReCIMHD]] — fabricated 40 nm hyperdimensional-computing learning accelerator on a hybrid digital/ReRAM compute-in-memory macro, where the digitally protected fraction of dimensions trades efficiency for accuracy.

[[2026_Razi_FALCON]] — simulated MTJ in-memory stochastic-computing architecture that tolerates process variation and thermal noise through bit-stream encoding.

## Open problems

No fabricated analog IMC chip in this set reports end-to-end measured accuracy, latency and energy for a complete MLPerf-Tiny-class or generative workload together with drift and temperature behaviour over time, so claims at system level still rest on models. How large the digitally protected fraction must be for a given workload, and whether it can be chosen before deployment, is open. Statistical certification of imperfect accelerators — bounding each chip's error rate so that a fleet of heterogeneous analog devices can be used with a guaranteed error budget — has been proposed only in simulation and with no specific memory technology. Toolchain support is largely absent: none of these designs is targeted by the mainstream TinyML runtimes ([[TensorFlow_Lite_Micro]], [[CMSIS-NN]]), so model mapping, ADC-resolution choices and calibration are hand-crafted per chip.

## Research ideas

A sensitivity-driven method that decides, per layer or per dimension, which part of a model runs on analog arrays and which stays digital, validated against measured chip behaviour rather than a noise model. A small benchmark of drift and temperature effects for analog IMC on standard TinyML workloads (Visual Wake Words, keyword spotting), reported alongside accuracy and energy.

## Possible thesis topics

Mapping a TinyML benchmark model onto a simulated analog IMC array with realistic device variation and ADC quantization, and comparing tolerate, calibrate and selective-precision strategies on accuracy versus energy (Master's). Hyperdimensional or prototype-based on-device learning designed for analog IMC hardware, with a study of how analog error affects learning rather than only inference (PhD).

## Links

[[NPU]], [[RISC-V]], [[On-device_Learning]], [[Event-Driven_Neuromorphic_Accelerators]], [[Quantization]], [[Generative_EdgeAI]], [[Vision]]
