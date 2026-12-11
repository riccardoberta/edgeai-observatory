# FORGE: Forward-Only Test-Time Adaptation for Integer-Only Vision Models on Microcontrollers

**Full citation:** Rehan, M., Ali, H., Munir, M. A., Amjad, M. (2026). FORGE: Forward-Only Test-Time Adaptation for Integer-Only Vision Models on Microcontrollers. Transactions on Machine Learning Research (08/2026); arXiv:2609.01683 [cs.CV]. SEECS, NUST, Islamabad, Pakistan; FAST-NUCES, Islamabad, Pakistan. Submitted to arXiv 1 September 2026. Peer-reviewed (TMLR, reviewed on OpenReview, forum A45I5p25dd).

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.01683)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. Accuracy results come from simulation of the folded INT8 model (integer-convolution reference validated against the device); energy and latency are measured on a physical ESP32-S3 with a Nordic PPK2, for ResNet-20 only. The adaptation arithmetic is fp32, not integer: the paper claims integer-only convolution execution, not an end-to-end integer adaptation path.

**Linked concepts:** [[On-device_Learning]]

## Abstract summary
MCU vision models are folded (BN merged into convolutions) and quantized to INT8 and run in inference-only runtimes, so neither gradient-based test-time adaptation (TTA) nor forward-only BN-statistic adaptation can run on them. FORGE restores adaptation by re-normalizing each folded convolution's per-channel output to its clean training statistics (beta, |gamma|), estimated with forward passes only. It recovers +20.9 points on CIFAR-10-C against +24.9 for gradient-based TENT, needs only 3 of 21 layers for 93% of the benefit, works with single-sample streaming, and costs 8.3 mJ (6.8% of inference energy) and 21.9 ms per inference on an ESP32-S3.

## Research problem
Deployed MCU models meet distribution shift (noise, blur, lighting), but the deployment pipeline removes what adaptation needs. Inference runtimes lack autograd, fp32 master weights and optimizer state, and BN folding removes the running statistics that AdaBN-style methods refresh. Prior forward-only TTA (FOA, ZOA, PACE) runs on GPU or edge-GPU hardware, and TinyTTA runs on an MCU but is gradient-based; none reports measured MCU energy.

## Key idea
Folding changes the parameters but not the clean output distribution of each fused convolution channel, which by construction has mean beta_c and standard deviation |gamma_c|. Storing these two constants per channel at fold time is enough to re-centre and re-scale the drifted channel output using an EMA of test-time per-channel mean and variance. There are no gradients, no learnable parameters and no extra forward passes.

## Technical contribution
(i) Shows the "adaptation gap": forward-only BN recalibration recovers +20.1 points on a BN-preserving INT8 model but +0.0 once BN is folded. (ii) The FORGE recalibration rule (Algorithm 1), with an appendix showing exact cancellation of a per-channel affine shift and quantifying the between-batch variance the EMA leaves out. (iii) Selective-layer recalibration ranked on held-out corruptions. (iv) Window-matched momentum (m = bs/640) for batch size 1. (v) A causal confidence-improvement gate that decides whether to adapt each stream. (vi) Deployment on ESP32-S3 with ESP-NN SIMD INT8 kernels, bit-exact logits against an integer reference, and measured energy.

## Experimental methodology
ResNet-20 and MobileNetV2 (0.5x) on CIFAR-10/100 and Tiny-ImageNet with the -C corruption sets at severity 5; models folded and quantized to INT8 (per-channel weights, per-tensor activations). Mean recovery over 15 corruptions, mean and standard deviation over 5 stream orderings. Baselines: source, BN-adapt, TENT, CoTTA, and a scale-adapt baseline introduced by the authors. On-device: ESP32-S3, energy from a PPK2 in source mode at 3.3 V sampled at 100 kHz.

