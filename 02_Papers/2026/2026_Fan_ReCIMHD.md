# ReCIM-HD: A 40 nm On-Device Learning Accelerator with Hyperdimensional Computing via Importance-Based Hybrid Digital-ReRAM CIM

**Full citation:** Fan, K., Song, C. E., Jain, S., Xu, W., Hota, G., Yang, H., Liu, L., Chang, M.-F., Diaz, C. H., Cauwenberghs, G., Rosing, T., Kang, M. (2026). ReCIM-HD: A 40 nm On-Device Learning Accelerator with Hyperdimensional Computing via Importance-Based Hybrid Digital-ReRAM CIM. arXiv:2611.23973 [cs.AR]. University of California San Diego; EPFL; Taiwan Semiconductor Manufacturing Company (TSMC) (Fan and Song co-first authors). Submitted 18 Nov 2026. arXiv comment: "ESSERC'26" (conference paper version).

**PDF:** [arXiv PDF](https://arxiv.org/pdf/2611.23973)

**Verification note:** Full text read from the arXiv PDF on 2026-12-11. Energy-efficiency, power and ReRAM read/VMM distributions are silicon measurements on the fabricated 40 nm chip. The paper does not state explicitly whether the end-to-end accuracy-versus-protected-ratio results (Fig. 12) were obtained on chip or by simulation using measured characteristics. The die area is given as 5.1 mm2 in the text but 10.6 mm2 in Table I; absolute accuracy values were only available in a figure and are not quoted.

**Linked concepts:** [[In-Memory_Computing]], [[On-device_Learning]]

## Abstract summary

ReCIM-HD is an on-device learning (ODL) accelerator that combines gradient-free hyperdimensional computing (HDC) with ReRAM-based analog compute-in-memory (CIM). It uses non-volatile ReRAM to store class hypervectors and perform CIM similarity search, which allows power-gating during idle periods without data loss, and a hybrid digital-analog inference flow that keeps a small accuracy-critical subset of dimensions in digital logic. A Kronecker HD encoder reduces encoding cost and a custom ISA provides programmability. Fabricated in 40 nm, it reports 44.17 TOPS/W in hybrid mode and 75.8 TOPS/W in ReRAM CIM mode.

## Research problem

The paper identifies three challenges for edge ODL: gradient-based training is expensive and on-chip memory is limited; volatile memory forces model reloads when largely idle edge devices are power-gated; and analog CIM and device non-idealities (the paper cites ADC offset, thermal noise and accumulated errors) cause significant accuracy degradation.

## Key idea

Use HDC, whose training is bundling of bipolar hypervectors, so learning needs no backpropagation; store the class hypervectors in dense non-volatile ReRAM and compute similarity in-array; and protect accuracy by computing only the most important hypervector dimensions digitally, chosen once offline with an importance score.

## Technical contribution

An HD module performs encoding, training, retraining and digital similarity search; a ReRAM CIM module (1k x 1k 1T1R array with drivers and ADCs) stores bipolar class hypervectors. Dimension importance is ranked by beta*V_i + (1 - beta)*A_i, where V_i and A_i are the variance and mean of deviations of class hypervectors from a synthetic reference vector; the top alpha fraction is processed digitally (64 bits per cycle via XOR and adder tree) and the rest (about 90%) in analog CIM, and the two partial scores are summed. Normal storage uses two cells per bipolar bit; CIM uses a double-differential mapping with four cells per bipolar bit, which the authors state improves accuracy and noise tolerance. Source-line voltages are digitised by 4-bit flash ADCs, each shared across 16 source lines. The Kronecker encoder reduces storage by 204.8x and computation by 21.3x compared with random-projection encoding. A 20-bit ISA (4-bit opcode, 16-bit operand) exposes write duration and 16/32/64-row activation as knobs, with C/C++ intrinsics.

## Experimental methodology

The chip is fabricated in 40 nm CMOS with a foundry 128 KB 1T1R ReRAM macro and operates at 50-200 MHz and 0.7-1.1 V. ReRAM cell readout distributions were measured on 1024 cells immediately after programming and again one day later, and VMM outputs were compared with expected values with 32 rows activated per cycle. End-to-end accuracy and energy were reported on ISOLET (speech recognition), PAMAP2 (physical activity monitoring) and UCI-HAR (human activity recognition) with hypervector dimension D = 1024 and 10 training epochs, sweeping the protected ratio alpha from 0% (all CIM) to 100% (all digital).

## Results

The ReRAM module consumes 5.4 mW, 11% of total chip power, while achieving 75.8 TOPS/W. With alpha = 10%, hybrid search reaches up to 44.17 TOPS/W at 0.7-1.1 V. A fully analog CIM implementation is 123.87x more energy-efficient than fully digital processing but less accurate; with alpha = 10% the hybrid scheme improves accuracy by 1.91-8.46% over the CIM-only design while still reducing energy by 9.32x relative to the digital-only implementation. Increasing alpha recovers further accuracy at higher energy cost.

## Comparison with the state of the art

The authors report 20.1-56.6x higher energy efficiency and 3.4-6.6x higher area efficiency than prior works, and "up to 20.1x" versus the state-of-the-art accelerator, which is Clo-HDNN (VLSI 2025) by an overlapping author group. Unlike the inference-only ReRAM CIM processor of ISSCC 2023 it compares against, ReCIM-HD supports both learning and inference; it describes itself as the first silicon prototype combining HDC-based ODL with CIM-based inference.

## Strengths

Measured silicon with a foundry ReRAM macro; a simple, explicit and tunable mechanism (alpha) for trading accuracy against energy under analog non-idealities; non-volatile model retention suited to intermittently active edge devices; a programmable ISA rather than a fixed pipeline.

## Weaknesses

The headline comparison is against the group's own previous chip; the die area is inconsistent between text and table; the provenance (on-chip vs simulated) of the accuracy sweep is not stated; workloads are small classification benchmarks with HDC models, not deep networks.

## Limitations

The critical-dimension set is fixed offline and static during inference, so it may not track drift; retention was shown over one day only; the ADC is 4-bit; learning happens in the digital HD module, while ReRAM is used for storage and search.

## Open questions

Does the importance ranking stay valid after on-device retraining and ReRAM drift? How often must class hypervectors be rewritten to ReRAM during continual adaptation, and what is the endurance cost?

## Possible extensions

Re-ranking critical dimensions online after retraining; combining the hybrid scheme with a DNN feature extractor; long-term retention and temperature characterisation.

## Relevance to our research

For EdgeAI research at EliosLab (DITEN, University of Genoa), ReCIM-HD shows a hardware route to on-device learning that avoids backpropagation, and a measured example of "selective precision" (digital protection of a small important subset) as a way to handle analog compute-in-memory errors, relevant to human activity recognition and other sensor workloads.

## Possible thesis topics

Master's: reproduce the importance-based hybrid split in software with an analog noise model on HAR datasets and study the accuracy-energy curve. PhD: drift-aware, continually updated selective-precision schemes for non-volatile compute-in-memory learners.

## Possible collaborations

The UCSD groups of Kang, Rosing and Cauwenberghs, and TSMC co-authors, who authored this work.

## Links to related papers

[[2026_Nadalini_MEGATRON]] — independent fabricated analog PCM compute-in-memory SoC (inference only, GenAI focus).
[[2026_Song_MemristorIMCSoC]] — independent fabricated memristor compute-in-memory SoC for depthwise-separable CNNs.
[[2024_Kwon_TinyTrain]] — gradient-based on-device training on constrained devices, a contrasting route to the gradient-free HDC learning used here.
[[2026_Razi_FALCON]] — simulated MTJ in-memory architecture that tolerates errors through stochastic encoding instead of digital protection.
