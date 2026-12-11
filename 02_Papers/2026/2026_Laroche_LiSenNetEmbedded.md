# Beyond Model Size: Redesigning LiSenNet for Embedded Speech Enhancement

**Full citation:** Laroche, C., Olsson, R. K. (2026). Beyond Model Size: Redesigning LiSenNet for Embedded Speech Enhancement. arXiv:2609.29866 [eess.AS]. GN A/S, Audio Research, Denmark. Submitted 24 Sep 2026 (v1). Preprint, not peer-reviewed. Funded by the EU Horizon Europe HORIZON-JU-Chips-2024-1-IA grant No. 101194172 (NeAIxt).

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.29866)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. Latency is measured on STM32N6 hardware with ST Edge AI Core 4.0.1 (target validation tool, 10 runs), and execution-epoch assignments are verified with the on-device per-epoch profiler. Enhancement quality (PESQ, STOI, SI-SDR, DNSMOS) is computed offline on VoiceBank-DEMAND. The text and Table 2 disagree on the SI-SDR values (text: 18.8 to 17.3 dB; table: 17.7 to 16.9 dB), so the table values are quoted below.

**Linked concepts:** [[NPU]]

## Abstract summary
The paper redesigns LiSenNet, a speech-enhancement network of about 37k parameters, for the Neural-ART NPU of the STM32N6570-DK. The frequency-axis GRU bottleneck is replaced with convolutional frequency and temporal mixers, unsupported operations are reformulated as static int8-compatible primitives, and bounded decoder activations preserve quality after quantization. On VoiceBank-DEMAND the final model reaches PESQ 3.08 in FP32 (baseline 3.01) and 3.01 in int8 (baseline 2.93). On the device it processes each 16 ms hop in 4.83 ms, a real-time factor of 0.30.

## Research problem
Recent speech-enhancement networks have parameter and MAC counts nominally small enough for microcontrollers, but commercial MCU NPUs (Ethos-U, Neural-ART) expose compiler-controlled sets of mostly static, integer-quantized convolutional operators. Recurrent layers, runtime normalization, dynamic tensor operations and some nonlinearities may fail to compile or fall back to the host. The resulting host execution, data transfers and scheduling overhead "can dominate the cost of supported arithmetic".

## Key idea
Efficient deployment on a restricted NPU requires co-design of operator compatibility, quantization range and persistent streaming state, not only model compression. As the authors put it, "parameter count and operator compatibility, quantization range, and persistent streaming state must be co-designed".

## Technical contribution
1. A deployment-gap analysis. The original LiSenNet cannot be deployed directly. The frequency-axis bidirectional GRU "cannot be imported as a supported recurrent operator", and unrolling its 32 frequency steps produces about 850 tensor-slicing operations and "causes the compiler to stall". Multi-dimensional LayerNorm, PReLU, Mish and sub-pixel upsampling are also incompatible.
2. Operator replacements. The frequency GRU becomes a depthwise-separable convolutional mixer with frequency kernel 11. LayerNorm becomes per-channel BatchNorm folded into convolutions. PReLU and Mish become ReLU6. Reshape-based sub-pixel upsampling becomes a 1x3 transposed convolution with stride 3, which avoids unsupported rank-5 tensors.
3. Temporal modeling. The temporal GRU could be deployed by exposing its hidden state as graph I/O, but the primary model uses a causal dilated TCN. The authors say this choice is motivated by recurrent-state drift and quantization robustness rather than Neural-ART compatibility.
4. A fully int8 model with "no floating-point fallback to the host", and a stateful frame-based implementation with 25 FIFO state tensors.

## Experimental methodology
Models are trained on 16 kHz VoiceBank-DEMAND (824-utterance test set) with the CMGAN recipe for 140 epochs. Quantization is ONNX Runtime PTQ with signed int8 activations, per-channel int8 weights and percentile calibration. Deployment uses ST Edge AI Core 4.0.1 on the STM32N6, with Neural-ART at 1 GHz and the Cortex-M55 at 800 MHz. Eleven LiSenNet variants are deployed, together with NSNet2 and ConvFSENet baselines, using three streaming schemes: stateful convolutional FIFO, stateless receptive-field recomputation, and a hybrid temporal-GRU variant.

