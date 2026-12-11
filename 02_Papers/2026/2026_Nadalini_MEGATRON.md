# MEGATRON: a 28nm Analog PCM CiM/Digital System-on-Chip for Edge GenAI at 57.5 TOPS/W and 1.52 Mparam/mm2

**Full citation:** Nadalini, A., Garofalo, A., Greco, L., Belano, A., Antolini, A., Zavalloni, F., Lico, A., Zurla, R., Calvetti, E., Croce, L., Pasotti, M., Cabrini, A., Franchi Scarselli, E., Rossi, D., Conti, F. (2026). MEGATRON: a 28nm Analog PCM CiM/Digital System-on-Chip for Edge GenAI at 57.5 TOPS/W and 1.52 Mparam/mm2. arXiv:2609.35254 [cs.AR]. University of Bologna; Chips-IT; STMicroelectronics; University of Pavia (Nadalini, Garofalo and Greco are marked as equal contribution). Submitted 28 Sep 2026. Preprint; no peer-reviewed venue is stated in the arXiv version.

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2609.35254)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11 (text extraction was partly garbled in tables and figures; numbers below are taken from the running text unless stated). Chip-level figures (frequency, power, TOPS/W, storage density) are measured on fabricated silicon. The SmolLM-135M results are not measured end-to-end: they come from a modeled larger configuration ("MEGATRON-XL") using measured on-chip performance and power, a modeled LPDDR6 device, and a software analog-noise model. The ARC-Challenge accuracy values were reconstructed from a garbled figure extraction and should be re-checked against the PDF before citation.

**Linked concepts:** [[In-Memory_Computing]], [[Generative_EdgeAI]]

## Abstract summary

MEGATRON is a heterogeneous edge GenAI System-on-Chip fabricated in STMicroelectronics 28nm FD-SOI CMOS. It combines a non-volatile analog in-memory-computing engine based on a 4Mi-cell phase-change memory (PCM) array with a RISC-V-based programmable digital neural processing unit. The paper reports up to 3.5 TOPS/W on the RISC-V processors and 57.5 TOPS/W with the PCM compute-in-memory accelerator (PCiM), at a storage density of 1.52 Mparam/mm2 with 4-bit effective weight precision.

## Research problem

Edge GenAI models such as Small Language Models have 10-100x larger memory footprints than perception CNNs and need KV-cache storage; the decode phase of LLMs is typically memory-bound. Non-volatile analog in-memory computing (NV-AIMC) based on ReRAM or PCM can store weights densely on-chip and remove weight traffic, but the authors argue that previous work focused mainly on technological aspects and neglected system-level integration of the technology.

## Key idea

Integrate a multi-level embedded PCM analog compute-in-memory macro as a tightly coupled accelerator inside a programmable RISC-V cluster, so that static weights of linear layers stay on-chip in non-volatile analog form, while non-linear operators (Softmax, GeLU) and flexible kernels run on a dedicated digital accelerator (Softex) and eight RISC-V cores sharing the same tightly-coupled memory.

## Technical contribution

The Heterogeneous Cluster contains eight RISC-V RV32IMCFXpulpNN cores (FlexV), a DMA engine, PCiM and Softex, all attached to a 32-bank, 512 KiB Tightly-Coupled Data Memory with 512 b/cycle aggregate bandwidth (30.72 GB/s at 480 MHz). PCiM stores 2M signed 4-bit (ENOB) weights across eight alternative scenarios and supports 512x512 matrix-vector products with signed 8-bit inputs and up to 11-bit outputs. Each weight uses two PCM cells (positive and negative); inputs are encoded as time intervals on wordlines; bitline voltage regulators counter PCM current-voltage non-linearity; bitline currents are integrated and digitised by current-controlled-oscillator ADCs. An internal 32-bit microcontroller handles configuration, weight programming and calibration. Softex is a 4-lane BF16 accelerator for Softmax and GeLU with INT8-to-BF16 and BF16-to-INT8 converters for compatibility with the 8-bit PCiM activation format.

## Experimental methodology

The die measures 3.38 mm x 3.38 mm; the Heterogeneous Cluster occupies 6.1 mm2 and the PCiM macro 1.34 mm2 (the running text states this yields 1.49 Mparam/mm2). The digital domain was characterised from 0.55 V to 0.90 V and the analog PCiM from 0.80 V to 0.90 V, at room temperature (25 C), using a carrier board with an FPGA for PCM macro characterisation. PCiM was characterised while sweeping average conductance (25, 50 and 75% of maximum G), array utilisation and kernel (GEMM vs single MVM). SmolLM-135M was evaluated on a modeled MEGATRON-XL with two multiplexed PCiM macros to fit one layer (3.54x10^6 parameters) and an 8 MiB L2, with an LPDDR6 device modeled at 60 GB/s and 5 pJ/bit; accuracy was evaluated in PyTorch with 4-bit weights and analog noise modeled following prior work by Antolini et al.

## Results

