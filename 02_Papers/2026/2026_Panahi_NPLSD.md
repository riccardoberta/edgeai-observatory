# NPLSD: Accelerating Line-Segment Detection on NPU Microcontrollers

**Full citation:** Hassani Shariat Panahi, P., Jalilvand, A. H., Najafi, M. H. (2026). NPLSD: Accelerating Line-Segment Detection on NPU Microcontrollers. arXiv:2609.25022 [cs.AR]. School of Computer Engineering, Iran University of Science and Technology (Tehran, Iran); Electrical, Computer, and Systems Engineering Department, Case Western Reserve University (Cleveland, OH, USA). Submitted 12 Aug 2026 (v1). Preprint, not peer-reviewed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.25022)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. All accuracy results are simulation-level: the int8 graphs are executed in ONNX Runtime on a host, not on the STM32N6. No on-silicon latency, memory placement or energy is reported; the paper states these are outside its scope. The LINEA-N operator mapping is derived from the exported graph and ST's documented operator support, not from a compiler run on the device.

**Linked concepts:** [[NPU]]

## Abstract summary
The paper argues that transformer-based line-segment detectors cannot benefit from the Neural-ART NPU of the STM32N6 microcontroller because they rely on attention, grid-sampling and normalization operators that the convolution-oriented accelerator does not support. It characterizes this mismatch operator by operator for LINEA-N and introduces NPLSD, two detectors built only from the supported operator set: NPLSD-H (HGNetv2-B0 trunk, 2.63M parameters) and NPLSD-M (adapted M-LSD-tiny / MobileNetV2 trunk, 0.62M parameters). On ShanghaiTech Wireframe, NPLSD-H reaches sAP10 = 37.9 (35.9 int8) and NPLSD-M reaches 41.9 (41.1 int8).

## Research problem
Line-segment detection is used in robotics, navigation and industrial inspection, but the most accurate detectors (LETR, DT-LSD, LINEA) are transformers designed for GPU-class hardware, and efficient convolutional variants (M-LSD, EM-LSD) target mobile SoCs. The problem is whether line-segment detection can be made to run on an NPU-equipped microcontroller, where only operators with accelerator primitives obtain the NPU's speed-up and everything else falls back to the Cortex-M55 host.

## Key idea
Deployability on the Neural-ART NPU is treated as an operator-set constraint rather than a parameter or MAC budget. The design rule is that "every operator must execute natively on the Neural-ART NPU". The authors keep convolutional trunks and replace the transformer head with a fully convolutional feature pyramid and an F-Clip-style dense head. The final decode (sigmoid, 3x3 max-pool NMS, endpoint reconstruction) is a lightweight arithmetic pass run off the NPU.

## Technical contribution
1. An operator-level characterization of LINEA-N on the STM32N6 (Table I). The HGNetv2-B0 backbone, the encoder CNN fusion and the Linear/Gemm projections map to the NPU. The attention Softmax, LayerNorm, GridSample and TopK+Gather fall back to the CPU. The decoder self-attention over 1,100 queries materializes an [8, 1100, 1100] score tensor of about 39 MB in floating point, which exceeds the on-chip activation budget and "cannot place".
2. NPLSD-H: HGNetv2-B0 backbone (strides 8/16/32) with ordinary BatchNorm kept so that it folds into convolutions, a top-down convolutional FPN with nearest-neighbor 2x upsampling, and a six-channel F-Clip head at stride 4 (80x80 grid for 320x320 input). Its exported graph contains only Conv, ReLU, Add, Concat, Resize and MaxPool.
3. NPLSD-M: an accelerator-native adaptation of M-LSD-tiny. The released M-LSD-tiny is float-only TFLite, its bilinear aligned-corner upsampling has no Neural-ART primitive, its TFLite-style asymmetric padding "triggers a code-generation fault", and at 512 px one early 96x256x256 tensor needs 6.3 MB in int8, more than the 4.2 MB activation SRAM. The redesign uses nearest-neighbor resize, symmetric padding, 3-channel input, ReLU6 kept as Clip, and 320 px input. The graph has 44 Conv, 20 Clip, 10 ReLU, 8 Add, 3 Concat and 2 Resize nodes, no Pad, with 0.62M parameters and 1.74 GMACC.
4. A controlled ablation: the head, loss, data, resolution and schedule are identical across both trunks, plus a from-scratch run of NPLSD-H.

