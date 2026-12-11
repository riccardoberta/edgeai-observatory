# Predict Before You Deploy: Offline Prediction of Quantization-Induced Task Degradation for World Action Models

**Full citation:** Xu, J., Guo, J., Chen, M., Du, J., Shi, Y. (2026). Predict Before You Deploy: Offline Prediction of Quantization-Induced Task Degradation for World Action Models. arXiv:2609.19441 [cs.RO]. Robotics Program and Department of Civil and Environmental Engineering, Colorado School of Mines (Golden, CO, USA); Department of Civil and Coastal Engineering, University of Florida (Gainesville, FL, USA); University of Southern California Institute for Creative Technologies (Los Angeles, CA, USA). Submitted 16 Sep 2026 (v1). Preprint, not peer-reviewed.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.19441)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. The held-out prediction study is simulation-level (LIBERO-10). The 450-trial physical study runs on a Franka Research 3 arm, but all policy inference, including the reported latency and memory figures, runs on an off-board RTX 5080 server, not on embedded or on-robot compute. The RTN W2 stress configurations use fake quantization (bf16 storage). Code: https://github.com/jiuyixu25/PreDE.

**Linked concepts:** [[Robotics]], [[Quantization]]

## Abstract summary
World action models (WAMs) couple video-generation backbones with action prediction for robot control and are expensive to deploy. Post-training quantization (PTQ) can reduce their memory and latency, but bit width, grouping, layer coverage and quantizer choice form a large configuration space whose effect on closed-loop task success is costly to evaluate. PreDE (Predict Before You DEploy) calibrates two thresholds on offline action deviation using closed-loop outcomes of a small development set, and then accepts, rejects or defers new quantization configurations without running them in closed loop. Across 28 held-out configurations from two policies it issues 21 decisions (75% coverage), all matching the observed labels. A separate 450-trial Franka Research 3 study confirms that configurations pre-assigned to high-deviation groups degrade significantly, and W4A4 gives a 1.37× action-query speedup with approximately 44% lower peak memory.

## Research problem
How can a practitioner predict whether a new PTQ configuration of a robot policy will degrade task success before paying for closed-loop simulation or physical trials? Nominal bit width is shown to be an unreliable proxy, and raw offline action deviation does not transfer across policies.

## Key idea
Replay a fixed observation log through the reference and quantized policies, measure mean absolute action deviation, and interpret it through policy-specific behavioural calibration. The acceptance threshold is the largest deviation among development configurations labelled acceptable, the rejection threshold the smallest deviation among those labelled degraded; candidates between the two are deferred rather than guessed.

## Technical contribution
The paper formalizes the rule post hoc through a within-setting single-crossing hypothesis H: for a fixed policy, task distribution, control condition, measurement protocol and labelling rule there is an unknown deviation threshold separating acceptable from degraded labels. Under H, the max/min thresholds are exactly the endpoints of the interval of thresholds consistent with the development labels (Proposition 1), so the rule never accepts a degraded or rejects an acceptable configuration, and adding evaluated configurations can only shrink that interval (Proposition 2). Labels require an observed loss of at most 1 percentage point (acceptable) or at least 2 points plus a two-standard-error evidence criterion (degraded); everything else is unresolved.

## Experimental methodology
Five WAMs (Cosmos Policy, UVA, mimic-video, RynnVLA-002, Fast-WAM) are quantized with RTN and HQQ weight-only quantization, ViDiT-Q-based INT8 (W8A8), SVDQuant-style W4A4 and QServe-style W4A8, and evaluated on LIBERO, RoboCasa-24, PushT and a multi-task PushT variant (33 quantized model-benchmark pairs, three seeds). Held-out prediction covers 20 Cosmos Policy and 8 UVA configurations on LIBERO-10, with thresholds frozen before evaluation. The physical study uses two independently fine-tuned Cosmos policies (cup pick-and-place, 20 trials per configuration; instruction-conditioned coloured-cube selection, 30 trials per configuration) on a Franka Research 3 with third-person and wrist cameras; an RTX 5080 server generates 16-step action chunks at a configured 15 Hz execution rate. Low- and high-deviation groups are fixed before trials, with no simulation thresholds transferred.

