# Hypnos: A Dual-Phase End-to-End Platform for Scalable Continual Learning at the Edge

**Full citation:** Guedes, G., Apolinario, M. P. E., Frenkel, C. (2026). Hypnos: A Dual-Phase End-to-End Platform for Scalable Continual Learning at the Edge. arXiv:2611.24637 [cs.AR]. Department of Microelectronics, Delft University of Technology, The Netherlands. Submitted 19 November 2026 (v3, 24-25 November 2026). Preprint, submitted to the IEEE for possible publication; not yet peer-reviewed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2611.24637)

**Verification note:** Full text (v3) read from the arXiv PDF on 2026-12-11. Accuracy and cycle counts come from a full FPGA prototype (Xilinx ZCU104); area, power and wake energy are post-synthesis estimates in 28 nm, not silicon measurements. Sleep-phase step latency is measured with PyTorch on the ZCU104 processing-system CPU.

**Linked concepts:** [[On-device_Learning]], [[Continual_Learning]], [[RISC-V]]

## Abstract summary
Hypnos is an open-source, dual-phase continual learning (CL) system inspired by wake/sleep cycles. In the wake phase (daily use), a low-footprint RISC-V MCU SoC runs inference and a gradient-free prototype update. In the sleep phase (charging), a smart charger with wall-plug power and more memory runs rehearsal-based gradient consolidation. On CORe50 NICv2-391 it reaches 78.6%-81.6% accuracy at 7.79-10.54 s per sample on-device, depending on activation precision, with 3.8x fewer learning steps and 22x less learning compute than quantized latent replay.

## Research problem
Edge CL faces two problems. Data arrives online, one sample at a time, from non-iid streams. Rehearsal methods, which scale best against catastrophic forgetting, need large replay buffers and back-propagation, beyond MCU memory and power budgets. Earlier real-image edge CL platforms consolidate offline or keep the replay buffer in external memory, and fully on-chip online learning had only been shown at Omniglot scale.

## Key idea
Tight energy and memory limits apply only while the device runs on battery. Learning can therefore be split by phase, following the SIESTA algorithm: cheap gradient-free prototype updates on-device during the day, and replay-based gradient consolidation on a smart charger at night. Product quantization (PQ) compresses the latent samples collected during the day so they fit on-chip until the next sleep phase.

## Technical contribution
(i) A system framework that maps dual-phase CL onto a device-charger pair. (ii) A hardware-aware exploration of the latent split in MobileNetV3-Large, choosing layer 15. (iii) A mixed-precision integer wake phase: INT8 per-channel backbone weights, 4-bit SE fully connected layers, folded BN, a 3.7 MB backbone, and 16-bit prototypes. (iv) PQ with S = 16 subspaces and k = 8 bits, giving 40x compression per sample (31.3 kB to 784 B) and a 7000-sample, 5.48 MB replay buffer. (v) An SoC built on X-HEEP (CV32E40PX core) with the Quadrilatero matrix co-processor for pointwise convolutions and a 16-lane precision-scalable (INT16/INT8/INT4) wake-phase accelerator for depthwise convolutions, requantization, prototype distance and update, and PQ encoding. (vi) A software smart charger that retrains the embedder and head by gradient descent. The design is open source.

## Experimental methodology
CORe50 NICv2-391: 50 classes, an initial batch of 10 class-sessions, then 390 single-class batches of 300 frames, with online class-incremental learning. Quantization is done with Brevitas (calibration on ImageNet, head fine-tuned on the first batch, final calibration on CORe50) and exported as an integer-only firmware bundle. The FPGA prototype on ZCU104 runs the INT8-activation edge device (A8) in programmable logic and the charger in the processing system, with frames streamed over SPI. The edge device is synthesized in 28 nm at 0.9 V and 375 MHz in A8 and A16 variants. Comparison is against QLR-CL (VegaSoC, 22 nm) at its l = 19 and l = 27 operating points.

