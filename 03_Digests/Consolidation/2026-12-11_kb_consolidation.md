# Knowledge Base Consolidation — 2026-12-11

## Scope Reviewed

Third consolidation cycle, covering evidence accumulated since 2026-10-07: the weekly digests of 2026-10-11 through 2026-12-06, the November monthly report (dated 2026-12-01; no October monthly exists), the eight candidates in the active queue (five `ready_for_review`, three `watching`), the closed-candidate history, the taxonomy and the concept pages touched by the queue (NPU, On-device Learning, Quantization, Pruning, Cortex-M, RISC-V, Continual Learning, Mixture-of-Experts & Edge LLM Serving, Generative EdgeAI), plus the existing records for FALCON, Hydra, the Jetson profiling study and the INT8-portability study.

Unlike the previous cycle, primary sources were readable: arXiv PDFs were converted to text in full, and 27 papers were checked against their primary source. Two sources stayed partly closed. The memristor SoC of Song et al. (Wiley; full text returned HTTP 403) was verified from its publisher-deposited abstract only, and its record says so. For EPIC and eODL no full text could be obtained, so neither is stated on any concept page.

## Main Signals

The cycle's verified evidence converges on one idea that cuts across the Hardware, Algorithms and Applications branches: **what can be deployed, and at what cost, is set by the contract between the model and the target's toolchain, not by parameter or MAC counts.**

- On microcontroller NPUs the contract is the supported operator set and the activation-memory ceiling.
- On smartphone NPUs it is the vendor's own quantization path.
- On edge GPUs it is the inference framework, which decides batch-1 latency, energy per token and which models run at all.
- On NPUs without backward-pass primitives it decides which form of on-device training is possible.

The second signal is that analog in-memory computing has crossed from simulation to fabricated systems-on-chip in three independent groups. The third is that robotics has become a real EdgeAI application, judged by closed-loop task success rather than offline accuracy.

Verification also corrected several digest-level claims, and these corrections shaped what was written:

- FALCON is circuit simulation, not 14 nm silicon.
- NPLSD's accuracy results are simulation-level.
- MEGATRON's language-model results are modeled.
- The Jetson bandwidth tax was measured on Thor only.
- PreDE's robot ran its model on an off-board desktop GPU.
- LazyWeights' Orin gains are partly modeled.

## Existing Concepts Updated

**[[NPU]] (merge of `restricted-operator-set-codesign-mcu-npu`).** Added an "operator-set compatibility as the binding deployment constraint" passage to Evolution of the concept. It records three things:

- NPLSD's operator-by-operator mapping on the STM32N6 Neural-ART, with the caveat that its accuracy is simulation-level.
- LiSenNet's measured redesign around supported operators: a real-time factor of 0.30, and stateless execution an order of magnitude slower.
- The CubeSat pipeline's convolution-only design for operator coverage.

The passage cross-links QScheduler (no backward primitives on the NPU) and the INT8-portability study (vendor-owned quantization). The FALCON entry was rewritten: the paper is simulated, and it now points to [[In-Memory_Computing]]. Also added: six Key papers entries, an open problem (no portable statement of operator coverage; evidence concentrated on one NPU family), a research idea and a thesis topic.

- *Why:* the existing page treated NPUs only as throughput accelerators.
- *Sources:* [[2026_Panahi_NPLSD]], [[2026_Laroche_LiSenNetEmbedded]], [[2026_Capogrosso_TinyMLCubeSat]], [[2026_Amaral_QScheduler]], [[2026_Shin_INT8Portability]].

**[[On-device_Learning]] (merge of `integer-only-npu-constrained-on-device-training-mcu`).** Added a "training under an inference-only runtime" passage organized as three regimes:

1. Integer or memory-budgeted back-propagation (existing Deutel and TinyTrain records).
2. Gradient-free adaptation, split into zeroth-order weight updates (QScheduler) and statistics re-centering without weight updates (FORGE).
3. Deferred consolidation on a better-provisioned device (Hypnos).

ReCIM-HD's fabricated gradient-free learning chip is included. The page states plainly that measured on-device training energy is still the evidence gap.

- *Sources:* [[2026_Amaral_QScheduler]], [[2026_Rehan_FORGE]], [[2026_Guedes_Hypnos]], [[2026_Fan_ReCIMHD]].
- *Left out:* the snippet-level papers (SRAM budgeting, TinyMQT, Sparse-BP, eODL, EPIC) are not stated on the page.

**Reciprocal updates.** Each of the following received a short Evolution passage with an inline link and a Key papers entry, because new records link to them:

- [[Quantization]]: robotics and closed-loop acceptance; [[2026_Ho_FoldQuantVLA]], [[2026_Xu_PreDE]].
- [[Pruning]]: [[2026_Kim_PrunedVLARecovery]].
- [[Cortex-M]]: [[2026_Capogrosso_TinyMLCubeSat]].
- [[Continual_Learning]] and [[RISC-V]]: [[2026_Guedes_Hypnos]].
- [[MoE_Edge_LLM_Serving]]: [[2026_Do_EdgeGPULLMCharacterization]].
- [[Generative_EdgeAI]]: [[2026_Liao_VLMEnergyEdge]], [[2026_Nadalini_MEGATRON]].

