# A Memristor-Based In-Memory Computing System-on-Chip with Efficient Depthwise Convolution

**Full citation:** Song, W., Cai, F., Park, S., Li, Z., Lee, S., Rao, M., Choi, W., Shin, S., Zhu, Y., Chae, S., Kim, M., Wu, M., Choi, H., Dao, Y., Yi, J., Cho, Y., Cha, S. Y., Ge, N., Xia, Q., Kim, S. G., Hu, M., Yang, J. J. (2026). A Memristor-Based In-Memory Computing System-on-Chip with Efficient Depthwise Convolution. Advanced Intelligent Systems, 8(9), e202501225. University of Southern California; TetraMem Inc.; SK hynix Inc. (R&D Division). Received 1 Oct 2025, accepted 20 May 2026, published online 4 Jun 2026. Peer-reviewed journal article, open access (CC BY 4.0).

**PDF:** [DOI](https://doi.org/10.1002/aisy.202501225)

**Verification note:** The full text could not be read on 2026-12-11: every Wiley full-text and PDF URL tried returned HTTP 403. This record is based only on the publisher-deposited abstract and bibliographic metadata, retrieved from Crossref for this DOI. The abstract states that the results are measured on a fabricated 65 nm SoC. Architectural details, the non-ideality handling strategy, the measurement setup and comparison tables are not covered here and need a full-text pass before citation. Secondary press coverage exists; it was not used as a source for this record.

**Linked concepts:** [[In-Memory_Computing]]

## Abstract summary

The paper presents a memristor-crossbar in-memory computing (IMC) architecture designed to accelerate depthwise convolution (DWC), and a fabricated system-on-chip that implements it. A zig-zag selection-line topology improves memory utilisation compared with conventional 1T1R crossbars while keeping the throughput and energy efficiency of dense operations. Fabricated in a 65 nm CMOS process, the SoC delivers a measured energy efficiency of 21.3 TOPS/W at 100 MHz and raises the per-array weight utilisation of depthwise layers to about 100%. End-to-end deployment of a tailored MobileNetV1 on the Visual Wake Words dataset reaches 80.36% inference accuracy, on par with the same software model quantised to 4-bit precision.

## Research problem

Prior memristor IMC work has focused mainly on dense neural operations. Depthwise convolution, a key operation in lightweight models such as MobileNets, has limited cross-channel data reuse and irregular access patterns, which the authors identify as a challenge for crossbar mapping.

## Key idea

Change the crossbar's selection-line wiring to a zig-zag topology so that depthwise kernels can occupy the array densely, instead of leaving most cells of a conventional 1T1R crossbar unused when mapping per-channel filters.

## Technical contribution

According to the abstract: (1) a memristor IMC architecture tailored for efficient DWC acceleration; (2) the zig-zag selection-line topology, which improves memory utilisation compared with conventional 1T1R crossbars while preserving dense operations' throughput and energy efficiency; (3) a fabricated SoC implementing the architecture with experimental validation; (4) what the authors describe as the first hardware demonstration of depthwise-separable convolution on a memristor-based IMC SoC.

## Experimental methodology

From the abstract: the SoC is fabricated in 65 nm CMOS and characterised experimentally; a tailored MobileNetV1 is deployed end to end on the Visual Wake Words dataset and compared with the same model in software quantised to 4 bits. Details of the measurement setup, device programming procedure and mapping are not available in this record.

## Results

Measured energy efficiency of 21.3 TOPS/W at 100 MHz; per-array weight utilisation of depthwise layers of about 100%; 80.36% end-to-end inference accuracy on Visual Wake Words, on par with the 4-bit software model. Throughput figures, energy efficiency at other frequencies and the effective weight precision of the memristor devices could not be verified from the paper itself.

## Comparison with the state of the art

The abstract positions the work against conventional 1T1R crossbar mapping of depthwise convolution. Quantitative comparisons with other compute-in-memory or digital accelerators were not verified because the full text was unavailable.

## Strengths

Peer-reviewed; measured on fabricated silicon with a back-end-integrated memristor technology involving a memory manufacturer; addresses an operator (depthwise convolution) that is central to edge vision networks but poorly served by standard crossbars; end-to-end accuracy matches a 4-bit software baseline.

## Weaknesses

From the abstract alone, the evaluation covers a single small benchmark (Visual Wake Words) and one network family. Peak throughput and whole-SoC utilisation cannot be assessed without the full text.

## Limitations

Matching a 4-bit software model implies that the analog path delivers roughly 4-bit-equivalent accuracy for this workload; how this is achieved (calibration, compensation, or training) is not verified here. The 65 nm node is older than the 22-40 nm nodes of other recent compute-in-memory chips, which complicates direct efficiency comparisons.

## Open questions

Which non-ideality handling techniques does the chip rely on, and what is their area and energy overhead? Does the zig-zag topology generalise to other kernel sizes and to depthwise layers in MobileNetV2/V3-style inverted residual blocks?

## Possible extensions

Evaluating larger depthwise-separable networks and other datasets; porting the zig-zag topology to newer nodes; combining it with drift and temperature compensation.

## Relevance to our research

For EdgeAI research at EliosLab (DITEN, University of Genoa), this is a fabricated, peer-reviewed example showing that memristor compute-in-memory can run the depthwise-separable CNNs common in TinyML vision, on a benchmark (Visual Wake Words) that is standard in TinyML evaluation.

## Possible thesis topics

Master's: map MobileNet-style depthwise layers onto conventional and zig-zag crossbar models and quantify utilisation and accuracy under device noise. PhD: co-design of lightweight network operators and crossbar topologies for analog in-memory edge vision.

## Possible collaborations

The USC group of J. Joshua Yang, TetraMem and SK hynix R&D, who authored this work.

## Links to related papers

[[2026_Nadalini_MEGATRON]] — independent fabricated analog non-volatile (PCM) compute-in-memory SoC, focused on edge GenAI.
[[2026_Fan_ReCIMHD]] — independent fabricated ReRAM compute-in-memory accelerator with a hybrid digital-analog search for accuracy protection.
[[2026_Razi_FALCON]] — simulated MTJ in-memory architecture for fault-tolerant arithmetic.