Measured: maximum frequency 480 MHz at 0.90 V and up to 100 MHz at 0.55 V. FlexV reaches up to 3.5 TOPS/W at 0.55 V with 4x4-bit operands and 46 GOPS at 1.84 TOPS/W at 0.90 V. Softex processes up to 560 Mtoken/s at 25 Gtoken/s/W at 0.90 V, or up to 63 Gtoken/s/W at 0.55 V. PCiM achieves up to 868 GOPS at 18.9 TOPS/W in MVM and 2.64 TOPS at 57.5 TOPS/W in GEMM. Modeled SmolLM-135M: WinoGrande 52.09% (baseline), 52.88% (W4A8), 52.28% +/- 0.58% (W4A8 + noise); HellaSwag 40.94%, 40.20%, 39.82% +/- 0.10%; ARC-Challenge approximately 30.97%, 31.40%, 30.72% +/- 0.32% (reconstructed). In prefill, PCiM gives about 60x speedup on static-weight layers and Softex about 14x on non-linearities, for about 2.5x overall per-layer speedup; in decode, about 3.3x time/token improvement over the RISC-V cluster and about 10.5x better energy efficiency overall.

## Comparison with the state of the art

Against ReRAM-based (ISSCC 2026) and PCM-based (ISSCC 2022) CiM-only designs, MEGATRON reports 2.44x and 27.4x higher CiM storage density at comparable bit-equivalent energy efficiency, noting that the competitors benefit from 55% input sparsity. Against Hermes (64 PCM tiles, Nature Electronics 2023) it reports comparable single-tile performance and area efficiency, 5.5x higher energy efficiency and 32.3x greater storage density. Against Diana (SRAM analog CiM) and an MRAM-based SoC named Falcon (ESSERC 2025, Xie et al.; unrelated to the MTJ stochastic-computing FALCON of Razi et al.) it reports 2.98x and 15.9x area efficiency and 23.6x and 17.5x storage density, while acknowledging Diana's higher peak energy efficiency. Against an SRAM digital CiM SoC it reports 1.2x area and 5.94x energy efficiency, and against near-memory SoCs (including Siracusa) 30x and 13x energy efficiency and 47x and 21x area efficiency.

## Strengths

A fabricated, measured, complete SoC rather than a standalone macro; explicit system-level integration of analog PCM with a programmable RISC-V cluster and a non-linear accelerator; very high non-volatile weight density; honest separation of measured silicon results from modeled LLM results; comparison table explicitly flags sparsity assumptions of competitors.

## Weaknesses

The headline LLM evidence is modeled, not measured on chip: one SmolLM-135M layer on a hypothetical MEGATRON-XL. Accuracy under analog noise relies on a noise model rather than on-chip inference. The headline density (1.52 Mparam/mm2) and the in-text figure (1.49 Mparam/mm2 from a 1.34 mm2 macro) differ slightly, and the comparison table lists 1.38 mm2 for the AIMC area. PCiM and Softex access the memory alternately through a static multiplexer.

## Limitations

On-chip capacity is 2 Mparam, so even a 135M-parameter SLM does not fit; temperature, drift over time and endurance are not characterised in this paper (measurements are at 25 C), and the PCM macro itself was described in a prior ESSERC 2025 paper by overlapping authors.

## Open questions

How does accuracy behave on-chip over time and temperature given PCM drift? What is the reprogramming cost when the model changes? Can multiple macros be scaled to whole SLMs without the L3 traffic that PCiM is meant to remove?

## Possible extensions

Measured end-to-end SLM inference on a multi-macro chip; drift-compensation and recalibration policies run by the internal microcontroller; compiler support that partitions Transformer layers between PCiM, Softex and FlexV automatically.

## Relevance to our research

For EdgeAI research at EliosLab (DITEN, University of Genoa), MEGATRON is a concrete Italian silicon reference for analog non-volatile compute-in-memory integrated with an open RISC-V (PULP-family) cluster, and a useful case study in how a heterogeneous SoC partitions Transformer workloads between analog and digital engines.

## Possible thesis topics

Master's: mapping small Transformer or keyword-spotting models onto a PCiM-plus-RISC-V cost model and studying the analog/digital partition. PhD: drift- and temperature-aware deployment for PCM compute-in-memory SoCs, combining noise-aware training with runtime recalibration.

## Possible collaborations

The University of Bologna PULP group (Rossi, Conti) and STMicroelectronics / University of Pavia PCM teams, who authored this work.

## Links to related papers

[[2026_Razi_FALCON]] — simulated MTJ stochastic-computing in-memory architecture; contrasts with MEGATRON's measured PCM silicon (note: the "Falcon" in MEGATRON's comparison table is a different MRAM SoC).
[[2026_Song_MemristorIMCSoC]] — independent fabricated memristor (ReRAM) compute-in-memory SoC for edge CNN inference.
[[2026_Fan_ReCIMHD]] — independent fabricated 40 nm hybrid digital-ReRAM compute-in-memory accelerator with on-device learning.