## Experimental methodology
Training uses ShanghaiTech Wireframe with CenterNet-style Gaussian center targets, a penalty-reduced focal loss plus L1/smooth-L1 regression, AdamW with a cosine schedule, 120 epochs, batch size 16 and 320x320 inputs. Evaluation uses structural AP (sAP5/10/15) on the full 462-image validation split, plus a zero-shot test on YorkUrban (102 images). Both models are exported to ONNX with static shapes and quantized to int8 with static PTQ in QDQ format, with per-channel weights and 200 real Wireframe calibration images. Int8 accuracy comes from executing the quantized graphs in ONNX Runtime. Training notebooks and evaluation code are released on Kaggle.

## Results
- Wireframe sAP10, fp32/int8: NPLSD-H warm-started 37.9/35.9; NPLSD-H from scratch 33.3/32.0; NPLSD-M 41.9/41.1. So ImageNet initialization contributes 4.6 points, and int8 costs 2.0 points on the dense trunk and 0.8 on the depthwise trunk.
- YorkUrban zero-shot sAP10: NPLSD-M 17.2 (fp32) / 16.9 (int8), retaining 41% of its Wireframe score.
- Footprint: NPLSD-H has 2.63M parameters and 2.69 GMACC, with weights of 10.05 MB in fp32 and 2.55 MB in int8. NPLSD-M has 0.62M parameters, 1.74 GMACC and 0.65 MB of int8 weights.
- Recall by segment length (fp32): NPLSD-M reaches 61.0% short, 65.5% medium and 48.0% long, and a long-segment deficit remains.

## Comparison with the state of the art
Table III compares the models with GPU detectors (HAWP 66.5, LINEA-N 65.0, L-CNN 62.8), the mobile-SoC detector M-LSD-tiny (58.0 at 512 px) and MCU baselines on a Cortex-M7 (F-Clip-25k 10.6; MiLSD 24.1, the authors' own companion work). NPLSD-M int8 improves on MiLSD by 17.0 sAP10 points and closes 41% of the MiLSD to M-LSD-tiny gap. The paper says that all three MCU entries come from the same research effort.

## Strengths
The operator-level analysis is concrete and names specific operators, the placement target and a tensor size. The controlled trunk ablation is clean. Quantization uses real calibration images, and both fp32 and int8 results are reported. Code is available, and the paper is candid about the simulation-only scope.

## Weaknesses
The paper claims compatibility with the accelerator but does not demonstrate it on silicon. It does not report a compiler run with ST Edge AI, the actual NPU/CPU epoch split, latency or energy. The LINEA-N analysis is based on documentation, so the claim that the decoder is "unplaceable" is not checked against a tool. The MCU comparison set comes entirely from the same authors.

## Limitations
Accuracy is still well below transformer and mobile-SoC detectors. Evaluation covers two datasets at one resolution (320 px). The authors say explicitly that on-silicon latency, memory placement and energy are not covered, and that which trunk is faster on the NPU "is a question this paper deliberately leaves to hardware evaluation".

## Open questions
Does the depthwise NPLSD-M stay ahead of the dense NPLSD-H in latency per frame on Neural-ART, given the different demands depthwise and dense convolutions place on MAC arrays? How much of each graph does ST Edge AI actually place on the NPU, and does the off-NPU decode become a bottleneck?

## Possible extensions
On-board measurement on an STM32N6570-DK, knowledge distillation from LINEA (the authors propose this), multi-scale heads that stay within the supported operator set, and QAT instead of PTQ for the dense trunk.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), the paper is an explicit example of the principle that the accelerator's operator set, not parameter count, decides deployability on MCU-class NPUs. It also gives a reusable checklist of Neural-ART-incompatible constructs: GridSample, LayerNorm, Softmax, TopK, bilinear aligned-corner resize, asymmetric padding, float-only graphs and oversized activation tensors.

## Possible thesis topics
A Master's thesis could measure NPLSD-H and NPLSD-M on STM32N6 hardware, reporting latency, energy and the NPU/CPU split. Another could build an automatic "operator-set linter" that flags NPU-incompatible operators in ONNX graphs before training.

## Possible collaborations
The authors at IUST and Case Western Reserve University released full training and evaluation notebooks, so an on-silicon validation would complement their work directly.

## Links to related papers
[[2026_Laroche_LiSenNetEmbedded]] — same STM32N6 Neural-ART target and the same replace-unsupported-operators methodology, but in audio and with on-device latency measured.
[[2026_Capogrosso_TinyMLCubeSat]] — also targets STM32N6 Neural-ART and restricts itself to ConvNets for operator coverage, with measured latency and energy.
[[2025_Bamberg_eIQNeutron]] — another microcontroller-class NPU, relevant for comparing operator-set constraints across vendors.
[[2025_Jung_TinyTransformersLowPowerMCUs]] — transformer deployment on low-power MCUs, a contrasting view to replacing attention entirely.
