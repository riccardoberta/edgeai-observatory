# Seeing at the Edge: Energy Characterization of Vision-Language Model Inference on Edge Platforms

**Full citation:** Liao, J., Kondle, H., Liu, D., Gu, Z. (2026). Seeing at the Edge: Energy Characterization of Vision-Language Model Inference on Edge Platforms. arXiv:2610.20136 [cs.LG]. Hofstra University; Bridgewater-Raritan High School; Norwegian University of Science and Technology. Submitted 14 Oct 2026. Preprint, not peer-reviewed at the time of reading.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2610.20136)

**Verification note:** Full text read from the arXiv PDF and the arXiv HTML rendering (v1) on 2026-12-11. All results are measured on hardware. Total-system energy comes from an external INA228 power monitor at the board input: the 5 V input on the Pi and the 19 V barrel input on the Jetson. The authors state that absolute joules are not calibrated against a traceable reference. Most results come from one measurement occasion per platform.

**Linked concepts:** [[Edge_GPU]], [[Generative_EdgeAI]]

## Abstract summary
The paper measures total-system energy, latency and thermal behaviour of Qwen2-VL-2B-Instruct and its text-only sibling Qwen2-1.5B-Instruct on two single-board computers. The first is a Raspberry Pi 5 with a Hailo-10H NPU (AI HAT+ 2); the second is a Jetson Orin Nano Super. Each runs the model on its CPU and on its accelerator. Because the accelerator paths differ in quantization and serving software, the authors compare deployment stacks rather than silicon. They report three findings. NPU offload cuts the Pi's energy per generated token by about two-thirds and avoids thermal throttling. An image adds both fixed and per-token energy, but at typical response lengths decoding costs far more than ingesting the image. The Jetson GPU stack wins on short responses and the Pi NPU stack on long ones, with energy curves crossing near 40 output tokens.

## Research problem
VLMs are moving onto camera-equipped edge devices, but published energy data for multimodal inference on NPU- or GPU-equipped single-board computers are scarce. It is unclear how much energy an image adds and whether a dataflow NPU or an embedded GPU is the more efficient accelerator for this workload.

## Key idea
Measure request-level energy at the board input under a common protocol (extending Edge-LLM-Bench to multimodal prompts). Split each request's energy into a fixed non-image base, an image-attributable fixed term α and a marginal per-output-token decode term β, using forced-output-length probes and image/no-image ablations. These terms explain where the two accelerator stacks cross.

## Technical contribution
(1) A three-condition modality ablation (text-only LLM, VLM without image, VLM with image) plus one-token and vision-token sweeps that quantify fixed and output-dependent image costs. (2) A four-path comparison (Pi-CPU, Pi-NPU, Orin-CPU, Orin-GPU) under host contention and 30-minute sustained operation. (3) A fitted request-energy model E = A + βN per stack and resolution, which locates the NPU-GPU crossover. (4) An exploratory quality-energy sweep over image resolution and output cap.

## Experimental methodology
The Pi is a Raspberry Pi 5 (4x Cortex-A76 at 2.4 GHz, 8 GB) with a Hailo-10H (≈40 TOPS INT4, 8 GB dedicated LPDDR4X, PCIe Gen3), running HailoRT 4.21 with W4A8 HEF binaries. The Jetson is a Jetson Orin Nano Developer Kit 8GB in MAXN SUPER mode, on JetPack 6.2 with CUDA 12.6, running llama.cpp llama-server (CUDA build, all layers offloaded). The CPU and GPU paths share byte-identical Q4_K_M GGUF weights, which makes Orin-CPU versus Orin-GPU the closest hardware-only contrast. The workload is 30 prompts (short, medium and long multi-turn) with a 256-token cap and near-deterministic decoding, 3 trials each, and 540 ablation plus 540 one-token trials per platform. Statistics use paired t-tests (Holm-corrected) and Wilcoxon checks. Each trial starts below 60 °C. The Jetson's on-module INA3221 rails (tegrastats) were logged as telemetry only. They read about 0.75x of the INA228 input power because they exclude carrier-board, fan and regulator losses.

