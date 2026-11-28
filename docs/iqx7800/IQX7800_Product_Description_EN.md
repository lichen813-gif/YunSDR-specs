# IQX7800 Product Description

This guide covers **IQX7800 Rev1.1**. The source materials were reviewed on November 27, 2026. [简体中文](IQX7800_Product_Description_CN.md)

IQX7800 is a full-height, single-slot PCIe software-defined radio card with two **AMD Artix UltraScale+ XCAU15P FPGA and Analog Devices ADRV9026** pairs. Each radio device provides 2T2R and can tune its transmit and receive paths separately. The card supports **two transmit center frequencies and two receive center frequencies** in dual-device operation. The devices can run LTE and 5G NR independently or combine as a **4T4R MIMO** radio on a common carrier for each direction.

The wideband implementation configures the main ADRV9026 transmit and receive I/Q interfaces at **491.52 MS/s** and demonstrates an **approximately 400 MHz transmit spectrum** near **3.5 GHz**. The mode serves waveform generation, playback, and link evaluation across a wide frequency span. Sections 5 and 6 give the modulation and receive test conditions.

![Angled photograph of the IQX7800 board without its enclosure](assets/board-hero-transparent.png)

*Figure 1. Photograph of the IQX7800 board.* [Shielding enclosure assembly render](assets/board-with-enclosure.png)

## 1 Key Specifications

| Item | Specification and conditions |
| --- | --- |
| FPGA | 2 × AMD Artix UltraScale+ XCAU15P-FFVB676−2I. |
| RF transceiver | 2 × ADRV9026. The card brings out two transmit and two main receive paths per transceiver for a total of 4T4R. |
| RF connectors | 4 × TRX and 4 × RX, all 50 Ω SMA. RF switches support shared-port TDD and separate transmit and receive ports. |
| Center frequencies | The two TX channels of each device share one TX LO, and its two RX channels share one RX LO. Each ADRV9026 can tune independently of the other. |
| RF test coverage | TX and main RX each cover 12 discrete center frequencies from 0.5 to 6 GHz. |
| Wideband mode | The main TX/RX complex I/Q interfaces at the ADRV9026 run at 491.52 MS/s in this configuration. Figure 6 shows the in-band TX response. Section 6.3 lists the flatness results and test conditions. |
| Host interface | PCIe ×16 mechanical edge connector. The two FPGA projects each configure a PCIe 4.0 ×4 XDMA endpoint, on slot lanes 0–3 and 4–7 respectively. Host lane bifurcation is required to enumerate both devices. |
| Clocking and timing | LMK04828 distributes device clocks and SYSREF to the two radio chains. Onboard GPS provides PPS. The board also has one clock/PPS cascade input and three outputs. |
| Board management | STM32F429 initializes the clock and both RF transceivers and controls calibration. Each FPGA has its own configuration flash. |
| PCB outline | **208.00 mm long × 111.15 mm high**. The full-height bracket occupies one slot. Allow clearance for the heatsink and cables. |
| Power and cooling | The PCIe edge connector and onboard auxiliary terminal connect to the 12 V rail. The mechanical design includes an aluminum heatsink, and the board has a fan connector. |

The ADRV9026 device is specified for center frequencies from 75 MHz to 6 GHz. Section 6 identifies the board-level test frequencies and conditions.

## 2 Interfaces and Bracket

![IQX7800 board front showing callouts for RF, synchronization, GPS, auxiliary power, fan, and PCIe](assets/board-interfaces-deglare.jpg)

*Figure 2. Front photograph of the board. The RF ports are on the left, the cascade connectors are along the top, and the PCIe edge connector is at the bottom.*

