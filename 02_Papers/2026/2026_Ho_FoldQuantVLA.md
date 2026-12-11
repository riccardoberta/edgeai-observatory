# FoldQuantVLA: Native Low-Bit Quantization of Vision-Language-Action Models via Consistent Folding

**Full citation:** Ho, H. T., Nguyen, K. D., Nguyen, Q. D., Duong, T. Q., Le, N., Guo, M., Ngo, V. A., Le, A. T. (2026). FoldQuantVLA: Native Low-Bit Quantization of Vision-Language-Action Models via Consistent Folding. arXiv:2609.24433 [cs.RO]. VinRobotics (Vietnam); AICV Lab, University of Arkansas; School of Advanced Manufacturing and Robotics, Peking University; Center for AI Research, VinUniversity; Intelligent Autonomous Systems, TU Darmstadt. Submitted 21 Sep 2026 (v1). Preprint, not peer-reviewed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.24433)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. Latency is measured on silicon: Jetson AGX Orin (TensorRT 10.3) and a desktop RTX 4070 Ti SUPER (TensorRT 10.15), batch 1. LIBERO campaigns run on an H100 MIG slice, where the paper notes four-bit operands are lowered to INT8 arithmetic, so H100 success does not establish native-INT4 behaviour. Real-robot trials use the Orin engines on single-arm ALOHA and SO-101 arms; the paper does not state whether the Orin is physically mounted on the robots. Code: https://github.com/cair-vinuni/FoldQuantVLA.

**Linked concepts:** [[Robotics]], [[Edge_GPU]], [[Quantization]]

## Abstract summary
FoldQuantVLA is a post-training quantization framework for vision-language-action (VLA) policies that keeps one consistent activation coordinate system through calibration, weight rounding and native integer execution. It combines channel scaling, block Hadamard rotations and dynamic per-token activation quantization, and ships custom TensorRT plugins that run four-bit-weight, four-bit-activation (W4A4) projections in both the language backbone and the iterative action expert. Across three GR00T checkpoints and π0.5, W4A4 is 1.20-1.33× faster than floating-point TensorRT on Jetson AGX Orin and 1.25-1.52× on desktop. Keeping attention-output and feed-forward down projections at W8A8 raises observed GR00T N1.7 real-robot success from 80.0% to 92.5% over 80 trials per configuration, at 1 ms extra Orin latency.

## Research problem
Low-bit VLA inference must cut observation-to-action latency while preserving closed-loop behaviour. Existing equivalent-transform PTQ methods (SmoothQuant, QuaRot, SpinQuant, DuQuant) do not by themselves guarantee that calibration, rounding and the executable graph use the same coordinates for every consumer of a shared activation, and stock TensorRT 10.3 INT4 support is weight-only.

## Key idea
Assign exactly one invertible transform to each shared activation site, fold its inverse into every consuming weight, round only after the basis is fixed, and apply the matching transform in a fused runtime prologue before the integer GEMM. Per-token dynamic scales remove the need for timestep-indexed scale tables across denoising steps.

## Technical contribution
(1) A consistent-folding contract, with a proof that the transformed graph is exactly equivalent before rounding; a mismatched fold lowers N1.6 action-module cosine to 0.9923 versus 0.9997. (2) A W4A4 recipe: channel scaling plus normalized block Hadamard (β = 64) via fast Walsh-Hadamard transform, GPTQ rounding in transformed coordinates, per-token activation quantization; Proposition 2 gives conditions for step-invariant normalized projection error. (3) Selective INT8 at o_proj and down_proj. (4) CUTLASS 3.6.0 TensorRT plugins with native INT4×INT4 GEMMs on Ada and Orin.

## Experimental methodology
Checkpoints: GR00T N1.7, N1.6, N1.5 and π0.5. Fidelity is screened on held-out decoded actions; LIBERO (four suites, 800 episodes per arm) and SimplerEnv Bridge (seven WidowX tasks, 200 episodes per task) assess simulated behaviour. Latency is observation-to-action at batch 1 against eager PyTorch, floating-point TensorRT and NVIDIA ModelOpt W8A8 SmoothQuant and W4A16 AWQ. Real-robot evaluation: GR00T N1.7 on one ALOHA task and three SO-101 tasks (20 trials per task and arm, so 80 per configuration pooled), and π0.5 on one SO-101 task (20 trials).

