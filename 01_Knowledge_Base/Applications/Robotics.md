# Robotics

Robotics applications of EdgeAI run perception, decision and control models on the compute a robot carries, or on hardware close to it, under the robot's power, memory and real-time constraints. The models range from small perception networks for drones to vision-language-action (VLA) models — large networks that take camera images and a natural-language instruction and output robot actions directly — and world action models, which predict future observations alongside actions.

What distinguishes the application from others in this taxonomy is that model quality is judged in closed loop: a compressed model is acceptable only if the physical task still succeeds, and offline accuracy can hide failures that appear on the robot. Robotics therefore stresses the evaluation side of compression as much as its efficiency side. The concept spans several hardware tiers; the best-evidenced one today is the Jetson-class GPU onboard computer described in [[Edge_GPU]].

## Evolution of the concept

The current wave of robotics EdgeAI work applies the established Algorithms-branch techniques — [[Quantization]], [[Pruning]] and [[Distillation]] — to VLA and world action models whose size was set for data-centre GPUs, and validates them with real-robot trials. Three independent groups show the pattern. [[2026_Ho_FoldQuantVLA|Ho et al. (2026)]] execute 4-bit weights and activations natively, via custom TensorRT plugins, in both the language backbone and the action expert of GR00T-family and pi0.5 policies, reaching 1.20-1.33x over floating-point TensorRT on Jetson AGX Orin; keeping two projection types at 8 bits costs almost no latency (120 versus 119 ms per action) but raises pooled real-robot success from 80.0% to 92.5%, and the method fails on a third model family, so the protected layers are model-specific. [[2026_Kim_PrunedVLARecovery|Kim et al. (2026)]] remove up to 87% of a VLA language backbone and recover it with offline hidden-state distillation; at 72% removal the policy runs on the arm's on-board Jetson Thor 2.23x faster with 62% less memory and succeeds more often in 200 paired real-robot episodes than both the fine-tuned-only pruned model and the unpruned one. [[2026_Xu_PreDE|Xu et al. (2026)]] address the evaluation cost directly: an offline rule calibrated on action deviations accepts, rejects or defers a quantization configuration of a world action model before any robot trial, deciding 21 of 28 held-out configurations correctly, with 450 Franka Research 3 trials confirming that high-deviation configurations degrade; its inference ran on an off-board desktop GPU, so it supports the methodology rather than an onboard hardware tier.

Across these papers, a small set of layers rather than the nominal bit width or pruning ratio decides whether a compressed policy still works on the robot, which connects robotics to the broader question of predicting compression damage before deployment in [[Quantization]]. Evidence at lower hardware tiers is thinner: perception networks for small drones on microcontroller NPUs and FPGA offloading of action heads beside an edge GPU have been demonstrated with board-level measurements but without closed-loop robot validation, so the concept's claims about those tiers remain preliminary. Classical robot-dynamics accelerators are a separate, non-neural line of work.

## Key papers

[[2026_Ho_FoldQuantVLA]] — native W4A4 execution of vision-language-action models via TensorRT on Jetson AGX Orin, with real-robot validation showing that protecting a few projection types at 8 bits restores task success.

[[2026_Kim_PrunedVLARecovery]] — aggressive width pruning of a VLA language backbone recovered by offline hidden-state distillation, measured on a manipulator's on-board Jetson Thor.

[[2026_Xu_PreDE]] — offline accept/reject/defer prediction of quantization-induced task degradation for world action models, validated in 450 real-robot trials.

## Open problems

Real-robot trial counts are small (tens to a few hundred episodes per configuration), so differences of a few points in success rate are hard to establish, and there is no shared closed-loop benchmark for compressed policies on fixed onboard hardware. Whether VLA-scale policies can reach the microcontroller or smartphone-NPU tier at all, or will always need GPU-class onboard compute, is unknown; at those tiers only perception components have been shown. How to predict, before trials, which layers of a policy must stay at higher precision is open, and the only offline predictor in this set was validated off-board. Energy, as opposed to latency and memory, is rarely reported for onboard policy execution.

## Research ideas

A closed-loop benchmark protocol for compressed robot policies on a fixed onboard computer (for example a Jetson Orin or Thor module), reporting success rate with confidence intervals, latency, memory and measured energy. Transferring offline degradation predictors from simulated or off-board evaluation to onboard execution, and testing whether they still decide correctly.

## Possible thesis topics

Quantizing and pruning an open VLA policy for a Jetson-class onboard computer and measuring the task-success, latency and energy trade-off on a real or high-fidelity simulated manipulator (Master's). A study of which layers of VLA and world action models are sensitive to compression across model families, aimed at a pre-deployment selection rule validated on hardware (PhD).

## Links

[[Edge_GPU]], [[Quantization]], [[Pruning]], [[Distillation]], [[Generative_EdgeAI]], [[Vision]], [[NPU]]