| Figure 2 | Connector | Function |
| --- | --- | --- |
| 1 | TRX1–TRX4, RX1–RX4 | Device A uses channels 1 and 2, and device B uses channels 3 and 4. In separate-port operation, transmit through TRX and receive through the matching RX port. In shared-port TDD, TRX switches between transmit and receive time slots. |
| 2 | CLK IN / 3 × CLK OUT | JX2 is the differential clock and PPS input. JX3, JX1, and JX4 are OUT0, OUT1, and OUT2. The SATA-form connectors carry synchronization signals. |
| 3 | GPS antenna | JA6 connects to the onboard NEO-M8N. The bracket provides a GPS opening. Connect the external antenna according to the installed assembly. The adjacent Micro-USB port is for GPS debugging. |
| 4 | 12 V auxiliary power | JP4 is the two-pin auxiliary power terminal. Check polarity against the board markings and system power configuration before connecting it. |
| 5 | FAN | JP3 supplies the cooling fan. The schematic shows 12 V power and fan control. |
| 6 | PCIe | Host connector for I/Q data and control for the two devices. |

![Rev1.1 bracket order from left to right, TRX3, RX3, RX4, TRX4, TRX1, RX1, RX2, TRX2, and GPS](assets/panel-ports.png)

*Figure 3. Connector order as drawn on the Rev1.1 bracket artwork. Blue marks channels 3 and 4, and green marks channels 1 and 2.*

## 3 Host Installation

![Exploded view showing the host lid, enclosed IQX7800 card, and PCIe slot](assets/chassis-exploded.png)

*Figure 4. Exploded host installation. The host is illustrative. Blue arrows indicate the PCIe slot.*

1. Select a mechanical PCIe ×16 slot that accommodates a 208 mm full-height card. Verify that the host can split the first eight slot lanes into two ×4 endpoints. BIOS settings and lane mapping depend on the platform.
2. Power off the host, install the card and secure its bracket. Fit the heatsink and fan for the installed configuration. Allow for airflow, adjacent-slot clearance, and RF cable bends. Connect auxiliary 12 V power according to the system power configuration.
3. Connect 50 Ω RF cables by the bracket labels. Use the corresponding TRX and RX connectors for FDD or separate-port operation. Configure the RF switch and slot timing in firmware for shared-port TDD. Set external attenuation for cabled loopback based on the port levels.
4. After startup, check both PCIe endpoints, negotiated link widths and speeds, driver, and firmware. Test one device first, then check dual-device operation and host streaming at the required bandwidth.

## 4 Architecture and Operating Modes

![IQX7800 system diagram with two FPGAs, two ADRV9026 transceivers, shared timing, and MCU control](assets/system-block-en.png)

*Figure 5. Each FPGA communicates with the host through its own PCIe endpoint. Both radio devices share the board-level clock distribution and management.*

On transmit, host I/Q enters the selected FPGA through PCIe DMA and passes over JESD204 to the ADRV9026. The RF front end and switches route the signal to TRX. On receive, the corresponding RX or shared TDD port feeds the RF amplifier, downconversion, and digital processing. The FPGA returns I/Q to the host. The current 491.52 MS/s projects use four-lane JESD204B links with the FPGA PHY configured for 9.8304 Gb/s per lane.

| Mode | Frequency and channel arrangement | Typical use |
| --- | --- | --- |
| Independent dual-device operation | A and B each run 2T2R. Set A-TX, A-RX, B-TX, and B-RX separately for up to four distinct RF center frequencies. | Run LTE on A and 5G NR on B. Set the carrier, transmit-to-receive frequency spacing, and waveform for each technology to evaluate coexistence and mixed-network behavior. |
| Combined dual-device operation | Tune both TX groups to a common TX center frequency and both RX groups to a common RX center frequency. The application maps the two 2T2R groups into four transmit and four receive channels. | 4T4R MIMO, synchronized four-channel waveforms, and multichannel algorithms. Coherent operation requires startup timing, sample alignment, and RF amplitude and phase calibration. |

## 5 Clocking, Sample Rate, and Bandwidth

