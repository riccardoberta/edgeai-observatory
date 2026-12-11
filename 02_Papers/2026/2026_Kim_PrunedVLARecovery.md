# Recovering Aggressively Pruned Vision-Language-Action Models with Offline Hidden-State Distillation

**Full citation:** Kim, C., Choi, S. R., Lee, M. (2026). Recovering Aggressively Pruned Vision-Language-Action Models with Offline Hidden-State Distillation. arXiv:2609.19579 [cs.RO]. Chung-Ang University, Seoul, Republic of Korea. Submitted 17 Sep 2026 (v1). Preprint, not peer-reviewed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.19579)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11 (text extraction of the two-column layout was partly interleaved; all numbers below were checked against the tables). The compression sweep is simulation-level (LIBERO, SimplerEnv); workstation latency is measured on an H100 (OpenVLA-OFT) and an A6000 (CogACT). The real-robot study uses an AgileX PiPER 6-DoF arm, with latency and memory measured on the robot's on-board Jetson Thor.

**Linked concepts:** [[Robotics]], [[Edge_GPU]], [[Pruning]]

## Abstract summary
The multi-billion-parameter language backbone dominates the memory and latency of VLA policies. Removing 63% of the effective backbone of OpenVLA-OFT drops LIBERO-Long success from 93.2% to 0.8%. The paper recovers such aggressively width-pruned VLAs entirely offline: because width pruning keeps the residual stream at its original size, teacher and student hidden states can be matched directly, and the student is trained only against a cache built in one teacher pass. The 63%-reduced student reaches within 3.5 points of the teacher in about 8 GPU-hours. On a 6-DoF arm, the distilled student at 72% reduction reaches 77.5% success against 59.5% for supervised recovery, runs 2.23× faster on-board than the teacher and uses 62% less memory.

## Research problem
Can a heavily pruned VLA be recovered from its own dense teacher without simulator or robot rollouts and without reinforcement learning, and at which compression ratio does the recovery objective start to matter? The closest prior work (RLRC) needs supervised fine-tuning plus an online RL stage of about 320 GPU-hours.

## Key idea
Prune whole attention heads and MLP channels in every decoder block except the first and last, keeping residual width and block count; score importance with a first-order Taylor term computed through the action head used at inference ("action Taylor"); then recover with LoRA using a task loss plus element-wise MSE between student and cached teacher hidden states (action-token hidden states for OpenVLA-OFT, the cognition feature for CogACT).

## Technical contribution
(1) Fully offline recovery from a cached teacher, no rollouts or reward. (2) A nine-ratio sweep (27%-89% effective reduction, three seeds per point) on two backbones with different action heads (L1 regression in OpenVLA-OFT, diffusion transformer in CogACT) locating where hidden-state distillation beats supervised recovery. (3) A controlled width-versus-depth comparison under one recovery protocol. (4) Physical-robot validation with on-board measurements.

## Experimental methodology
OpenVLA-OFT (Llama-2 7B backbone, 6.74B) recovers on 101,468 cached LIBERO-Long transitions for 5,000 steps (about 8 GPU-hours on one H100), evaluated on 500 episodes. CogACT recovers on 100,000 cached Google-Robot transitions for 1,200 steps (about 1.7 GPU-hours on one A6000), evaluated on 864 SimplerEnv episodes. Paired McNemar or clustered t-tests per seed. Robustness on LIBERO-Plus. The robot teacher is fine-tuned on 450 demonstrations across 10 tasks; each model runs 20 trials per task over the same layouts (200 paired episodes); latency is the median of 50 full policy queries on the Jetson Thor.

## Results
Without recovery, OpenVLA-OFT falls to 54.4% at 45%, 0.8% at 63% and 0% at 72% reduction. With hidden-state distillation (SFT+KD) the 63% model reaches 89.7% (SFT alone 87.6%) against the 93.2% teacher. KD adds +2.1 to +4.5 points on OpenVLA-OFT between 63% and 87% reduction, and +9.4 to +22.1 points on CogACT from 63% onward; up to 45% the objectives do not differ significantly. At 81% on CogACT a tripled budget narrows the gap to the teacher to 3.9 points. Width pruning beats CKA-guided depth pruning in success at every point (2.8-12.9 points OpenVLA-OFT, 9.0-33.2 CogACT), but depth pruning is faster (1.31-1.66× versus 1.14-1.18× on H100). On the workstation, CogACT at 72% runs 1.52× faster with 62% less memory; OpenVLA-OFT latency stays at 50-52 ms. On the robot at 72%: success 77.5% (SFT+KD), 59.5% (SFT), 65.5% (teacher); latency 362 ms to 162 ms (2.23×); memory 15.0 GiB to 5.7 GiB.

## Comparison with the state of the art
At a 90% nominal ratio (81% effective), RLRC reports 86.8% after SFT and 94.8% after RL; here SFT gives 84.1% and SFT+KD 88.6% with about 8 H100 GPU-hours and no rollouts, versus about 320 GPU-hours reported for RLRC. Consistent with Minitron-style findings in language models that width pruning beats depth pruning at matched size.

## Strengths
Dense, multi-seed sweep instead of one or two ratios; paired statistics; two architecturally different action heads; demonstrates that the speedup from width pruning is about twice as large on the on-board Jetson Thor (2.23×) as on the H100 (1.16×), a useful hardware-dependence observation.

## Weaknesses
Both backbones are from the Prismatic VLM family. Only one operating point (72%) is tested on the robot. Students exceeding the teacher on the robot is partly attributed to the students also seeing ground-truth action targets during recovery.

## Limitations
Ratios are swept only in simulation; recovery uses fixed, unaugmented cached observations; alternative distillation targets compared at one operating point; latency gains of width pruning saturate because layer count and diffusion sampling steps are unchanged (CogACT floor of about 85 ms on A6000).

## Open questions
Does the width/depth trade-off reverse on other edge accelerators? How does pruning combine with low-bit quantization on Jetson-class hardware?

## Possible extensions
Joint width pruning plus W4A4 quantization; hybrid width-depth pruning to recover latency; extension to non-Prismatic VLAs (GR00T, π0.5).

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), this is one of the few VLA compression papers that reports latency and memory on the robot's own embedded compute, and shows that edge-GPU speedups can differ substantially from workstation speedups.

## Possible thesis topics
Master's: reproduce offline hidden-state recovery on a smaller VLA and profile on a Jetson Orin module. PhD: hardware-aware structured compression of embodied foundation policies combining pruning, distillation and quantization.

## Possible collaborations
Chung-Ang University (Minhyeok Lee group), for joint VLA compression studies on embedded robot platforms.

## Links to related papers
[[2026_Ho_FoldQuantVLA]] — orthogonal compression axis (native W4A4 quantization) for VLAs on Jetson AGX Orin.
[[2026_Xu_PreDE]] — offline prediction of quantization-induced degradation for robot policies; analogous offline-first philosophy.
[[2025_Chakraborty_ProfilingJetsonVisionInference]] — Jetson inference profiling context for the on-board measurements.