## Results
On Cosmos/LIBERO, W8A8, W4A4, HQQ W4 and HQQ W3 reach 98.12%, 97.98%, 98.20% and 97.87% success versus 98.38% for bf16; RTN W3 gives 97.40% with group size 128 but 20.05% per-channel. Cosmos thresholds (0.02191, 0.09736) yield 8 accepts, 6 rejects and 6 deferrals (70% coverage); all 14 decisions are correct (accepted candidates 96-98/100 against 97/100, rejected 0/100). UVA thresholds (0.0049, 0.00925) yield 5 accepts, 2 rejects, 1 deferral (87.5% coverage), all correct. The seven deferred candidates include three acceptable, one degraded (a 33-point loss) and three unresolved outcomes. On the robot, every high-deviation configuration degrades significantly (Fisher p < 0.004 cups, p < 0.002 cubes), while low-deviation comparisons are not significant. W4A4 reduces median action-query latency from 2030 to 1485 ms (1.37×) and peak allocated GPU memory from 5.19 to 2.93 GB, matching bf16 cup success (19/20); HQQ W3 lowers memory to 2.70 GB but raises latency to 2404 ms (0.84×).

## Comparison with the state of the art
PreDE is not a quantizer; it judges configurations produced by existing PTQ methods (RTN, HQQ, GPTQ-family, SVDQuant, QServe, ViDiT-Q). It is positioned against VLA quantization methods (QuantVLA, Mix-QVLA, SQIL) that optimize compressed policies, and against selective-prediction work. Post hoc binary baselines (deviation ≤ 0.009, or weight precision ≥ 4 bits) reach 100% coverage but cause six and five false rejections respectively.

## Strengths
Decisions are frozen before outcomes are observed; deferrals and unresolved outcomes are reported rather than hidden; statistical criteria are specified in advance; the physical study is reasonably large (450 trials) and includes failure configurations; code is released.

## Weaknesses
Held-out prediction covers only two checkpoints on one simulated suite, and the Cosmos development set aggregates four suites while held-out evaluation uses LIBERO-10. The theoretical guarantees are conditional on hypothesis H, which is validated only empirically. The mean deviation statistic collapses errors at decision-critical moments (contact, grasp) into one number.

## Limitations
For edge deployment the decisive limitation is that no embedded hardware is involved: latency and memory are measured on an RTX 5080 server, and absolute query latencies of 1.5-2.4 s are far from on-board real-time control. Calibration remains policy- and setting-specific and needs closed-loop trials for every new policy.

## Open questions
Does the single-crossing ordering hold for on-device integer kernels (Jetson TensorRT, NPU INT8) where numerical behaviour differs from server fake/real quantization? How short can the observation log be, and can deviation be weighted towards contact-critical states?

## Possible extensions
Combine PreDE with hardware cost models so that accept/reject is jointly conditioned on measured latency and memory on the target edge device; extend from WAMs to VLA policies deployed on Jetson-class hardware; replace mean deviation with state-weighted or tail statistics.

## Relevance to our research
For EdgeAI research at EliosLab (DITEN, University of Genoa), PreDE offers a methodology for cheaply screening quantization configurations of embodied policies, which is the bottleneck when closed-loop evaluation needs a robot. Its edge relevance is methodological rather than hardware-level.

## Possible thesis topics
Master's: reproduce PreDE on a smaller policy and test whether the deviation ordering survives INT8 deployment on a Jetson or NPU target. PhD: offline predictors of closed-loop degradation that integrate hardware-in-the-loop latency and memory for embedded robot policies.

## Possible collaborations
Colorado School of Mines Robotics Program (Shi group) and the University of Florida co-authors, for joint work on quantization screening on embedded robot compute.

## Links to related papers
[[2026_Ho_FoldQuantVLA]] — complementary: native W4A4 deployment of VLA policies on Jetson AGX Orin with real-robot validation.
[[2026_Kim_PrunedVLARecovery]] — complementary compression axis (structured pruning plus distillation) for robot policies, measured on an on-board Jetson Thor.
[[2024_Lin_AWQ]] — one of the PTQ methods PreDE situates itself against.