| Item | Configuration or measurement |
| --- | --- |
| Reference clock | LMK04828 supplies device clocks, reference clocks, and SYSREF to the two ADRV9026 and FPGA chains. The wideband profile uses a 122.88 MHz ADRV9026 device clock. MCU firmware includes a 122.88 MHz external cascade option and a 10 MHz onboard reference fallback. Verify the onboard reference frequency for the installed assembly. |
| Timing and synchronization | Onboard GPS PPS and cascaded PPS are available to the FPGA. The shared reference and SYSREF support synchronization across both devices. Latency, relative phase, and restart repeatability depend on firmware, startup conditions, and calibration. |
| ADRV9026 sample rate | The MCU wideband profile sets main TX input and main RX output to 491.52 MS/s complex I/Q. The FPGA-to-host stream rate depends on the loaded firmware, sample-rate configuration, and data format. |
| Approximately 400 MHz transmit spectrum | At a 3.5 GHz center frequency with 10 dB TX attenuation, the measured trace shows a waveform approximately 400 MHz wide, from about 3.3 to 3.7 GHz. |

![In-band TX response at a 3.5 GHz center with a −1 to +1 dB vertical scale](assets/tx-wideband-spectrum-en.png)

*Figure 6. In-band TX response at 3.5 GHz and 10 dB TX attenuation. The figure shows the contiguous central portion within −1 to +1 dB.*

At 16 bits I + 16 bits Q per complex sample, 491.52 MS/s gives **1.966 GB/s** of payload per channel and direction, **3.932 GB/s** for two channels per device, and **7.864 GB/s** across four channels per direction. These are full-rate I/Q payload calculations. Sustained board-to-host throughput depends on the negotiated PCIe links, DMA, driver, application buffers, and active channel count.

## 6 Rev1.1 RF Tests

The TX and main RX tests each cover 12 center frequencies from **0.5 to 6 GHz**.

### 6.1 TX Single-Tone Level and 5G NR EVM

The tone was approximately 4 MHz above center with 0 dB TX attenuation. The 5G NR test used a single downlink component carrier, SISO, 30 kHz subcarrier spacing, and 20 dB TX attenuation. Tone readings ranged from **+9.65 to +13.61 dBm**. RMS EVM ranged from **0.64% to 1.69%** and was **0.94%** at 3.5 GHz.

![TX single-tone level](assets/tx-single-tone-en.png)

*Figure 7. TX single-tone level.*

![5G NR TX RMS EVM](assets/tx-nr-evm-en.png)

*Figure 8. 5G NR TX RMS EVM.*

| Center (GHz) | Tone level (dBm) | RMS EVM (%) |
| --- | ---: | ---: |
| 0.5 | 13.61 | 0.65 |
| 1 | 9.65 | 0.85 |
| 1.5 | 12.13 | 1.69 |
| 2 | 13.03 | 0.64 |
| 2.5 | 13.24 | 0.72 |
| 3 | 13.05 | 0.79 |
| 3.5 | 10.53 | 0.94 |
| 4 | 12.68 | 0.76 |
| 4.5 | 12.72 | 0.91 |
| 5 | 12.49 | 0.97 |
| 5.5 | 10.36 | 1.18 |
| 6 | 12.40 | 1.21 |

Tone levels retain the original test reference plane. See Section 7 for the final-stage output P1dB estimate.

### 6.2 TX Single-Sideband Phase Noise

TX attenuation was 0 dB. The table gives single-sideband phase noise at five offsets from the carrier in dBc/Hz.

![Single-sideband phase noise versus center frequency](assets/tx-phase-noise-sweep-en.png)

*Figure 9. Single-sideband phase noise versus center frequency.*