[[Distillation]] gained a link to [[Robotics]].

## New Concepts Added

**[[In-Memory_Computing]] (Hardware; promoted from `in-memory-computing-emerging-nvm-hardware-gap`).**

- *Scope:* analog compute-in-memory on non-volatile memory. Digital SRAM compute-in-memory stays under [[NPU]], and spiking/event hardware under [[Event-Driven_Neuromorphic_Accelerators]].
- *Anchors:* three fabricated chips from groups with disjoint author lists:
  - MEGATRON: PCM, 28 nm, 57.5 TOPS/W on matrix-matrix work.
  - The memristor SoC of Song et al.: 65 nm, 21.3 TOPS/W, 80.36% on Visual Wake Words; abstract-level.
  - ReCIM-HD: ReRAM, 40 nm, 75.8 and 44.17 TOPS/W.
- *Context:* FALCON is kept as a simulated MTJ design.
- *Organizing idea:* the page is built around four strategies for analog imperfection — tolerate, calibrate, selective precision, certify. Certification is named only as an open problem.
- *Why a new concept rather than a merge:* none of the existing Hardware nodes describes computation inside the memory array or its non-ideality problem.

**[[Edge_GPU]] (Hardware; promoted from `mcu-npu-tier-edge-gpu-hardware-gap`).**

- *Anchors:* four independent characterization groups:
  - Chakraborty et al. (Ghent/imec).
  - Hydra (Northeastern-led).
  - Do et al. (Harvard, IISWC 2026; read in full from the author-hosted PDF).
  - Liao et al. (external power metering).
- *Finding:* on Jetson-class SoCs the host CPU, the shared DRAM and the runtime stack shape performance as much as the GPU. For example, per-token latency spans 3x across frameworks while GPU kernel time stays within 1.3x.
- *Scope:* the page deliberately does not claim fixed-function accelerators for the whole family, and lists their unused potential as an open problem.

**[[Robotics]] (Applications; promoted from `robotics-edge-ai-applications-gap`).**

- *Anchors:* three unrelated groups with real-robot trials: FoldQuantVLA on Jetson AGX Orin, pruned-VLA recovery on an on-board Jetson Thor, and PreDE's offline degradation predictor.
- *Scope decision* (the open question carried since September): the concept spans tiers in principle, but the verified onboard evidence is Jetson-class. The page says that MCU-NPU and FPGA evidence is board-level without closed-loop validation, and that rigid-body-dynamics accelerators are a separate, non-neural line.
- *Shared finding:* a few layers, not the nominal bit width or pruning ratio, decide whether a compressed policy still works.

The taxonomy gained three bullets and a field note: "Deployability is a contract between model and toolchain, at every tier". Five Known gaps entries were removed to mirror the queue, leaving three.

## Paper Analyses Added or Updated

Fourteen records were added, all read from full text except Song et al.:

| Record | Primary source |
|---|---|
| [[2026_Panahi_NPLSD]] | arXiv:2609.25022 |
| [[2026_Laroche_LiSenNetEmbedded]] | arXiv:2609.29866 |
| [[2026_Capogrosso_TinyMLCubeSat]] | arXiv:2603.20174; ICCPS 2026 |
| [[2026_Amaral_QScheduler]] | arXiv:2607.18802 |
| [[2026_Rehan_FORGE]] | arXiv:2609.01683; TMLR |
| [[2026_Guedes_Hypnos]] | arXiv:2611.24637 |
| [[2026_Nadalini_MEGATRON]] | arXiv:2609.35254 |
| [[2026_Fan_ReCIMHD]] | arXiv:2611.23973; ESSERC'26 |
| [[2026_Song_MemristorIMCSoC]] | DOI 10.1002/aisy.202501225; abstract-level |
| [[2026_Do_EdgeGPULLMCharacterization]] | Author-hosted PDF; DOI 10.1109/IISWC71020.2026.00047 |
| [[2026_Liao_VLMEnergyEdge]] | arXiv:2610.20136 |
| [[2026_Ho_FoldQuantVLA]] | arXiv:2609.24433 |
| [[2026_Kim_PrunedVLARecovery]] | arXiv:2609.19579 |
| [[2026_Xu_PreDE]] | arXiv:2609.19441 |

Every record carries a **PDF:** link (arXiv PDF where one exists, otherwise DOI or the author-hosted PDF) and a verification note. The MEGATRON record flags its ARC-Challenge figures as reconstructed from a garbled extraction.

One record was updated: [[2026_Razi_FALCON]]. Its verification note now states that it is HSPICE simulation on a 14 nm FinFET model, and it now links to [[In-Memory_Computing]].

Verified but deliberately not recorded:

- NAVIR: better suited to Event-Driven / Neuromorphic Accelerators; no MCU or smartphone NPU.
- MixFold: smartphone NPU datatypes; not cited on any page.
- EdgeDAE: no robot; venue not confirmed.
- MCUFlowNet: flight simulated.
- APEX-RBD: non-neural workload.
- Albireo: same authors as Hydra.
- LazyWeights: gains partly modeled.
- IMC-CLINIC, SMART-AIMC and the temperature study: analog compute, but not non-volatile memory.
- RACE-AIMC: simulation-only.