## Results
CIFAR-10-C (bs = 64): INT8 source 50.4%, FORGE 71.3% (+20.9 +/- 0.04); fp32 BN-adapt 70.7% (+20.6), TENT 75.0% (+24.9); CoTTA in its continual protocol recovers +13.9; scale-adapt gives -0.4. Top-3 layers chosen on held-out corruptions give 93% of full recovery; the best subset (+19.6 with 8 layers) beats adapting all 21 (+18.4). Generalization: ResNet-20 +14.5 on CIFAR-100-C, MobileNetV2 +20.5 on CIFAR-10-C and +11.0 on Tiny-ImageNet-C. Bit widths: +20.8 (8/8), +18.5 (6/6), +23.3 (4/8), +13.3 (4/4). Momentum sweep 0.01-1.0 changes recovery by under 0.8 points. The gate raises CIFAR-10-C recovery from +20.8 to +21.0 with no degraded corruption, but it fires on only 5/15 CIFAR-100-C streams (+5.9) and 0/15 Tiny-ImageNet-C streams. ESP32-S3: inference 121.7 mJ / 286.1 ms; inference plus adaptation 130.0 mJ / 308.0 ms; overhead 8.3 mJ / 21.9 ms. Added memory is 12.2 KB (6.1 KB SRAM plus 6.1 KB flash) for all sites, or 1.8 KB for the top-3 sites.

## Comparison with the state of the art
FORGE is the only method in the paper's Table 1 that is forward-only, needs no BN layer, runs on the deployed INT8-convolution MCU model and reports measured energy. Against TinyTTA (STM32H747, gradient-based), it gives up gradient updates in exchange for running inside the deployed runtime. The authors say the adaptation rule is close to AdaBN/BN-adapt; the novelty is in making it work after folding and in measuring the cost.

## Strengths
Identifies a concrete, rarely discussed deployment gap. Very low overhead, explicitly measured on hardware. Honest about mixed-precision arithmetic and about the gate's limits. Bit-exact validation ties the simulation to the device. Several datasets, two architectures and five stream orderings.

## Weaknesses
No weights are updated. This is statistics recalibration, not training, so it cannot learn new classes or correct label shift. On-device measurement covers ResNet-20 only. The "8.3 mJ" is a per-inference overhead rather than a separate training step. The recalibration needs an FPU, which some integer-only NPUs and small MCUs lack. The gate does not work in the many-class, overconfident regime.

## Limitations
Requires folded Conv-BN sites, so it does not cover transformer LayerNorm. The EMA under-estimates variance at batch size 1 (about 8% omitted variance on Gaussian noise). Energy of the gate's calibration window is not characterized.

## Open questions
Can the recalibration be expressed in integer arithmetic, for example by folding it into requantization multipliers, so it runs on an NPU? How does it combine with sparse weight updates for longer-term drift? Which self-supervised signal tracks accuracy in many-class settings?

## Possible extensions
Integer-only implementation of the per-channel affine; porting to Cortex-M with CMSIS-NN and to MCU NPUs; combination with last-layer zeroth-order or back-propagation updates; evaluation on audio and sensor tasks with real-world drift.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), FORGE marks the cheapest end of the on-device adaptation spectrum: adaptation inside the inference runtime at a measured single-digit-percent energy overhead. It is a strong baseline that any heavier on-device training scheme should be compared against.

## Possible thesis topics
Bachelor's/Master's: reproduce FORGE on a Cortex-M MCU with CMSIS-NN and measure energy. Master's: an integer-only FORGE variant for MCU NPUs. PhD: a unified energy-accounted framework comparing statistics recalibration, zeroth-order updates and sparse back-propagation under the same drift benchmarks.

## Possible collaborations
SEECS at NUST and FAST-NUCES (Islamabad), the authors' institutions; the work is a natural fit for joint benchmarking of adaptation methods on MCU hardware.

## Links to related papers
[[2024_Deutel_OnDeviceTrainingQuantizedCortexM]] — cited by FORGE as the back-propagation-through-quantized-models alternative it avoids.
[[2024_Kwon_TinyTrain]] — memory-budgeted sparse back-propagation on MCUs, at the opposite end of the cost spectrum.
[[2026_Amaral_QScheduler]] — forward-only (zeroth-order) weight updates on an INT8 MCU NPU, as opposed to statistics-only recalibration.
[[2026_Guedes_Hypnos]] — gradient-free online adaptation through prototypes, with gradient consolidation deferred off-device.