| Center (GHz) | 100 Hz | 1 kHz | 10 kHz | 100 kHz | 1 MHz |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0.5 | −96.48 | −102.69 | −104.66 | −111.17 | −136.92 |
| 1 | −93.32 | −95.01 | −98.79 | −105.73 | −134.99 |
| 1.5 | −91.32 | −88.32 | −89.10 | −95.98 | −126.38 |
| 2 | −84.83 | −90.57 | −92.61 | −104.51 | −130.62 |
| 2.5 | −83.69 | −99.14 | −108.20 | −103.45 | −120.07 |
| 3 | −80.26 | −97.92 | −108.91 | −106.63 | −116.03 |
| 3.5 | −80.03 | −98.73 | −95.14 | −102.49 | −127.72 |
| 4 | −80.64 | −97.07 | −103.26 | −103.70 | −123.24 |
| 4.5 | −81.02 | −94.82 | −104.63 | −102.35 | −120.36 |
| 5 | −80.52 | −89.74 | −102.79 | −102.94 | −113.05 |
| 5.5 | −73.31 | −95.35 | −103.72 | −98.77 | −112.96 |
| 6 | −75.30 | −91.95 | −98.90 | −98.18 | −111.20 |

### 6.3 TX and Main RX In-Band Flatness

With 10 dB TX attenuation, TX flatness is the peak-to-peak power variation read from the measured spectrum trace from **−198 to +198 MHz** relative to center. With an RX input setting of −30 dBm, the RX column gives the peak-to-peak variation across four offsets of **−150, −50, +50, and +150 MHz**.

| Center (GHz) | TX ±198 MHz flatness (dB p-p) | Main RX four-point spread (dB p-p) |
| --- | ---: | ---: |
| 0.5 | 4.92 | 2.46 |
| 1 | 1.67 | 1.93 |
| 1.5 | 3.12 | 1.56 |
| 2 | 2.40 | 0.88 |
| 2.5 | 2.73 | 0.72 |
| 3 | 4.56 | 0.54 |
| 3.5 | 1.85 | 1.30 |
| 4 | 4.04 | 0.72 |
| 4.5 | 2.53 | 0.54 |
| 5 | 4.70 | 1.11 |
| 5.5 | 3.26 | 0.43 |
| 5.8 | — | 0.55 |
| 6 | 4.52 | — |

An em dash indicates no measurement for that direction and center frequency.

### 6.4 Main RX Input Levels

High-level and small-signal curves use the input settings in the test archive. They range from **−25 to −15 dBm** and **−99 to −87 dBm**, respectively.

![Main RX high-level and small-signal input settings](assets/rx-input-levels-en.png)

*Figure 10. Main RX high-level and small-signal input settings.*

| Center (GHz) | High level (dBm) | Small signal (dBm) |
| --- | ---: | ---: |
| 0.5 | −25 | −97 |
| 1 | −24 | −92 |
| 1.5 | −23 | −91 |
| 2 | −23 | −91 |
| 2.5 | −22 | −93 |
| 3 | −22 | −99 |
| 3.5 | −22 | −99 |
| 4 | −22 | −99 |
| 4.5 | −21 | −97 |
| 5 | −19 | −93 |
| 5.5 | −17 | −87 |
| 5.8 | −15 | −93 |

## 7 RF Link Estimates

Estimates are given at the tested center frequencies for **50 Ω and room temperature**. Separate-port operation transmits through TRX and receives through RX. Shared-port TDD adds one more switch to the receive path.

### 7.1 Link Model and Component Data

| Stage | Model inputs and conditions |
| --- | ---: |
| RX LNA | GALI-39+ typical gain, noise figure (NF), and OIP3 versus frequency at 35 mA and 25 °C. |
| TX PA | LHA-83W+ typical gain, output P1dB, and OIP3 versus frequency at 8.50 V, 97 mA, and 25 °C. |
| RF switches and passive transitions | Use the F2932 frequency-dependent insertion loss, 0.79 dB at 2 GHz, using the 5 V typical data to approximate the board's 3.3 V condition. Allow 0.30 dB each before and after the RX LNA and 0.30 dB beyond the TX switch. |
| Matching and ADRV9026 | Use main RX NF, P_HIGH, and wideband difference-product IIP3 at zero RX attenuation from Rev. C Table 1. TX uses the full-scale output and in-band noise density from the same table. Board balun and matching are treated as equivalent to the characterization network, with matching loss counted once. |