## Candidates Kept Under Observation

These remain observed trends in the queue, not persistent knowledge. None of them was promoted, though each now has a clear landing place:

- **Certified / risk-aware selective inference for imperfect edge accelerators** (`watching`). RACE-AIMC was located (arXiv:2609.03149) and is simulation-only, with no specific memory technology. Its parent topic is now [[In-Memory_Computing]], whose open problems name the idea generically. If a hardware-validated second paper appears, the preferred outcome is a merge there.
- **Pre-deployment prediction of quantization-induced degradation** (`watching`). PreDE is now verified and recorded, but its prediction study is simulated and its inference ran off-board, so the bar (MCU/NPU validation or a second peer-reviewed positive result) is unmet. [[Quantization]] already names the problem as open; a future merge would land there.
- **Memory traffic, not arithmetic, as the cost model for edge inference** (`watching`). The verified Jetson bandwidth-tax and bandwidth-model results (Thor) now support it at the edge-GPU tier. The MCU-tier anchor (the memory-wall benchmark) was not read in full, and no paper yet tests a bytes-moved cost model against MAC-based prediction on MCU hardware.

## Candidates Rejected

None. Every reviewed candidate was either resolved into the Knowledge Base or kept with a defined bar.

## Knowledge Graph Changes

- **[[NPU]]** now connects to [[Cortex-M]], [[On-device_Learning]], [[In-Memory_Computing]] and [[Edge_GPU]]. It now holds the constraint relation "accelerator operator set → deployable architecture". The training relation "accelerator without backward primitives → forward-only training" runs from NPU to On-device Learning.
- **[[Edge_GPU]]** connects the Hardware branch to [[Robotics]], [[Generative_EdgeAI]] and [[MoE_Edge_LLM_Serving]]. This records the deployment-target relation that previously lived only in prose about "how edge is edge".
- **[[In-Memory_Computing]]** links to [[On-device_Learning]] through gradient-free learning rules that map onto analog arrays (ReCIM-HD), and to [[Generative_EdgeAI]] through MEGATRON.
- **[[Robotics]]** is the first Applications concept whose acceptance criterion is closed-loop success. It ties [[Quantization]], [[Pruning]] and [[Distillation]] to [[Edge_GPU]].

**Consistency review**

- The repository checker reports 0 errors.
- No duplicate concepts were created; Edge GPU and Robotics were scoped jointly, so that hardware and application do not overlap.
- No broken wikilinks were found in the Knowledge Base.
- FALCON's silicon claim was corrected in its record, on NPU and on the new page.

Flagged for a future cycle, not fixed: a stricter reciprocity check finds 62 pre-existing cases where a record lists a concept whose Key papers section does not name it. Examples are Hydra → Quantization and INT8-portability → Quantization / ONNX_Runtime / Cortex-A. None involves records added this cycle. Fixing them is a mechanical editorial pass, best done in one batch.

## Emerging Research Questions

- Is operator-set compatibility a property of one accelerator family (ST Neural-ART dominates the verified evidence), or common to Ethos-U, Neutron and RISC-V NPUs?
- On hardware that executes only integer forward passes, which form of adaptation — zeroth-order weight updates, statistics re-centering, prototype updates or deferred consolidation — gives the best accuracy per joule, measured on the same board?
- How large must the digitally protected fraction of an analog in-memory model be, and can it be chosen before deployment?
- Do compressed robot policies fail because of a small, predictable set of layers across model families? If so, can an offline predictor validated off-board be trusted for onboard execution?
- How much of edge-GPU efficiency is left unused by the fixed-function accelerators that none of the characterization studies exercised?

## Potential Thesis and Research Opportunities

- **Cross-vendor operator-coverage study on MCU NPUs (Master's).** Port the same small transformer and convolutional models to the STM32N6 Neural-ART and an Arm Ethos-U target, measure host fallback, latency and energy, and test convolutional substitutions. Builds on [[NPU]].
- **Same-board comparison of on-device adaptation regimes (Master's/PhD).** On an STM32N6, compare integer back-propagation on the Cortex-M55, zeroth-order training on the NPU and forward-only statistics adaptation, with a power profiler. Closes the energy gap named on [[On-device_Learning]].
- **Selective precision for analog IMC (Master's).** Map a TinyML model onto a simulated analog array with realistic device variation and ADC quantization, and compare tolerate, calibrate and selective-precision strategies. Builds on [[In-Memory_Computing]].
- **Shared-memory contention on Jetson modules (Master's).** Quantify how co-located CPU workloads degrade inference through DRAM bandwidth, and evaluate partitioning or scheduling remedies. Builds on [[Edge_GPU]].
- **Closed-loop compression benchmark for robot policies (PhD).** Fix the onboard computer, report success with confidence intervals plus latency, memory and measured energy, and use it to validate pre-deployment degradation predictors on board. Bridges [[Robotics]] and [[Quantization]].