## Results
Accuracy is 78.6 +/- 1.2% for A8 (validated on FPGA) and 81.6 +/- 2.1% for A16, against 75.2 +/- 1.1% (l = 19) and 67.2 +/- 1.1% (l = 27) for QLR-CL. On-device latency is 7.79 s (A8) and 10.54 s (A16) per sample, from FPGA cycle counts at 375 MHz, against 8.4 s and about 73 ms for QLR-CL. Learning steps are 741 k versus 2.80 M (3.8x fewer); learning operations per step are 0.343 G versus 7.70 G for l = 19. Each sleep step takes 231 ms on the charger, or 1.47 s per sample when amortized. Post-synthesis figures are 9.43 mm2 / 33.3 mW / 0.26 J wake energy per sample for A8 and 10.07 mm2 / 0.35 J for A16; the accelerator is 10.7% of the area. Wake-phase cycles fall from 4.26 G to 2.92 G per sample with the accelerator, and the co-processor speeds up pointwise convolutions by 5.7x. Total on-device memory is 4.35 MB (A8) and 4.71 MB (A16), with no external memory access during the wake phase.

## Comparison with the state of the art
QLR-CL is, according to the authors, the only other CORe50 demonstration on a low-power edge device. Hypnos is 3.4 pp more accurate than QLR-CL l = 19 at comparable latency, with a fully on-chip wake phase, whereas QLR-CL streams a 98.3 MB buffer from external memory. QLR-CL l = 27 is 107x faster than A8 but 11.4 pp less accurate. The technology node (28 vs 22 nm), backbone (MobileNetV3 vs MobileNetV1) and evaluation basis (synthesis vs reported silicon) differ.

## Strengths
End-to-end system co-design validated on a real-image CL benchmark. The phase split is explicit about where gradient cost is paid. Using PQ for replay compression is effective. Resource accounting (memory, cycles, learning operations) is detailed. Open-source release.

## Weaknesses
No fabricated silicon: power and energy are post-synthesis. Per-sample latency of several seconds limits real-time use. The comparison baseline is a single prior system with a different node and backbone. Sleep-phase energy on the charger is not reported. The charger is a software implementation on an FPGA's ARM processing system.

## Limitations
Assumes regular charging and a charger with about 10 MB of memory and compute. Labels are assumed available online. Results are on a single benchmark. The frozen backbone limits adaptation to features below the latent split.

## Open questions
What is the total system energy per learned sample, charger included? How does the scheme behave when charging is irregular or when labels are sparse? Could the charger role be taken by a phone or gateway without compromising privacy?

## Possible extensions
Silicon tape-out; measured charger energy; label-efficient or self-supervised wake phase; applying the same framework to audio, HAR and biosignal streams; replacing the software charger with a low-cost accelerator.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), Hypnos is a clear instance of resource-accounted on-device learning in which gradient training is deliberately moved to a better-provisioned device instead of being squeezed onto the MCU. Its explicit split of memory, compute and energy between phases is a template for wearable and IoT continual learning studies.

## Possible thesis topics
Master's: port the Hypnos wake phase (prototype update plus PQ buffer) to a commercial Cortex-M or RISC-V MCU and measure energy. Master's: apply dual-phase CL to HAR or keyword spotting with a smartphone as the "charger". PhD: co-design of the device-charger split under energy and privacy constraints, including charger-side energy accounting.

## Possible collaborations
The Department of Microelectronics at TU Delft (the authors' group), which works on on-chip learning hardware; the X-HEEP and Quadrilatero open-source RISC-V ecosystems the platform builds on.

## Links to related papers
[[2024_Rub_ContinualIncrementalTinyML]] — continual and incremental learning on TinyML devices without a deferred consolidation phase.
[[2026_Hubinet_RISCVFloat16Training]] — on-device back-propagation on RISC-V, the alternative to deferring gradients off-device.
[[2024_Kwon_TinyTrain]] — memory-budgeted on-device back-propagation on MCUs.
[[2026_Amaral_QScheduler]] — forward-only (zeroth-order) training on an INT8 MCU NPU.
[[2026_Rehan_FORGE]] — gradient-free adaptation inside an integer inference runtime.