## Results
- Pi: NPU offload cuts VLM energy per token by 65.5% (1959 → 676 mJ) and mean power by 28.9% (9.22 → 6.56 W). It decodes 2.75x faster (5.92 → 16.31 tok/s). With idle power subtracted, the saving is 80.4%.
- Jetson Orin Nano Super, VLM with image: Orin-GPU draws 13.50 W at 717 mJ/token, 24.88 tok/s decode and 0.741 s prefill. Orin-CPU draws 12.97 W at 1206 mJ/token and 16.05 tok/s. Host CPU utilization is 3.0% with the GPU backend versus 97.0% with the CPU backend.
- Mean per-token energy of Pi-NPU (676 mJ) and Orin-GPU (717 mJ) is not significantly different (paired difference −40 mJ, 95% CI [−92, +11], p=0.12). Orin-GPU decodes 1.53x faster and completes 1.74x sooner.
- Fixed-length fits (R² ≥ 0.9997) put the Orin-GPU fixed intercept 51-81% below Pi-NPU (1.71-6.59 J vs 9.23-13.41 J), while Pi-NPU's marginal decode cost is 30-31.5% lower (384-404 vs 556-583 mJ/token). The crossover is about 44, 42 and 38 output tokens at 448, 672 and 1120 px. Per-prompt checks give a median of 40 tokens.
- One-token energy grows near-linearly with vision-token count: 5.90 mJ/vision-token on the Orin GPU and 4.82 on the Pi NPU. At about 120 output tokens, decode energy dominates the image increment by 4.3-12.5x (Pi NPU) and 6.6-35.8x (Orin GPU).
- Under stress-ng contention on the Jetson, decode throughput drops 41.5% with the CPU backend but 8.3% with the GPU backend. Over 30-minute sessions the Jetson plateaus below 65 °C on both backends, while the Pi CPU backend throttles in every session.

## Comparison with the state of the art
The authors extend Edge-LLM-Bench (text-only, Pi 5 + Hailo-10H) to multimodal prompts. Their decode-dominance finding agrees with prior rail-level VLM energy work on GPU-class hardware. They note that their CPU-versus-NPU decode ordering on the Pi reverses some independent third-party measurements and matches the vendor's figure, which shows how dependent dataflow-NPU results are on the software stack.

## Strengths
External board-input metering with cross-validation against software sampling. Careful idle-floor accounting, with gross and active energy both reported. Paired statistics. An explicit, fitted decomposition into fixed and marginal energy, which yields a testable crossover. The paper is open about what cannot be attributed to silicon.

## Weaknesses
One VLM family at one scale (2B) and one unit per platform, measured mostly on one occasion. The accelerator stacks differ in quantization (W4A8 HEF vs Q4_K_M GGUF) and serving software. Absolute joules are uncalibrated. The crossover rests on one prompt/image probe plus a consistency check. Quality grading is automatic.

## Limitations
The Hailo path cannot run the vision encoder in isolation, so image cost includes more than the encoder. Jetson throttling flags were unavailable. The quality-energy sweeps are single runs and are labelled exploratory.

## Open questions
Does the roughly 40-token crossover persist across larger VLMs, other quantization formats and other Jetson modules? How much of the Orin-GPU stack's low fixed cost comes from llama-server rather than from the GPU?

## Possible extensions
Encoder-level energy on stacks that expose the vision encoder; repeating the study with TensorRT-based VLM serving on Orin; length-aware routing between an NPU and a GPU in heterogeneous edge nodes.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a well-instrumented, reproducible protocol for measuring generative-AI energy on low-cost boards. It directly compares an edge GPU (Orin Nano Super) with a Cortex-A host plus a discrete NPU, which makes it useful for teaching measurement methodology and for positioning the Edge_GPU concept against the NPU concept.

## Possible thesis topics
Master's: replicate the protocol with an INA228 on lab boards and extend it to other VLMs and image resolutions. Master's/PhD: output-length-aware scheduling between an NPU and a GPU for VLM requests. Undergraduate: an idle-floor and contention study of edge LLM serving on a Raspberry Pi 5.

## Possible collaborations
The Hofstra University group (Gu) and NTNU (Liu) on embedded VLM energy measurement.

## Links to related papers
[[2026_Do_EdgeGPULLMCharacterization]] — LLM characterization on higher-tier Jetson AGX Orin/Thor; both find host-side or runtime factors as important as accelerator silicon.
[[2026_Taherin_Hydra]] — phase-aware LLM characterization on Jetson AGX; this paper uses an analogous fixed-versus-decode split for VLMs on a smaller Jetson.
[[2025_Chakraborty_ProfilingJetsonVisionInference]] — Jetson profiling for vision (non-generative) workloads.
