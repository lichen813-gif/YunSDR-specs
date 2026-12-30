# FX900 Heterogeneous Accelerator Card

[Documentation home](../../README.md) · [English PDF (8 pages)](FX900_Product_Description_EN.pdf) · [Watch on YouTube (English, 03:11)](https://www.youtube.com/watch?v=1oVafZNStzk)

The FX900 is a general-purpose PCIe accelerator card based on the AMD Versal AI Core VC1902. It combines Arm processors, programmable logic and 400 AI Engine tiles on a single chip. Developers can divide work among these resources for image recognition, equipment monitoring, scientific computing and multichannel signal processing.

[Video chapters and topic index](README.md)

![FX900 REV10 bare board. The four QSFP28 ports are on the left, and the PCIe edge connector is at the bottom.](assets/fx900-board.png)

*FX900 REV10 bare board. The four QSFP28 ports are on the left, and the PCIe edge connector is at the bottom.*

[Architecture and data flow](#architecture-and-data-flow) · [Specifications and installation](#specifications-and-installation) · [Development projects and kit contents](#development-projects-and-kit-contents) · [Application Examples](#application-examples)

## Architecture and data flow

For image detection, the host can send frames over PCIe and receive the coordinates of each object. For a continuous signal, programmable logic can group samples into time windows and stream them directly to the compute units.

To cluster equipment records, the host writes batches to on-board memory. The processor schedules each batch, and programmable logic streams the samples to the AI Engines. They calculate distances to cluster centers. The host filters records by the resulting labels.

![FX900 data paths. The dashed orange arrows show one way to feed samples to a clustering algorithm.](assets/fx900-architecture-en.png)

*FX900 data paths. The dashed orange arrows show one way to feed samples to a clustering algorithm.*

### Choosing where to run each operation

| Resource | VC1902 resources | Role in the clustering example |
| --- | --- | --- |
| Processing system (PS) | Dual-core Cortex-A72<br>Dual-core Cortex-R5F | Schedule batches, set parameters and check completion. The host can share scheduling duties. |
| Programmable logic (PL) | 899,840 LUTs<br>1,968 DSP engines | Buffer and transfer samples at the rate the compute units can accept them. |
| AI Engines (AIE) | 400 AI Engine tiles | Compute distances for multiple samples in parallel and select the nearest center for each sample. |

Check a small batch against a software reference, then time the entire process, including data transfers. If compute units often wait for input, adjust the buffer and block sizes. If computation takes the most time, try processing more samples in parallel.

The table lists device totals. Check the implementation report for actual resource use. The clustering design is illustrative.

## Specifications and installation

The full-height, three-quarter-length FX900 occupies two slots. The mechanical drawing specifies a length of 254.00 mm and a height of 111.15 mm. Allow clearance for the front cables, fan intake and rear connectors.

![The fan on the right pushes air across the heat sink toward the QSFP28 bracket on the left.](assets/fx900-connectors-en.png)

*The fan on the right pushes air across the heat sink toward the QSFP28 bracket on the left.*

| Component | FX900 REV10 configuration |
| --- | --- |
| Device | AMD Versal AI Core XCVC1902-2MSEVSVA2197 |
| Memory and flash | 16 GB LPDDR4 (8 × 2 GB) at up to 3200 MT/s on the board. Two 1 Gbit flash devices store configuration images. |
| Host interface | PCIe ×16 edge connector. Use one Gen3 ×16 link or two Gen4 ×8 links. Dual ×8 operation requires motherboard support for slot bifurcation and the corresponding BIOS setting. |
| High-speed ports | 4 × QSFP28. The hardware guide lists 100GE, 40GE and 4 × 25GE modes. Each requires a compatible design, modules and link partner. |
| Network and debug | One RJ45 Gigabit Ethernet port. USB Type-C provides JTAG and UART access. |
| Boot options | Select JTAG, QSPI or microSD with switch SW1. |
| Power and cooling | 12 V supply, 8-pin auxiliary power connector and variable-speed fan. The card can operate outside a host slot with external power. |

### Check the motherboard settings before connecting

The XDMA example uses two Gen4 ×8 links. If the host detects only one endpoint, check slot bifurcation support and the BIOS settings. For standalone debugging, use the supplied power adapter and harness, then connect a development PC via USB-C.

Specifications and illustration from the FX900 Hardware Interface User Guide, Issue 01, pp. 3–8, 15 and 22–27.

## Development projects and kit contents

The base projects use Vivado 2025.1. Use Vitis 2025.1 for processor applications. Start with the serial example to verify program execution and console output, then choose an Ethernet, PCIe or high-speed link test.

| Test | Project | Setup and expected result |
| --- | --- | --- |
| Serial console | `fx900_ipi_noddr` | Connect USB-C and run the application from on-chip memory. Look for Hello World on the console. |
| Ethernet echo | `fx900_ipi` | Connect RJ45 and run the lwIP Echo Server. Read the board IP address, send TCP data and verify the echo. |
| PCIe transfers | `xdma_1_ex` | Use a bifurcated slot and matching drivers. Confirm both endpoints appear, then test reads and writes from the host. |
| Link loopback | `qsfp_ibert_test` | Connect ports in pairs with compatible cables. Match the transmit and receive patterns, reset the counters and check bit and error counts. |

### Reading the link test results

The tutorial configures IBERT for 25.78125 Gb/s per lane. With PRBS7, Link 0 recorded zero errors over approximately 5.84 trillion bits. This observation applies to that physical link test. Measure application throughput separately.

![Interface tutorial, p. 9. The Bits and Errors columns show how many bits the link checked and how many errors it recorded after reset.](assets/fx900-ibert.jpg)

*Interface tutorial, p. 9. The Bits and Errors columns show how many bits the link checked and how many errors it recorded after reset.*

The project sets the nominal line rate. The Status column shows the observed rate. Reset the counters after changing the transmit or receive pattern.

### Programming the AI Engines

Chapters 4–6 of the FX900 Interface Test and Development Examples cover bare-metal AI Engine programming, AXI4-Stream connections and kernel simulation. For the input 3 + 2j, the example kernel computes the sum (3 + 2) and difference (3 − 2) of the two components. The expected output is 5 + 1j.

### Kit contents and extra equipment

The kit includes the FX900, a 12 V adapter, a USB debug cable, an Ethernet cable, a 32 GB microSD (TF) card, a card reader and a disc with supporting files. High-speed loopback cables are required for loopback tests and are not included.

See the FX900 kit list and interface tutorial. Check your tool licenses before running the AI Engine examples.

## Application Examples

The AMD VCK190 and VCK5000 both use the VC1902. When porting the examples in this guide, adapt the clocks, memory layout and interfaces to the FX900.

Each model or algorithm requires adaptation and validation on the FX900. Simulations and reference platform results do not establish FX900 performance.

**Further reading**  [AMD VCK190 evaluation board](https://www.amd.com/en/products/adaptive-socs-and-fpgas/evaluation-boards/vck190.html) · [AMD VCK5000 card features](https://docs.amd.com/r/en-US/ug1531-vck5000-install/Card-Features)

### Locating parts on a conveyor

[Watch on YouTube at 00:24](https://www.youtube.com/watch?v=1oVafZNStzk&t=24s)

A sorting line carries nuts and washers. For each part, an object detector returns a class, a confidence score and a bounding box. The host counts the parts and sends their coordinates to the sorter.

![Three nuts and two washers on a conveyor. The boxes illustrate the expected detector output.](assets/fx900-inspection-en.png)

*Three nuts and two washers on a conveyor. The boxes illustrate the expected detector output.*

AMD published YOLOv5 inference benchmarks for the VCK190. For an FX900 prototype, adapt the model quantization, runtime and interfaces. Replay labeled images over PCIe, check classes and positions, then measure the time from submitting a frame to receiving its coordinates.

### How text and images become matrices

[Watch on YouTube at 00:39](https://www.youtube.com/watch?v=1oVafZNStzk&t=39s)

The CAT team accelerated BERT-Base and ViT-Base on the VCK5000. To test a port, fix the input shape and precision, then compare intermediate matrices from one attention layer with a software reference.

![BERT uses text tokens and ViT uses image patches. The matrices illustrate sequences of vectors.](assets/fx900-transformer-en.png)

*BERT uses text tokens and ViT uses image patches. The matrices illustrate sequences of vectors.*

### From bounding boxes to 3D segmentation

[Watch on YouTube at 00:53](https://www.youtube.com/watch?v=1oVafZNStzk&t=53s)

In medical imaging research, a segmentation model labels individual voxels. AMD’s VCK190 benchmarks include 3D U-Net. Use synthetic volumes to check that regions remain continuous across tile boundaries.

**Further reading**  [AMD VCK190 inference benchmarks (UG1354)](https://docs.amd.com/r/3.0-English/ug1354-xilinx-ai-sdk/VCK190-Evaluation-Board) · [CAT Transformer acceleration study](https://arxiv.org/pdf/2409.09689)

### Finding similar operating conditions

[Watch on YouTube at 01:03](https://www.youtube.com/watch?v=1oVafZNStzk&t=63s)

Normalize temperature and vibration amplitude, then use K-means to group similar readings. Select a few representative samples from each cluster and compare them with the equipment logs.

![Host simulation with 180 synthetic records. Crosses mark cluster centers. Colors and shapes identify clusters.](assets/fx900-clusters-en.png)

*Host simulation with 180 synthetic records. Crosses mark cluster centers. Colors and shapes identify clusters.*

Start with three centers. Assign each point to its nearest center, then recompute each center as the mean of its members. Repeat until the centers stabilize. In the lower left, several orange points turn blue as the centers move. Cluster membership alone cannot establish whether a machine has failed.

### Processing a million records in batches

[Watch on YouTube at 01:28](https://www.youtube.com/watch?v=1oVafZNStzk&t=88s)

Researchers at Politecnico di Milano used programmable logic to move data and AI Engines to run vectorized K-means on the VCK5000. On the FX900, the host could transfer the next batch while the card processes the current one.

![A four-batch pipeline. Bar positions show the order of operations. Bar lengths are illustrative.](assets/fx900-batches-en.png)

*A four-batch pipeline. Bar positions show the order of operations. Bar lengths are illustrative.*

At two 32-bit floating-point values per record, one million records require 8 MB of input. Returning one byte per label adds 1 MB of output. These decimal figures exclude protocol and control overhead.

Use the same centers for every batch in an iteration. Combine feature sums and counts across all batches before updating the centers. This keeps the assignments independent of batch order.

**Further reading**  [Vectorized K-means on the VCK5000](https://re.public.polimi.it/bitstream/11311/1311651/1/KMeans_FPL.pdf)

### How neighboring cells shape a weather forecast

[Watch on YouTube at 01:38](https://www.youtube.com/watch?v=1oVafZNStzk&t=98s)

Atmospheric advection models use nearby cells to calculate each new grid value. A VCK5000 study found that moving data between programmable logic and AI Engines affected overall speedup. Compare numerical error and time per step when deciding how to divide the work.

![At each step, every cell takes the mean of its value and its left neighbor’s value. The grid wraps at the edges.](assets/fx900-advection-en.png)

*At each step, every cell takes the mean of its value and its left neighbor’s value. The grid wraps at the edges.*

### Lossless compression of hyperspectral images

[Watch on YouTube at 01:53](https://www.youtube.com/watch?v=1oVafZNStzk&t=113s)

The same field can appear brighter in one spectral band than in another. Researchers tested CCSDS 121 and 123 on the VCK190. CCSDS 123 handles multispectral and hyperspectral images. In lossless mode, compare every decoded pixel with the original, then check file size and processing speed.

![Three synthetic bands (B1–B3) show the same area at different wavelengths.](assets/fx900-compression-en.png)

*Three synthetic bands (B1–B3) show the same area at different wavelengths.*

### Selecting events from a detector stream

[Watch on YouTube at 02:02](https://www.youtube.com/watch?v=1oVafZNStzk&t=122s)

A VCK190 demonstrator for the Belle II experiment used a dynamic graph neural network to select events. To evaluate a similar design, replay labeled events, examine which ones the model retains and measure the longest decision time.

![Detector hits form a graph. The bars show illustrative scores for a series of events.](assets/fx900-events-en.png)

*Detector hits form a graph. The bars show illustrative scores for a series of events.*

**Further reading**  [Atmospheric advection](https://nickbrown.online/wp-content/uploads/2023/01/AIE_PW_advection.pdf) · [On-board image compression](https://zenodo.org/records/13863610/files/VersalAIEnginesforOnBoardDataCompressionImplementationandPerformanceAnalysisofCCSDS121andCCSDS123.pdf) · [Belle II event selection](https://arxiv.org/pdf/2605.10612)

### Steering an antenna array

[Watch on YouTube at 02:12](https://www.youtube.com/watch?v=1oVafZNStzk&t=132s)

Multiply each channel by a complex weight and add the results to strengthen the response in one direction. AMD’s VCK190 beamforming tutorial arranges the weights in matrices, uses AI Engines for uplink and downlink processing and checks the output against reference data.

![Calculated response of an eight-element linear array with half-wavelength spacing, steered to 20°.](assets/fx900-beamforming-en.png)

*Calculated response of an eight-element linear array with half-wavelength spacing, steered to 20°.*

### Finding four tones in a wideband signal

[Watch on YouTube at 02:22](https://www.youtube.com/watch?v=1oVafZNStzk&t=142s)

The AMD and Fidus Sandpiper project implements a polyphase channelizer and space-time adaptive processing on the VCK190. Use four test tones to check which subband receives each peak, then compare output levels and leakage into adjacent bands.

![Simulated input spectrum at 1.024 MS/s with a 1,024-point FFT and a Hann window. The peak defines 0 dB.](assets/fx900-channelizer-en.png)

*Simulated input spectrum at 1.024 MS/s with a 1,024-point FFT and a Hann window. The peak defines 0 dB.*

#### Testing a live stream on the FX900

In a live stream, new samples arrive at a fixed rate. Check the results for accuracy and watch whether the buffers fill up over time.

Replay known samples from the host before connecting a live source. The four QSFP28 ports carry digital data. An external device must digitize RF signals first. Record link errors, payload throughput and processing latency separately.

**Further reading**  [AMD beamforming tutorial (Vitis 2025.1)](https://docs.amd.com/r/2025.1-English/Vitis-Tutorials-AI-Engine-Development/Beamforming?contentId=YjTsfu706be88rBo4ohfFw) · [AMD and Fidus Sandpiper project](https://github.com/Xilinx/sandpiper)
