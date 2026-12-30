# YunSDR Y390 Product Guide

V1.4 · [All products](../../README.md) · [中文](Y390_Product_Description_CN.md) · [English PDF](Y390_Product_Description_EN.pdf) · [Watch on YouTube (English, 02:42)](https://www.youtube.com/watch?v=QI48Z5fxQB8) · [RF measurements (CSV)](Y390_RF_Rev13.csv)

## 01 Dual-channel software-defined radio

The Y390 lets radio engineers capture two channels of I/Q data on the device or stream them to a host through an FX125 card. Start with a known signal, inspect its spectrum and save timestamped samples for replay or offline analysis.

![Fig. 1   Y390 unit with the RF panel facing right.](assets/hero.png)

*Fig. 1   Y390 unit with the RF panel facing right.*

**75 MHz to 6 GHz** tuning range · **200 MHz** signal bandwidth · **2 TX and 2 RX** · **2 observation inputs**

### In this guide

- [Specifications](#02-specifications-and-sample-rates) · [Architecture](#03-rf-and-digital-architecture) · [Clock and GPS](#04-reference-clocks-and-gps-timing) · [Enclosure](#05-enclosure-and-installation)
- [Wiring and installation](#06-panels-and-host-connections) · [YunSDR Studio](#07-yunsdr-studio-for-rf-testing) · [Capture and replay](#08-from-capture-to-replay)
- [TX EVM](#09-5g-nr-modulation-quality) · [Power and flatness](#10-transmit-power-and-flatness) · [RX dynamic range](#11-receiver-input-and-dynamic-range) · [Phase noise](#12-phase-noise-and-receive-spectrum)
- [Kit and resources](#13-package-contents-and-resources)
- **[Application Examples](#14-application-examples)** · [Airborne surveys](#airborne-spectrum-and-coverage-surveys) · [Multi-site TDOA](#multi-site-tdoa-geolocation)

## 02 Specifications and sample rates

Both transmitters share a local oscillator, as do both receivers. For an antenna comparison, tune the receive pair to one center frequency, adjust the gains and compare the same time window on both channels.

| Item | Published configuration and conditions |
| --- | --- |
| RF paths | ADRV9009 with 2 TX, 2 RX and 2 ORX inputs. TX and RX tune from 75 MHz to 6 GHz. Signal bandwidth is 200 MHz. |
| Processing | AMD Zynq-7100 (XC7Z100) with dual Arm Cortex-A9 cores at 800 MHz. |
| TX settings | 0–41.95 dB attenuation in 0.05 dB steps. Starts at maximum attenuation with a 5.5 GHz TX center frequency. |
| RX settings | 0–30 dB gain in 0.5 dB steps. Starts at minimum gain. |
| RF performance | Published maximum TX power is 20 dBm. TX EVM is specified below 1.5% for a 100 MHz signal. See sample data on sections 9–12. |
| Data ports | 40G QSFP+, 10G SFP+ and Gigabit Ethernet (RJ45). The FX125 host card uses PCIe Gen3 ×8. |
| Control and I/O | USB 2.0 OTG, USB serial / JTAG, microSD and FPGA GPIO. |
| Timing | Onboard GPS, reference input and output, trigger input and output. Connector placement varies by unit. |

### 16 complex I/Q sample rates

The base rate and power-on default are both 245.76 MS/s. Each column pairs a supported divider with the resulting rate.

| ÷ | 1 | 2 | 3 | 4 | 5 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MS/s | 245.76 | 122.88 | 81.92 | 61.44 | 49.152 | 40.96 | 30.72 | 24.576 |
| ÷ | 12 | 16 | 20 | 24 | 32 | 40 | 64 | 128 |
| MS/s | 20.48 | 15.36 | 12.288 | 10.24 | 7.68 | 6.144 | 3.84 | 1.92 |

> Usable bandwidth depends on filtering and sampling settings. Sustained streaming also depends on channel count, drivers and host performance.

[Y390 specifications](https://www.yunsdr.com/resource-center/Y390/specification) · [ADRV9009](https://www.analog.com/en/products/adrv9009.html)

## 03 RF and digital architecture

The transceiver translates signals between RF and baseband. Programmable logic moves samples while the Arm cores manage configuration and local applications. In host mode, the FX125 bridges the data link to PCIe.

![Fig. 2   Y390 system architecture. Arrows show signal direction. Ports are grouped by function.](assets/system-en.png)

*Fig. 2   Y390 system architecture. Arrows show signal direction. Ports are grouped by function.*

### Transmit, receive and observation paths

TX samples pass over JESD204B to the ADRV9009 and leave through TX1 and TX2. RX1 and RX2 take signals from antennas or a generator. ORX1 and ORX2 accept suitably coupled and attenuated feedback for transmitter characterization.

For an external amplifier test, compare the amplitude and spectrum of the original waveform with the feedback signal. Confirm firmware access to ORX and check coupling, attenuation and input limits first.

### Inside the host

The FX125 uses a Kintex UltraScale KU040 with QSFP+ and SFP+ ports. YunSDR Studio exchanges I/Q via the 40G link. USB serial provides console access.

### XC7Z100 processing and memory

The XC7Z100 processing system (PS) and programmable logic (PL) each have 1 GiB of DDR3. A dual-channel application can buffer samples in the PL while the PS manages capture tasks and device settings.

## 04 Reference clocks and GPS timing

The frequency reference sets the sampling cadence. A pulse per second (PPS) provides a time boundary. For multi-site capture, associate the first sample count of every block with the correct UTC second.

![Fig. 3   Rev. 1.3 timing functions. Blue shows clocks and green shows timing information.](assets/clock-en.png)

*Fig. 3   Rev. 1.3 timing functions. Blue shows clocks and green shows timing information.*

### Using an external reference

The clock network uses a 19.20 MHz oscillator, a 122.88 MHz VCXO and an LMK04828 to distribute clocks and SYSREF. Feed CLK IN at an integer multiple of 80 kHz and +3 to +7 dBm. Verify lock after switching references.

### Aligning capture times

Connect a GPS antenna, confirm lock, select GPS PPS and read UTC and the hardware timestamp. Use the same counting mode on all units. Split one test signal across the receivers to measure fixed delays before deployment.

> GPS lock alone does not establish phase coherence. Measure inter-unit time offsets, drift and phase stability separately.

[LMK04828](https://www.ti.com/product/LMK04828) · [GPS and PPS API](https://www.yunsdr.com/resource-center/Y390/c)

## 05 Enclosure and installation

The vented cover, fan and fins form the cooling path. Leave clearance for airflow and cable bends when fitting the unit in a rack or payload bay.

![Fig. 4   Exploded assembly view.](assets/exploded.png)

*Fig. 4   Exploded assembly view.*

### 01   Vented cover

Keep brackets and straps clear of the grille over the fan.

### 02   Cooling assembly

The fan draws air across the fins. Monitor airflow and temperature under sustained load.

### 03   Board and base

The base supports the PCB and connectors. Add strain relief to the RF cables.

### Integration data

| Item | Published specification |
| --- | --- |
| Dimensions | 151 W × 205 D × 46.8 H mm including 8.5 mm feet |
| Weight | 1.2 kg |
| Power | 12 V DC, 34 W unit consumption, 12 V / 5 A adapter |
| Operating temperature | −20 to +65 °C |

> For airborne use, include antennas, brackets, power conversion and recording hardware in the payload budget. Verify mounting points on the delivered unit.

## 06 Panels and host connections

![Fig. 5   PC cutaway. The 2 m 40G QSFP+ cable connects to the FX125. UART connects to a host USB port.](assets/wiring-en.png)

*Fig. 5   PC cutaway. The 2 m 40G QSFP+ cable connects to the FX125. UART connects to a host USB port.*

[View the FX125 installation rendering](assets/FX125-installed.png)

### Installing the FX125

![Align the PCIe key, press straight down and secure the bracket](assets/seat-en.png)

Shut down and unplug the PC. Match the notch to the key in the PCIe Gen3 ×8 slot. Press evenly on both ends, tighten the bracket screw and keep the fan clear. After startup, install the driver and check the FX125 and optical link.

Rear panel — 12 V DC and microSD boot card. Front RF ports, left to right — TX1, ORX1, RX1, RF_LO, RX2, ORX2 and TX2. Use RF_LO for an external LO, CLK for reference, TRIG for triggers and GPS for the GPS antenna.

> Check GPS and trigger labels on your unit. For loopback, size the external attenuator first. Start at maximum TX attenuation and minimum RX gain to avoid overload.

[System and driver setup](https://www.yunsdr.com/resource-center/Y390/quick-start)

## 07 YunSDR Studio for RF testing

[YunSDR Studio 0.16.24 walkthrough (Mandarin with English subtitles)](https://www.youtube.com/watch?v=WINtKmoUqNg)

YunSDR Studio is a Windows application for configuring the Y390, generating test waveforms and capturing two channels of I/Q. Use the same recording for spectrum analysis and demodulation.

![Fig. 6   YunSDR Studio 0.16 offline demo. The two spectra appear above the waveform and I/Q scatter plot.](assets/studio-rx.png)

*Fig. 6   YunSDR Studio 0.16 offline demo. The two spectra appear above the waveform and I/Q scatter plot.*

### 01　Set up the two channels

In Device Settings, connect through the FX125 host card and select the channels. Set the sample rate, local oscillator frequencies, bandwidth and gain. Apply the settings, read them back and check the port mapping.

### 02　Compare the two spectral peaks

In the example, a +3.75 MHz tone offset from a 3,500 MHz receive LO puts both peaks at 3,503.75 MHz. On the bench, split and attenuate a common test signal into RX1 and RX2, then compare peak frequency and level.

### 03　Save and reanalyze a capture

Preview a tone or OFDM waveform in Transmit. Save a block in Receive & Analyze. For a known modulated signal, select the matching demodulator to inspect the constellation, frequency offset and EVM.

> The screenshot shows simulated data and channel choices. When connected to a Y390, use the two main receive channels reported by the device.

## 08 From capture to replay

A short recording of a known tone tests channel mapping, tuning and file integrity together. Check that recording before raising the rate or enabling a second channel.

### 01　Record a short signal in IQXpert

Feed a generator into RX1 through an attenuator. Select the device in IQXpert, then set the center frequency and sample rate so the tone falls inside the passband and away from DC. Inspect the spectrum and waterfall, then set the output path and duration. The guide lists a five-second capture limit in evaluation mode.

### 02　Unpack and verify the timeline

Read unpacked samples as interleaved signed int16 I and Q. Check the channel ID, first-sample timestamp and GNSS fields across successive frames. For counters that reset each second, use UTC to resolve rollovers.

### 03　Check loopback in MATLAB

Configure the compiler and device library. Start with `yunsdr_tx_rxcyclic.m` for cyclic TX and synchronized RX through an attenuated loopback. Check peak frequency, level and phase with `check_rxdata_fft.m`. Keep the same cable and attenuation when comparing channels.

### Extension experiment with two antennas

Capture a common pilot on RX1 and RX2. Swap antennas and repeat. If the power difference reverses, investigate the antennas. A persistent offset suggests a difference between the receive chains.

### Sizing the recording path

| Rate per channel | One RX | Two RX | Two RX for 60 s |
| --- | --- | --- | --- |
| 30.72 MS/s | 122.88 MB/s | 245.76 MB/s | 14.75 GB |
| 122.88 MS/s | 491.52 MB/s | 983.04 MB/s | 58.98 GB |
| 245.76 MS/s | 983.04 MB/s | 1,966.08 MB/s | 117.96 GB |

> Estimates assume four bytes per complex sample and decimal units. Two TX channels require the same payload in the opposite direction. Benchmark sustained rates with framing and storage overhead included.

[IQXpert](https://www.yunsdr.com/resource-center/Y390/cj) · [MATLAB](https://www.yunsdr.com/resource-center/Y390/matlab) · [C / C++](https://www.yunsdr.com/resource-center/Y390/c)

## 09 5G NR modulation quality

MATLAB controlled both transmitters. Each output was measured separately with an N9020B analyzer after adjusting attenuation at each frequency. The Rev. 1.3 report lists RMS error vector magnitude (EVM) at 16 frequencies. Both channels measured 0.91% at 3.5 GHz.

![Fig. 7   Report Table 2. Lines join measured points. Some values overlap.](assets/evm.png)

*Fig. 7   Report Table 2. Lines join measured points. Some values overlap.*

![Fig. 8   TX1 at the 2 GHz setting. The analyzer shows a 2.001 GHz reference and 1.45% RMS EVM.](assets/nr.jpg)

*Fig. 8   TX1 at the 2 GHz setting. The analyzer shows a 2.001 GHz reference and 1.45% RMS EVM.*

| GHz | TX1 (%) | TX2 (%) |
| --- | --- | --- |
| 0.075 | 0.50 | 0.50 |
| 0.5 | 0.63 | 0.62 |
| 1 | 0.84 | 0.81 |
| 2 | 1.45 | 1.44 |
| 3.5 | 0.91 | 0.91 |
| 5.8 | 1.43 | 1.44 |
| 6 | 1.27 | 1.24 |

> A separate test note flags NR and flatness at 1.5 GHz. The data are retained for retest. The analyzer also requests noise-floor characterization. Sections 9–12 describe sample measurements only. They do not establish production limits.

## 10 Transmit power and flatness

The single-tone test varied TX attenuation while measuring output power. At 1 GHz the two channels delivered 21.28 and 21.61 dBm. At 6 GHz they delivered 17.07 and 16.69 dBm. Use power measured at the intended frequency and waveform for link budgeting.

![Fig. 9   Single-tone output from Table 4. Both channels use the listed attenuation settings.](assets/power.png)

*Fig. 9   Single-tone output from Table 4. Both channels use the listed attenuation settings.*

| GHz | TX1 (dBm) | TX2 (dBm) | ATT (dB) |
| --- | --- | --- | --- |
| 0.075 | 17.26 | 17.42 | 5 |
| 0.5 | 21.35 | 21.43 | 2 |
| 1 | 21.28 | 21.61 | 2 |
| 2 | 20.10 | 20.39 | 1 |
| 3.5 | 19.21 | 19.50 | 0 |
| 4.5 | 21.17 | 21.09 | 0 |
| 6 | 17.07 | 16.69 | 0 |

![Fig. 10   Wideband test at the 1 GHz setting with a 200 MHz analyzer span.](assets/flat.jpg)

*Fig. 10   Wideband test at the 1 GHz setting with a 200 MHz analyzer span.*

### Wideband ripple

Table 8 gives ±0.5 dB at 1 and 3.5 GHz and ±1.5 dB at 3 and 4 GHz. Allow extra backoff for waveforms with a high peak-to-average ratio.

> The catalog labels the curve P1dB. These are reported output readings. Compression fits were not independently verified. Values above the 20 dBm rating are sample observations.

## 11 Receiver input and dynamic range

Vary the generator level to find the input at which the response departs from linearity by 1 dB. Reduce the level until the tone sits 5 dB above noise. The difference between these two input levels defines dynamic range in this test.

![Fig. 11   Receiver input levels from Tables 14 and 15.](assets/rx.png)

*Fig. 11   Receiver input levels from Tables 14 and 15.*

| GHz | Input P1dB (dBm) | Small signal (dBm) | Range (dB) |
| --- | --- | --- | --- |
| 0.075 | -33.46 | -102.46 | 69 |
| 0.2 | -32.30 | -115.30 | 83 |
| 0.5 | -31.87 | -112.87 | 81 |
| 1 | -32.25 | -115.25 | 83 |
| 2 | -32.18 | -118.18 | 86 |
| 3 | -30.57 | -117.57 | 87 |
| 3.5 | -30.39 | -117.39 | 87 |
| 4.5 | -26.88 | -114.88 | 88 |
| 5.5 | -23.35 | -116.35 | 93 |
| 6 | -17.95 | -105.95 | 88 |

### Reading the 5.5 GHz result

At 5.5 GHz, the difference between −23.35 and −116.35 dBm is 93 dB, the largest span in Table 16. Separate flatness tests with tones at ±10, ±40 and ±90 MHz offsets gave ±0.5 dB at 3.5 GHz and ±1 dB at 5.5 GHz.

> The report lacks the noise bandwidth and demodulation conditions needed for a BER sensitivity claim. Input P1dB does not specify the safe input limit.

## 12 Phase noise and receive spectrum

Phase noise depends on both carrier frequency and offset. At the 2 GHz setting, Table 6 gives −97.33 dBc/Hz at 10 kHz offset and −131.53 dBc/Hz at 1 MHz offset.

![Fig. 12   TX phase noise at five offsets. Units follow the instrument display.](assets/phase.png)

*Fig. 12   TX phase noise at five offsets. Units follow the instrument display.*

![Fig. 13   Phase noise display. Table 6 matches Trace 2 at this setting.](assets/noise.jpg)

*Fig. 13   Phase noise display. Table 6 matches Trace 2 at this setting.*

![Fig. 14   Receive spectrum with a baseband tone near 4 MHz.](assets/rx.jpg)

*Fig. 14   Receive spectrum with a baseband tone near 4 MHz.*

### Receive tone analysis

The receiver test used a 4 MHz baseband tone and a gain code of 60. At the 2 GHz setting, SNR was 44.3 dB, spurious-free dynamic range was 58.7 dB and total harmonic distortion was −78.6 dB.

> Source material includes the Y390 Rev. 1.3 test report dated 26 June 2023 and its supporting captures. Some screens date from 2022. Use of one common unit is unconfirmed. Blank fields in the [CSV data](Y390_RF_Rev13.csv) indicate unreported values.

## 13 Package contents and resources

![Fig. 15   Manufacturer kit photo. Match items by name.](assets/kit.jpg)

*Fig. 15   Manufacturer kit photo. Match items by name.*

### Host-mode kit

The published kit pairs the Y390 with an FX125 and a 40G cable. Provide a PC with a compatible PCIe slot. The supplied antennas cover 1427–5925 MHz. Choose an appropriate antenna outside this range.

Confirm the GPS antenna, RF attenuators and host PC separately. They are absent from the published list.

| Item | Specification or model | Qty |
| --- | --- | --- |
| Software-defined radio | Y390 | 1 |
| Omnidirectional test antenna | ANT-1427-5925MHZ | 4 |
| PCIe interface card | FX125 | 1 |
| Integrated optical cable | 40G / 2 m | 1 |
| microSD card | 32 GB | 1 |
| USB data cable | USB 3.0 / Type-C | 1 |
| Ethernet transceiver | SFP-RJ45 | 1 |
| Ethernet cable | ETH-Cable | 1 |
| Power adapter | 12 V / 5 A | 1 |
| SMA cable | SMA–SMA | 2 |

### Online resources

[libyunsdr SDK overview (English with English and Chinese subtitles)](https://www.youtube.com/watch?v=L3sH3_99jZ8)

[Specifications](https://www.yunsdr.com/resource-center/Y390/specification) · [Quick start](https://www.yunsdr.com/resource-center/Y390/quick-start) · [C API](https://www.yunsdr.com/resource-center/Y390/c) · [MATLAB](https://www.yunsdr.com/resource-center/Y390/matlab) · [IQXpert](https://www.yunsdr.com/resource-center/Y390/cj)
## 14 Application Examples

### Airborne spectrum and coverage surveys

How does received power change with altitude? In an authorized test area, a UAV can carry a Y390 receiver or a Y390 test transmitter. The latter lets several ground stations compare links along the same flight path.

![Fig. 16   Two alternative air-to-ground test configurations.](assets/air-en.png)

*Fig. 16   Two alternative air-to-ground test configurations.*

#### A　Map spectrum occupancy from the air

Connect the airborne antenna to RX1. A second antenna can sample another polarization. Keep gain, rate and analysis bandwidth fixed. Log I/Q, time and position, merge altitude from the flight controller and compute spectra and occupancy above a fixed threshold per flight segment. Save short I/Q captures around peaks for review.

#### B　Compare coverage with an airborne source

Transmit a known sequence at an authorized frequency. Ground receivers log correlation peaks and power. Match observations to flight position and attitude by time. Keep power and antenna orientation consistent on repeat passes to separate attitude effects from propagation loss.

[AERPAW Dataset 12 · 3.3 GHz](https://aerpaw.org/dataset/uav-based-signal-data-collected-at-varying-altitudes-and-sampling-rates-for-wireless-communication-studies/)

### Multi-site TDOA geolocation

Place Y390 receivers at three or more surveyed sites. Use PPS and UTC from the onboard GPS to time-tag samples of a common test signal. Forward overlapping I/Q windows to central software for time difference of arrival (TDOA) estimation.

![Fig. 17   Three-site 2D concept. Dashed lines mark arrivals on illustrative waveforms.](assets/tdoa-en.png)

*Fig. 17   Three-site 2D concept. Dashed lines mark arrivals on illustrative waveforms.*

#### From timing calibration to range differences

Cross-correlate B and C separately against A. Subtract calibrated channel delays and multiply each time difference by propagation speed. Solve the resulting hyperbolic constraints using the site coordinates. Inspect peak quality and residuals. Geometry, multipath and bandwidth affect accuracy.

![Fig. 18   Circular-array AOA application shown for map and station display only.](assets/aoa.png)

*Fig. 18   Circular-array AOA application shown for map and station display only.*

#### Map display and estimation

The dashed bearings in this screenshot come from angle of arrival (AOA). A TDOA application can reuse site and target markers and display delay constraints and residuals instead. A separate solver is required.

> The illustration implies no Y390 accuracy rating or bundled solver. Verify timing, coordinates and fixed delays before acquisition.

[ITU-R SM.2211-2](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-SM.2211-2-2018-PDF-E.pdf) · [GPS / PPS API](https://www.yunsdr.com/resource-center/Y390/c)
