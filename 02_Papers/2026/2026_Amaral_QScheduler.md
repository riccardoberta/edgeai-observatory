# QScheduler: Adaptive Gradient Sampling for Zeroth-Order On-Device Training on INT8 NPUs

**Full citation:** Domingues do Amaral, V. F., Demaj, P., Libessart, E., Folliot, L., Kolar, A., Benabes, P. (2026). QScheduler: Adaptive Gradient Sampling for Zeroth-Order On-Device Training on INT8 NPUs. arXiv:2607.18802 [cs.LG]. STMicroelectronics (France); GeePs, CNRS, CentraleSupelec, Universite Paris-Saclay, Sorbonne Universite (France). Submitted 21 July 2026. Preprint carrying an IEEE copyright notice; no venue or journal reference is stated on arXiv, so peer-review status is unconfirmed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2607.18802)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. The accuracy tables (EuroSAT) come from PyTorch simulation with fake INT8 quantization; the STM32N6 experiment (STL-10 subset) is real hardware execution, but its results are reported only as training curves (Fig. 4) without numeric accuracy, and no energy or latency is measured (listed as future work).

**Linked concepts:** [[On-device_Learning]], [[NPU]]

## Abstract summary
The paper uses zeroth-order (ZO) optimization, which estimates gradients from forward passes alone, to enable on-device learning on an NPU-equipped microcontroller whose accelerator has no backward-pass primitives. It introduces QScheduler, a runtime rule that increases the number of gradient samples q only when training plateaus, and reports what the authors describe as the first proof-of-concept of INT8 quantized on-device training on the STM32N6 Neural-ART NPU. On EuroSAT and STL-10, QScheduler matches well-tuned fixed-q configurations for ResNet18 and MobileNetV2 without a prior search over q.

## Research problem
Back-propagation needs stored activations plus backward kernels (gradient accumulation, transposed convolutions) that inference-optimized, integer-only NPUs do not provide. Memory-saving methods such as TinyTL, sparse updates or checkpointing still assume backward kernels. ZO estimators avoid the backward pass but are noisy; their variance falls as O(1/q) at the cost of q+1 forward passes per update, and the best q is problem-dependent and normally found by an expensive hyperparameter search.

## Key idea
Treat q as a schedulable resource, analogous to ReduceLROnPlateau but acting on estimator variance instead of step size: start with a small q (q0 = 8), track a smoothed best validation metric, and multiply q by alpha (2.0) after p (5) epochs without improvement by at least tau, up to Qmax (64 or 1024). The NPU runs only quantized forward passes; the Cortex-M55 CPU generates perturbations, estimates and accumulates gradients, and applies updates.

## Technical contribution
(i) The QScheduler algorithm (Algorithm 1). (ii) An INT8 ZO training framework where Rademacher perturbations z in {-1,+1} are applied directly to INT8 weights, so each perturbation equals one quantization step S_w in real space; the authors note mu must be at least S_w, otherwise the perturbation does not change the quantized value and the gradient estimate is zero. (iii) Momentum SGD with a gradient accumulation buffer (FP16) to damp noisy estimates. (iv) An STM32N6 implementation: the model is exported to ONNX, compiled with STEdgeAI, and the generated inference code is extended in C with the ZO loop; trainable weights, gradient buffer and momentum state live in external PSRAM (the only read/write memory-mapped region for weights), activations in internal SRAM, and training samples stream from external flash.

## Experimental methodology
ResNet18 and MobileNetV2 pretrained on ImageNet; only the last fully connected layer is trained (transfer learning). EuroSAT (simulation) and STL-10 (on-device, 2000 images stored in flash) with 80/20 splits, flips and cropping, cosine learning-rate decay and early stopping after 30 stagnant epochs. Hyperparameters (learning rate, momentum, mu, batch size) chosen by Bayesian optimization. INT8 runs follow a three-stage procedure: floating-point warmup until about 30% accuracy, calibration of quantization scales on 25 batches, then quantized ZO training with integer-space perturbations. Simulation uses PyTorch fake quantization with per-channel scales; results are mean and standard deviation of the last 10 epochs over 5 runs.