Typical device values are linearly interpolated between published frequency points. ADRV9026 calculations at 5.8 GHz and 6.0 GHz use the nearest published typicals at 5.7 GHz. Test levels retain their original reference planes. For readings taken at the instrument before de-embedding, subtract the applicable cable loss from RX input and add it to TX output.

### 7.2 Receive and Transmit Estimates by Frequency

**Receive gain and digital high-level reference**

Separate-port RX equivalent gain and the −2 dBFS input reference use the gain setting and reference plane of the original single-tone test.

**Converting RX input power to digital level**

At the same center frequency, RX port, gain setting, and digital scaling, use a measured single-tone input power $P_\mathrm{ref}$ (dBm) and its digital fundamental level $L_\mathrm{ref}$ (dBFS) as the reference. Within the linear region of the receive chain, a 1 dB change in input power changes the digital fundamental level by about 1 dB. For input power $P_\mathrm{in}$, estimate the digital fundamental level $L_\mathrm{out}$ as follows.

$$
L_\mathrm{out}\approx L_\mathrm{ref}+(P_\mathrm{in}-P_\mathrm{ref})
$$

At **3.5 GHz**, an input of **−27 dBm** at the original test reference plane gave a digital fundamental level of **−6.19 dBFS**. With the same settings, **−30 dBm** corresponds to about **−9.19 dBFS**, and reaching **−2 dBFS** requires about **−22.81 dBm**. Use the reference data for the corresponding center frequency.

![Nominal front-end gain, equivalent gain, and RX input for −2 dBFS.](assets/rf-link-rx-gain-en.png)

*Figure 11. Nominal front-end gain, equivalent gain, and RX input for −2 dBFS.*

| Center (GHz) | Nominal front-end gain (dB) | Equivalent gain (dB) | Input for −2 dBFS (dBm) |
| --- | ---: | ---: | ---: |
| 0.5 | 21.6 | 14.3 | −26.4 |
| 1 | 20.6 | 12.5 | −25.0 |
| 1.5 | 19.5 | 11.9 | −24.5 |
| 2 | 18.5 | 11.8 | −24.3 |
| 2.5 | 17.5 | 11.3 | −23.3 |
| 3 | 16.7 | 11.3 | −22.9 |
| 3.5 | 16.0 | 11.6 | −22.8 |
| 4 | 15.4 | 11.4 | −22.6 |
| 4.5 | 14.9 | 10.6 | −22.3 |
| 5 | 14.7 | 8.0 | −19.8 |
| 5.5 | 14.5 | 6.0 | −17.3 |
| 5.8 | 14.5 | 5.3 | −16.4 |

**Receive noise and third-order linearity**

Receive noise is estimated for the separate RX path at 290 K. Paired values show the nominal case followed by the case with added RF loss after the LNA. The 400 MHz estimates use the center-frequency noise figure.

![Estimated receive noise, third-order linearity, and additional shared-port TDD loss. Solid and dashed noise curves show the nominal and added RF loss cases.](assets/rf-link-rx-noise-en.png)

*Figure 12. Estimated receive noise, third-order linearity, and additional shared-port TDD loss. Solid and dashed noise curves show the nominal and added RF loss cases.*