## Results
On Orin, W4A4 is 2.24-5.01× faster than eager PyTorch and 1.20-1.33× faster than float TensorRT; compilation accounts for 83-92% of the eager-to-W4A4 reduction. The N1.7 robot configuration takes 120 ms versus 119 ms for uniform W4A4, 127 ms for W8A8 and 146 ms for float TensorRT; selective INT8 costs 31 ms on Orin for π0.5. ModelOpt W4A16 AWQ is slower than the float engine on all four checkpoints. N1.6 weight storage falls from 3802 MB (float TensorRT) to 1011 MB (W4A4). LIBERO averages stay within about 1 point of BF16 (e.g. π0.5: 97.3% W4A4, 97.8% o/d INT8 vs 97.1%), and paired tests do not resolve a LIBERO gain from selective INT8. Real robot: pooled N1.7 success is 92.5% (o/d INT8), 80.0% (W4A4), 87.5% (W8A8 and BF16 PyTorch) and 90.0% (float TensorRT); ModelOpt W8A8 SmoothQuant reached 30.0% on the block-stacking task and was stopped because jerky motion risked the hardware.

## Comparison with the state of the art
FoldQuantVLA scores above the authors' emulated HoloQ-VLA (93.0%) and DuQuant (93.3%) ports on N1.7 LIBERO (94.9% and 95.6%), though paired differences are not significant. For π0.5, o/d INT8 reaches 97.8% versus HoloQ-VLA's reported 98.0%. HoloQ-VLA reports 1.03× native INT4 speedup on an RTX 4080 SUPER versus 2.22× here on an RTX 4070 Ti SUPER, but the paper notes different hardware and baselines preclude direct comparison.

## Strengths
Native integer execution on an actual edge GPU rather than fake quantization; float-TensorRT controls separate quantization gains from compilation gains; honest statistics and explicit negative results (SmolVLA, Evo-1); two robot embodiments; code released.

## Weaknesses
Physical trials are 20 per task; π0.5 is tested on a single task. The robot gain is reported as an observed difference (exploratory Fisher p = 0.037 that ignores matching). N1.6/N1.7 o/d comparisons also change the calibration preset, confounding attribution.

## Limitations
Consistent folding does not guarantee usable W4A4 accuracy for every VLA: SmolVLA falls to 27.1% versus 71.1% BF16 and Evo-1 to 81.0% versus 91.6%. Vision encoder, attention score computation and action decoder remain floating point. Speedups depend on native INT4 tensor-core support.

## Open questions
Why are o_proj and down_proj the sensitive sites, and does this generalize beyond GR00T and π0.5? Does action cosine predict closed-loop success (the paper finds no significant rank correlation)?

## Possible extensions
Quantize the vision encoder natively; evaluate on Jetson Orin Nano / Thor and on NPUs; combine with offline degradation predictors and with structured pruning.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a concrete, reproducible example of sub-8-bit deployment of a robot foundation policy on a Jetson-class edge GPU, with careful separation of compiler and quantization gains.

## Possible thesis topics
Master's: port FoldQuantVLA engines to a smaller Jetson module and measure energy per action. PhD: sensitivity-driven mixed precision for VLA policies across edge GPU and NPU targets with closed-loop validation.

## Possible collaborations
VinRobotics / VinUniversity and TU Darmstadt (An T. Le), for VLA deployment on low-cost arms such as SO-101.

## Links to related papers
[[2026_Xu_PreDE]] — offline screening of quantization configurations for world action models; complementary to choosing FoldQuantVLA site precisions.
[[2026_Kim_PrunedVLARecovery]] — structured pruning plus hidden-state distillation of VLAs, measured on an on-board Jetson Thor.
[[2024_Lin_AWQ]] — AWQ (via ModelOpt W4A16) is a baseline that proves slower than float TensorRT at batch 1.
[[2025_Chakraborty_ProfilingJetsonVisionInference]] — Jetson-class inference profiling context.
