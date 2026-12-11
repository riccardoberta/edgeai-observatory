# TinyML Enhances CubeSat Mission Capabilities

**Full citation:** Capogrosso, L., Magno, M. (2026). TinyML Enhances CubeSat Mission Capabilities. 17th ACM/IEEE International Conference on Cyber-Physical Systems (ICCPS 2026), Saint Malo, France (arXiv:2603.20174 [cs.CV]). Interdisciplinary Transformation University of Austria; ETH Zurich. Submitted 20 Mar 2026. Accepted for publication at ICCPS 2026 (peer-reviewed).

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2603.20174)

**Verification note:** Full text read from the arXiv PDF (accepted version) on 2026-12-11. Models are deployed on an STM32N6570-DK discovery kit, and latency and energy are reported as measured. The paper does not describe how energy was measured (instrument or tool). The STM32N6 is used as a ground-based proxy for a CubeSat onboard computer and was not flown. The abstract gives latency as 3.22–30.38 ms, while the body text and Figure 4 give 3.20–30.40 ms.

**Linked concepts:** [[NPU]], [[Cortex-M]]

## Abstract summary
The paper presents a pipeline that combines structured iterative pruning, post-training INT8 static quantization and "hardware-aware operator mapping" for onboard Earth-observation image classification. It targets the STM32N6, which pairs a Cortex-M55 with the Neural-ART NPU. Four models (SqueezeNet, MobileNetV3, EfficientNet, MCUNetV1) are evaluated on three datasets (EuroSAT, RS_C11, MEDIC). The optimized models reduce RAM by 89.55% and Flash by 70.09% on average, lose 0.4 to 8.6 accuracy points, and use 0.68–6.45 mJ and 3.22–30.38 ms per inference.

## Research problem
CubeSats cannot downlink all raw imagery because of short ground passes, low data rates and power budgets of 2–8 W. Onboard classification and filtering reduce downlink volume, but standard floating-point CNNs exceed CubeSat-class memory and energy budgets.

## Key idea
An end-to-end compress-then-map pipeline for a heterogeneous MCU and NPU. The model family is restricted to ConvNets because the ST Edge AI toolchain "provides optimized operator mapping primarily for convolutional architectures, limiting its compatibility with Transformer-based designs", and because ConvNets maximize "operator coverage in the Neural-ART NPU".

## Technical contribution
1. Structured iterative L2-norm filter pruning in three stages (10%, 5%, 5%), each followed by 10 epochs of fine-tuning. MCUNetV1 is not pruned.
2. Static post-training INT8 quantization with affine scale and zero point and a calibration set.
3. "Hardware-aware operator mapping" performed with the ST Edge AI Developer Cloud. The tool partitions the quantized ONNX graph, sends Conv2D, DepthwiseConv2D and activations such as ReLU to the NPU, and keeps "custom or control-flow operations" on the CPU. It also applies pipeline scheduling, buffer reuse and operator fusion. This step is the vendor toolchain's automatic partitioning; the paper does not describe a custom mapping algorithm or report per-model NPU coverage.
4. A benchmark across three datasets and four models, plus a downlink analysis.

## Experimental methodology
Training in PyTorch on one H100. Datasets: EuroSAT (64x64), RS_C11 (128x128) and MEDIC (224x224). Deployment on the STM32N6570-DK (Cortex-M55 at 800 MHz, 4.2 MB SRAM, Neural-ART with up to about 600 GOPS INT8). Metrics are accuracy, RAM, Flash, inference latency and energy per inference.

## Results
- EuroSAT: optimized EfficientNet uses 0.12 MB RAM (-99.30%) and 4.20 MB Flash (-72.90%), with accuracy going from 97.56% to 96.24%. MobileNetV3 uses 0.11 MB RAM and loses 6.22 points. SqueezeNet uses 0.49 MB RAM and accuracy goes from 93.98% to 92.69%. MCUNetV1 uses 0.09 MB RAM and accuracy goes from 97.04% to 95.40%.
- RS_C11: optimized RAM is 2.10, 0.30 and 0.53 MB for SqueezeNet, MobileNetV3 and EfficientNet, and 0.26 MB for MCUNetV1.
- MEDIC: optimized RAM is 4.10, 1.10, 2.40 and 1.40 MB. Pruning improves accuracy on MEDIC, for example EfficientNet goes from 64.60% to 65.60%.
- Energy per inference ranges from 0.68 mJ (SqueezeNet on EuroSAT) to 6.45 mJ (EfficientNet on MEDIC). Latency ranges from 3.20 to 30.40 ms, which meets a 5 FPS requirement.
- Downlink: with MobileNetV3 and a 95% confidence threshold, 14.23% of EuroSAT images are sent, an 85.77% reduction. Hybrid onboard and ground accuracy reaches 95.20%, against 90.08% for MobileNetV3 alone.

## Comparison with the state of the art
The paper positions itself against CloudScout on the Intel Myriad 2 (325 ms, 1.8 W), Raspberry-Pi-based CubeSat CNNs and the AlAinSat-1 STM32 deployment. Its argument is that MCU-class hardware is closer to actual CubeSat constraints than SoCs or single-board computers.

## Strengths
The paper is peer-reviewed and reports latency and energy on a real STM32N6 board across 12 model and dataset combinations. The application framing and the downlink analysis are practical.

## Weaknesses
The energy measurement method is not described. The operator-mapping step is the vendor toolchain's default behavior, with no reported NPU/CPU split, operator coverage or ablation against CPU-only execution. Baselines are float models that do not fit on the device, so the paper does not show how much of the gain comes from the NPU and how much from compression. MobileNetV3's accuracy drop (6.22 points on EuroSAT) is large for a standard model.

## Limitations
Only classification is studied. The hardware is a ground proxy, so radiation, thermal and duty-cycling effects are not addressed. Transformers are excluded by design.

## Open questions
What fraction of each graph runs on Neural-ART? Would QAT avoid the large MobileNetV3 and SqueezeNet drops on RS_C11? How do these energy figures compare with the AKD1000 EuroSAT figures cited elsewhere in the literature?

## Possible extensions
Segmentation and detection workloads (which the authors propose), per-operator NPU/CPU profiling, and standardized energy measurement.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a peer-reviewed STM32N6 hardware reference with measured latency and energy for standard ConvNets. Its evidence for the operator-set thesis is indirect: it explains the restriction to ConvNets by NPU operator coverage but does not analyze unsupported operators.

## Possible thesis topics
A Master's or undergraduate thesis could repeat the benchmark with documented power measurement and an explicit NPU/CPU partition report, and add a small transformer to quantify the operator-coverage penalty.

## Possible collaborations
The Center for Project-Based Learning at ETH Zurich (M. Magno) and IT:U Austria are active in TinyML for space and in-sensor AI.

## Links to related papers
[[2026_Panahi_NPLSD]] — the same STM32N6 Neural-ART target, with an explicit operator-level analysis but simulation-only results.
[[2026_Laroche_LiSenNetEmbedded]] — the same board with measured latency, showing that operator replacement matters more than model size.
[[2026_Garavagno_HWNASUltraLowPower]] — hardware-aware model design for ultra-low-power MCUs, complementary to the pruning and quantization pipeline here.