| Center (GHz) | RX NF (dB) | 20 MHz input-referred noise (dBm) | 100 MHz input-referred noise (dBm) | 400 MHz input-referred noise (dBm) | Nominal RX IIP3 (dBm) | Additional shared-port TDD loss (dB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 | 3.5 / 4.3 | −97.5 / −96.7 | −90.5 / −89.7 | −84.5 / −83.7 | −7.4 | 0.70 |
| 1 | 3.5 / 4.5 | −97.5 / −96.5 | −90.5 / −89.5 | −84.5 / −83.5 | −5.6 | 0.73 |
| 1.5 | 3.7 / 4.9 | −97.3 / −96.1 | −90.3 / −89.1 | −84.2 / −83.1 | −3.8 | 0.76 |
| 2 | 3.8 / 5.0 | −97.2 / −96.0 | −90.2 / −89.0 | −84.2 / −83.0 | −2.1 | 0.79 |
| 2.5 | 4.0 / 5.3 | −97.0 / −95.7 | −90.0 / −88.7 | −84.0 / −82.7 | −1.2 | 0.80 |
| 3 | 4.1 / 5.4 | −96.8 / −95.6 | −89.9 / −88.6 | −83.8 / −82.6 | −0.4 | 0.82 |
| 3.5 | 4.5 / 5.6 | −96.5 / −95.4 | −89.5 / −88.4 | −83.5 / −82.4 | 0.3 | 0.88 |
| 4 | 4.8 / 5.9 | −96.2 / −95.1 | −89.2 / −88.1 | −83.2 / −82.1 | 0.9 | 0.93 |
| 4.5 | 4.9 / 6.3 | −96.1 / −94.7 | −89.1 / −87.7 | −83.1 / −81.7 | 1.3 | 0.96 |
| 5 | 5.2 / 7.9 | −95.8 / −93.1 | −88.8 / −86.1 | −82.8 / −80.1 | 1.7 | 1.00 |
| 5.5 | 5.4 / 9.6 | −95.6 / −91.3 | −88.6 / −84.4 | −82.6 / −78.3 | 2.2 | 1.03 |
| 5.8 | 5.6 / 10.4 | −95.4 / −90.6 | −88.4 / −83.6 | −82.4 / −77.6 | 2.2 | 1.05 |

**TX tone and final-stage estimates**

Measured tone levels are from Section 6.1 at 0 dB TX attenuation and retain the original reference plane. The noise column gives the estimated ADRV9026 contribution at TRX.

![Measured TX single-tone level and estimated gain, noise contribution, and final-stage linearity.](assets/rf-link-tx-budget-en.png)

*Figure 13. Measured TX single-tone level and estimated gain, noise contribution, and final-stage linearity.*

| Center (GHz) | Measured tone (dBm) | Referenced gain (dB) | Nominal final-stage gain (dB) | TX noise contribution (dBm/Hz) | Final-stage P1dB (dBm) | Final-stage OIP3 (dBm) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 | 13.61 | 6.8 | 15.6 | −132.1 | 22.7 | 34.6 |
| 1 | 9.65 | 3.0 | 15.5 | −132.3 | 22.4 | 34.9 |
| 1.5 | 12.13 | 5.5 | 15.4 | −132.5 | 21.9 | 33.7 |
| 2 | 13.03 | 6.5 | 15.2 | −132.7 | 21.4 | 33.8 |
| 2.5 | 13.24 | 6.9 | 15.2 | −132.9 | 20.9 | 33.0 |
| 3 | 13.05 | 6.7 | 15.2 | −133.0 | 20.8 | 33.2 |
| 3.5 | 10.53 | 4.2 | 15.1 | −133.0 | 21.1 | 32.8 |
| 4 | 12.68 | 6.3 | 15.1 | −133.1 | 21.2 | 32.8 |
| 4.5 | 12.72 | 6.5 | 15.0 | −133.3 | 21.7 | 33.9 |
| 5 | 12.49 | 6.3 | 14.9 | −133.4 | 21.6 | 33.9 |
| 5.5 | 10.36 | 4.0 | 14.9 | −133.3 | 20.9 | 34.8 |
| 6 | 12.40 | 6.0 | 14.8 | −133.3 | 20.3 | 34.5 |
