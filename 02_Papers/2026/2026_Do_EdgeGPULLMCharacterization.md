# From Chat to Agents on the Edge: A Cross-Framework Characterization of LLM Inference on Edge GPUs

**Full citation:** Do, H., He, K., Brooks, D., Wei, G.-Y. (2026). From Chat to Agents on the Edge: A Cross-Framework Characterization of LLM Inference on Edge GPUs. IEEE International Symposium on Workload Characterization (IISWC 2026), September 2026. Harvard University. DOI: 10.1109/IISWC71020.2026.00047 (as listed on the authors' group publication page). Peer-reviewed conference paper; no arXiv version found.

**PDF:** [Author-hosted PDF](https://sites.harvard.edu/vlsiarch/files/2026/11/do-iiswc2026-chat-agents-edge.pdf) · [DOI](https://doi.org/10.1109/IISWC71020.2026.00047)

**Verification note:** Full text (15 pages, including the artifact appendix) read from the author-hosted PDF on 2026-12-11. The DOI was taken from the Harvard VLSI-Arch publications page and was not resolved against IEEE Xplore. All results are measured on real hardware (Jetson AGX Orin 32GB and Jetson AGX Thor 128GB); the MBU projection and the prefill/decode/energy fits are closed-form models fitted to those measurements. Power comes from on-board rails (sysfs hwmon/tegrastats), not from an external meter.

**Linked concepts:** [[Edge_GPU]], [[MoE_Edge_LLM_Serving]]

## Abstract summary
The paper characterizes five LLM inference frameworks (TensorRT-LLM / TensorRT-Edge-LLM, llama.cpp, vLLM, SGLang, PyTorch/Hugging Face) on two generations of NVIDIA Jetson AGX (Orin and Thor), covering both single-turn chat and multi-turn agentic workloads. The authors describe it as, to their knowledge, the first published characterization on Thor. At batch 1, GPU kernel durations across frameworks are within 1.3x, but end-to-end per-token latency spans 3x on Orin; the same spread is 1.28x on Thor. In agentic execution, model prefill and decode dominate per-turn latency rather than tool invocation. Unsupported 4-bit paths can run slower than fp16, energy per token varies over 7x, model-family coverage ranges from 18% to 100%, and unified memory turns co-located CPU work into a bandwidth tax of 1.4-1.5x.

## Research problem
Edge deployment of small language models is moving from single-turn chat to multi-turn agentic loops (prefill, decode, tool execution) that all run on one SoC with unified memory and a 15-130 W power envelope. Prior work either studies datacenter accelerators or evaluates a single framework on Jetson. It is not known how much of edge LLM performance comes from the runtime software stack rather than from the GPU, or how agentic workloads stress these stacks.

## Key idea
Hold the hardware fixed and vary the framework. Each per-token decode step is split into GPU-kernel time, launch overhead and host-side residual, using Nsight Systems/CUPTI traces. Frameworks are grouped into runtime tiers: Tier 1 is native C++ or AOT engines (TensorRT-LLM, llama.cpp), Tier 2 is Python schedulers with JIT CUDA graphs (vLLM, SGLang), and Tier 3 is eager PyTorch. Repeating the study on a second SoC generation shows which inefficiencies are hardware-bound and which are runtime-bound.

## Technical contribution
(1) A cross-framework, cross-generation measurement campaign covering both chat and agentic workloads (ReAct and a 30-instance SWE-Smith suite with an eight-tool loop). (2) A closed-form MBU projection, Eq. (3), that combines a measured streaming-bandwidth ratio with tier-weighted host, compute and launch scale factors from micro-benchmarks. It predicts Thor MBU with an MAE of 2.7 pp and a systematic bias of +2.0 pp. (3) Fitted closed forms for prefill latency (quadratic in padded input length), decode TPOT (linear in effective context) and energy per token. (4) A controlled unified-memory contention study across four background regimes. (5) A model-family deployability census over 50 families. (6) A public artifact with data and scripts on GitHub, archived on Zenodo.

## Experimental methodology
The platforms are a Jetson AGX Orin 32GB (Ampere SM 8.7, 12x Cortex-A78AE, 32GB LPDDR5, 204.8 GB/s, JetPack 6 / CUDA 12.8) and a Jetson AGX Thor 128GB (Blackwell SM 11.0, 14x Neoverse V3AE, 128GB LPDDR5X, 273 GB/s, JetPack 7 / CUDA 13.0). Both ran in MAXN with clocks locked at maximum. Each data point uses 3 warm-ups and 5 measured iterations, repeated three times (15 runs). Reported CVs are below 2% for TPOT and below 3% for TTFT. Power was sampled at about 13 ms from on-board rails. On Orin these were GPU+SoC, CPU, DRAM and a 5 V peripheral rail. On Thor they were VIN, VDD_GPU, VDD_CPU_SOC_MSS and 5 V; Thor has no separate DRAM rail. The models were Llama-3.2-1B-Instruct (fp16, GGUF Q8_0/Q4_K_M/Q4_0, bitsandbytes INT8/NF4, TRT INT8/INT4-AWQ/NVFP4/FP8) and Qwen3-4B with thinking on and off for the agentic suite. All runs used greedy decoding at batch 1. Contention was studied on Thor with background CPU loads of different core counts and DRAM traffic.

## Results
- Batch-1 GPU-kernel time per token for Llama-3.2-1B fp16 is 15.1-19.8 ms on Orin (a 1.3x band) and 10.4-12.2 ms on Thor (1.2x). Total per-token wall time spans 3x on Orin. Non-kernel components on Orin spread 24x, from 1.3 ms for Tier 1 to 13.4 ms launch plus 18.1 ms residual for Tier 3.
- The MBU projection is checked against measurement: TensorRT-LLM predicted 84.8% vs measured 86%, PyTorch eager 64.7% vs 63%. The paper reports the streaming bandwidth ratio Orin→Thor as 1.37x (177.3 vs 241.0 GB/s triad).
- Quantization depends on the runtime. On Orin, vLLM GGUF Q4 falls back to the V0 engine without CUDA graphs. Its kernels speed up (15.5 → 10.8 ms/tok), but host time rises from 4.4 to 16.1 ms, so Q4 is 1.35x slower than fp16. bitsandbytes INT8 reaches 44.5 ms/tok, 3.2x slower than fp16. On Thor, PyTorch-NF4 is 1.5x slower than bf16 because of an 11.5 ms/token dequantization tax. NVFP4 loses to INT4-AWQ at batch 1 because Tensor Core utilization is low, and overtakes it by batch 4.
- On Orin at ISL=OSL=4K, decode power differs by only 1.32x across engines while TPOT differs by 2.21x. TensorRT-LLM fp16 uses 807.6 mJ/tok versus 1,360.8 mJ/tok for PyTorch eager. The best points are TensorRT-LLM INT4 W4A16 on Orin (124 tok/s, 3.5 tok/J) and TRT-Edge INT4-AWQ on Thor (320 tok/s, 4.0 tok/J).
- Bandwidth-saturating CPU work on Thor slows decode 1.43-1.50x for every engine. Cache-resident load on all 14 cores costs 1.03-1.25x, following the runtime tier.
- Prefix caching cuts aggregate TTFT 10-19x on a ReAct trace, but only while the KV working set fits the pool. With vLLM on Orin, the hit rate falls to 0.783 at 16 concurrent conversations.
- Enabling Qwen3-4B thinking inflates per-turn decode time 15-38x and raises decode's share of the turn from 53-83% to 90-99%. Tool execution stays below 0.5% of wall time with thinking enabled.
- Model-family coverage (50 families) ranges from 18% (TRT-Edge on Thor) to 100% (PyTorch). vLLM covers 94% on Thor.

## Comparison with the state of the art
The paper sets itself against single-framework Jetson studies and datacenter characterizations, and claims to be the first to decompose per-token time into kernel, launch and host components across frameworks on identical edge hardware. Its claim to be the first published Thor characterization should be read alongside [[2026_Taherin_Hydra]], which also measures AGX Thor and is likewise an IISWC 2026 paper. The two are complementary: Hydra sweeps many models and two backends with phase-aware telemetry, while this paper sweeps five runtimes and adds agentic workloads.

## Strengths
Measurements are on real hardware, with locked clocks, repeated runs and reported variance. The breakdown into kernel, launch and host time explains why frameworks differ, not only by how much. The MBU projection is a simple, checked cross-generation predictor. The unified-memory contention experiment isolates the bandwidth effect from CPU occupancy. A full artifact with pinned containers is public.

## Weaknesses
Single-turn results rest mostly on one 1B model, and agentic results on one 4B model. Energy comes from on-board rails sampled every ~13 ms, which is coarse for short prefills (CV around 8%), and Thor lacks a DRAM rail. Framework versions differ between platforms (for example, TensorRT-LLM on Orin versus TRT-Edge-LLM on Thor), so some generational gains mix hardware and software effects. The tier execution shares used in the MBU model are priors, not measured values.

## Limitations
Everything is at batch 1, with sequential agentic requests. Only the AGX tier is covered, not Orin Nano/NX. The DLA and other fixed-function blocks are not used. Contention was measured only on Thor. Deployability counts whether a fixed generation request succeeds, not output quality.

## Open questions
Do the tier effects shrink further on lower-power Jetson modules, whose slower CPUs would make host overhead relatively larger? How should runtimes schedule bandwidth-heavy tools next to decode on a unified-memory SoC? Can NVFP4 be made competitive at batch 1?

## Possible extensions
Bandwidth-aware co-scheduling of agent tools and decode; extending the MBU projection to Orin Nano/NX and non-NVIDIA unified-memory SoCs; adding output-quality metrics to the quantization ladder; and offloading parts of the pipeline to the DLA.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a strong anchor for an edge-GPU concept. It treats unified CPU-GPU memory as the first-order design constraint and shows that runtime choice can matter more than the hardware generation. Its closed-form models are reusable for teaching and for first-order capacity planning.

## Possible thesis topics
Master's: reproduce the tier decomposition on a Jetson Orin Nano Super and test the MBU projection there. Master's/PhD: a bandwidth-aware scheduler for co-located agent tools on unified-memory SoCs. PhD: runtime-quantization co-design that avoids fallback paths, measured end to end.

## Possible collaborations
The Harvard VLSI-Arch group (Brooks, Wei) for edge LLM characterization. The public artifact repository makes direct reuse of their harness possible.

## Links to related papers
[[2026_Taherin_Hydra]] — concurrent IISWC 2026 characterization of LLM inference on Jetson AGX Xavier/Orin/Thor with phase-aware telemetry; overlapping hardware, different axis (models and backends versus runtimes and agentic workloads).
[[2025_Chakraborty_ProfilingJetsonVisionInference]] — independent Jetson profiling that also finds CPU-side effects limiting GPU performance, for vision workloads.
[[2024_Lin_AWQ]] — source of the INT4-AWQ format used in the TensorRT-Edge-LLM Thor results.
[[2026_Liao_VLMEnergyEdge]] — measured energy of VLM inference on a Jetson Orin Nano Super with llama.cpp, a lower power tier of the same edge-GPU family.