## Results
- Quality (Table 1, PESQ FP32/int8): LiSenNet 3.01/2.93; NPU-friendly ops at C=24 (36.3k parameters, 68-frame receptive field) 3.01/3.00; final LiSenNet-NPU (46.2k parameters, 196 frames, limited ReLU6) 3.08/3.01.
- On device (Table 3, int8): LiSenNet-NPU uses 1.66M MACs/frame, 154 KiB of state, 45.0 KiB of weights, 4.83 ms/frame, RTF 0.30 and P-8 3.01. The temporal-GRU variant with three DPC blocks needs 2.18 ms, 17 KiB of state and P-8 2.98.
- Stateless recomputation: C=20 takes 29.93 ms with 66.55M MACs, against 2.59 ms and 0.92M MACs with FIFO state. The three-block model takes 127.16 ms (336.31M MACs) against 4.88 ms. None of the stateless variants meets the 16 ms deadline.
- Baselines on the same board: ConvFSENet has 1.45M parameters, needs 4.40 ms and reaches PESQ 2.91; dense NSNet2 has 2.78M parameters, needs 22.94 ms and reaches 2.83.
- Table 2 (int8): STOI is 0.934 for both models, SI-SDR falls from 17.7 to 16.9 dB, and DNSMOS OVRL rises from 2.64 to 2.69.

## Comparison with the state of the art
Previous hardware-aware speech-enhancement work (TinyLSTMs, sparsity studies, mixed-precision recurrent SE on a multicore MCU) targets processors that support recurrent or sparse computation. This paper targets a fixed-function commercial NPU. It shows that a 46.2k-parameter redesign beats much larger baselines on the same board in both deployed PESQ and latency.

## Strengths
The paper reports real on-device latency with a named toolchain version and a per-epoch profiler check. The ablation is clean and isolates each change. The stateful and stateless comparison is a useful systems result, and the paper names concrete failure modes such as the compiler stalling on 850 slicing operations and unsupported rank-5 tensors.

## Weaknesses
Energy is not reported. The single dataset (VoiceBank-DEMAND) is small and saturated. The SI-SDR numbers are inconsistent between the text and the table. Int8 quality comes from ONNX Runtime PTQ evaluation, and the paper does not state whether bit-exactness with the on-device graph was checked. The abstract says stateless recomputation is "an order of magnitude slower ... despite higher accelerator utilization", but the body gives no utilization figures for this claim.

## Limitations
The work covers one model and one hardware pair. The temporal-GRU alternative is faster and uses less state, which shows that the convolutional choice is a trade-off rather than a strict operator requirement. The paper only states that the conclusions are "expected to generalize" to other streaming audio models.

## Open questions
How do the results carry over to Ethos-U55/U65 or other MCU NPUs with different operator sets? What is the energy cost of the 154 KiB FIFO state traffic compared with recurrent state? Can state memory be reduced without giving up the drift-flushing property?

## Possible extensions
Energy measurement, QAT instead of PTQ, testing on DNS Challenge data, and porting to Ethos-U to test whether the operator-replacement recipe works across vendors.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a hardware-measured anchor for the claim that deployability on MCU NPUs depends on operator support, static shapes, activation range and state handling, not on parameter or MAC counts. Table 3 is a direct counterexample to MAC-based latency estimation: stateless and stateful versions of the same weights differ by more than 10x.

## Possible thesis topics
A Master's thesis could port the recipe to keyword spotting or biosignal streaming models on STM32N6 and measure energy. Another could build a tool that automatically converts recurrent streaming models into FIFO-state convolutional graphs for MCU NPUs.

## Possible collaborations
GN A/S Audio Research, which is part of the EU NeAIxt chips project, is an industrial partner active in hearing and audio edge AI.

## Links to related papers
[[2026_Panahi_NPLSD]] — the same STM32N6 Neural-ART target and the same operator-replacement methodology in vision, but simulation-only.
[[2026_Capogrosso_TinyMLCubeSat]] — the same STM32N6 board with measured latency and energy for ConvNets.
[[2025_Bamberg_eIQNeutron]] — another MCU-class NPU for comparing operator-set constraints.
[[2026_Shin_INT8Portability]] — int8 deployment portability, related to the static-int8, no-float-fallback requirement.