## Results
ResNet18 on EuroSAT (Qmax = 1024): QScheduler reaches 90.48 +/- 0.36% (float) and 86.21 +/- 0.20% (INT8), against 90.87 +/- 0.22% and 86.05 +/- 0.18% for the best fixed q = 1024; fixed q = 4 gives 75.46 +/- 3.45% (float) and 28.72 +/- 2.05% (INT8). MobileNetV2 on EuroSAT (Qmax = 64): QScheduler 91.61 +/- 0.18% (float) and 85.09 +/- 0.38% (INT8), against 91.73 +/- 0.55% and 85.40 +/- 0.67% for q = 64. The INT8 gap is larger at low q, which the authors attribute to the fixed perturbation step S_w and to quantization scales that stay frozen while weight distributions drift. Going from q = 64 to q = 1024 adds only 1-2 points. On the STM32N6, Fig. 4 shows QScheduler starting at low q, raising q at plateaus, and matching the final accuracy of high-q baselines; no numeric values, energy or timing are reported.

## Comparison with the state of the art
The paper positions itself against back-propagation-based MCU training (TinyTL, TinyOL, sparse updates) that assumes backward support, and against ZO methods such as MeZO and "Stepping Forward on the Last Mile", which use a fixed q. No quantitative comparison with back-propagation training on the same hardware is given, and no energy comparison is made.

## Strengths
Addresses a real deployment constraint: a commercial MCU NPU (Neural-ART) without backward primitives. Clear CPU/NPU split. The INT8 perturbation analysis (mu >= S_w) is a useful practical insight. QScheduler is simple, has few hyperparameters and removes the need to search over q. Simulation results include variance over five runs.

## Weaknesses
Only the final FC layer is trained, so the problem dimension is small and favours ZO estimation. The on-device result is qualitative only. Cost is not quantified: with q up to 1024, an update can need over a thousand forward passes, and there is no wall-clock or energy figure. Floating-point warmup and calibration happen off-device in PyTorch. Simulation and hardware use different datasets.

## Limitations
Fixed quantization scales during training. The FP16 gradient buffer and momentum state in external PSRAM add memory traffic that is not characterized. The scheduler only increases q; it never decreases it. Generality to other NPUs is argued but not shown.

## Open questions
What is the energy per accuracy point of ZO training on Neural-ART compared with back-propagation on the Cortex-M55 alone? Does ZO scale to multiple trainable layers or to parameter-efficient adapters? Can scale recalibration during training close the INT8 gap at an acceptable cost?

## Possible extensions
Energy and latency profiling on the STM32N6; bidirectional q schedules; INT8 gradient accumulation with periodic rescaling (proposed by the authors); combining ZO with sparse layer selection; comparison with forward-only normalization recalibration for test-time adaptation.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a concrete example of on-device learning on an inference-only commercial MCU NPU, which is the hardware direction ST and NXP parts are taking. It shows that the training algorithm has to follow the NPU's operator set, and it provides a reproducible baseline (STM32N6, STEdgeAI) for energy-accounted training studies.

## Possible thesis topics
Master's: measuring the energy and latency of ZO last-layer training on the STM32N6 against a back-propagation baseline on the Cortex-M55. Master's/PhD: ZO adaptation of keyword-spotting or HAR models on MCU NPUs with adaptive q and dynamic scale recalibration. PhD: a cost model linking q, quantization step and the energy budget for forward-only training on integer accelerators.

## Possible collaborations
STMicroelectronics (France) and the GeePs laboratory (CentraleSupelec / Universite Paris-Saclay), which co-author the work and have direct access to the Neural-ART toolchain.

## Links to related papers
[[2024_Deutel_OnDeviceTrainingQuantizedCortexM]] — back-propagation through fully quantized networks on Cortex-M, the alternative that assumes CPU-side backward kernels.
[[2024_Kwon_TinyTrain]] — memory-budgeted sparse back-propagation fine-tuning on MCUs, contrasted with forward-only training here.
[[2025_Bamberg_eIQNeutron]] — another inference-oriented MCU NPU whose operator set raises the same training question.
[[2026_Rehan_FORGE]] — forward-only adaptation on an integer-only MCU model without any weight updates.
[[2026_Guedes_Hypnos]] — avoids on-device gradients during operation by deferring gradient consolidation to a charger.
