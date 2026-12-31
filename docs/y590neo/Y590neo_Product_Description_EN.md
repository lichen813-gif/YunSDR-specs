# YunSDR Y590neo Product Guide

V1.5 · [PDF](Y590neo_Product_Description_EN.pdf) · [Watch on YouTube (English, 02:52)](https://www.youtube.com/watch?v=AyVa6SzmXEU) · [RF measurements CSV](Y590neo_RF.csv) · [中文](Y590neo_Product_Description_CN.md)

## 01 Four-channel software-defined radio

The Y590neo integrates a four-channel RF front end with separate TX and RX ports for FDD and shared antennas for TDD. Compare four antenna spectra simultaneously and use four observation inputs for coupled, attenuated amplifier feedback.

Each channel supports 200 MHz of signal bandwidth. Process data on the Zynq or stream I/Q to a host over a 40G link via the FX125. Onboard GPS supplies time and a 1 PPS signal to align captures across sites.

![Fig. 1   Y590neo render based on the REV23 enclosure. Finish and connectors are illustrative.](assets/hero.png)

*Fig. 1   Y590neo render based on the REV23 enclosure. Finish and connectors are illustrative.*

- **75 MHz – 6 GHz** · RF tuning range
- **200 MHz** · Signal bandwidth
- **4 TX  +  4 RX** · Plus 4 observation inputs

### In this guide

- [Specifications and sample rates](#02-specifications-and-sample-rates)
- [RF and digital architecture](#03-rf-and-digital-architecture)
- [Reference clocks and GPS timing](#04-reference-clocks-and-gps-timing)
- [Front and rear panel connections](#05-front-and-rear-panel-connections)
- [Host wiring and FX125 installation](#06-host-wiring-and-fx125-installation)
- [YunSDR Studio waveforms and demodulation](#07-yunsdr-studio-waveforms-and-demodulation)
- [Studio sensing, video and interference rejection](#08-studio-sensing-video-and-interference-rejection)
- [Software development guide](#09-software-development-guide)
- [Recording and replaying I/Q data](#10-recording-and-replaying-iq-data)
- [5G NR transmit modulation quality](#11-5g-nr-transmit-modulation-quality)
- [TX power and in-band flatness](#12-tx-power-and-in-band-flatness)
- [RX input levels and dynamic range](#13-rx-input-levels-and-dynamic-range)
- [Phase noise and receive spectrum](#14-phase-noise-and-receive-spectrum)
- [Package contents and resources](#15-package-contents-and-resources)
- **[Application Examples](#16-application-examples)**
  - [Airborne spectrum monitoring and coverage mapping](#airborne-spectrum-monitoring-and-coverage-mapping)
  - [Multisite TDOA localization](#multisite-tdoa-localization)
  - [Four-channel arrays and multisite AOA](#four-channel-arrays-and-multisite-aoa)
  - [Four-path cabled loopback and channel checks](#four-path-cabled-loopback-and-channel-checks)

## 02 Specifications and sample rates

An ADRV9026 transceiver works with a Zynq-7100 processing platform. Each pair of transmit channels shares a local oscillator. The same grouping applies on receive. Plan center frequencies by LO pair before running a multiband experiment.

| Item | Published configuration and conditions |
| --- | --- |
| RF channels | 4 TX, 4 RX and 4 ORX. Tuning range of 75 MHz to 6 GHz. TX defaults to 5.5 GHz. |
| Signal bandwidth | 200 MHz per channel. |
| Transmit | Built-in PA. Attenuation from 0 to 41.95 dB in nominal 0.25 dB steps. Starts at maximum attenuation. |
| Receive | Gain from 0 to 30 dB in 0.5 dB steps. Starts at minimum gain. |
| RF ratings | Rated maximum TX power of 15 dBm. TX EVM below 1.5% for a 100 MHz signal. |
| Processor | XC7Z100 with dual-core Arm Cortex-A9 at 800 MHz. |
| Interfaces | 40G link (FX125 with KU040 FPGA), 10G SFP+, Gigabit Ethernet, USB serial and JTAG, GPIO and microSD. |
| Synchronization | Onboard GPS, reference input and output, external LO input. Confirm the LO connection for your configuration. |
| Physical | 240 × 283 × 58.5 mm (W × D × H), including 8.5 mm feet. 3.0 kg. 12 V DC, 45 W. Operating temperature from −20 to 65 °C. |

### 16 complex I/Q sample rates

The base rate and startup default are both 245.76 MS/s. Each divisor below selects a per-channel sample rate.

| ÷ | 1 | 2 | 3 | 4 | 5 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MS/s | 245.76 | 122.88 | 81.92 | 61.44 | 49.152 | 40.96 | 30.72 | 24.576 |
| ÷ | 12 | 16 | 20 | 24 | 32 | 40 | 64 | 128 |
| MS/s | 20.48 | 15.36 | 12.288 | 10.24 | 7.68 | 6.144 | 3.84 | 1.92 |

> The selected rate determines sample count. Filters also limit usable bandwidth. Sustained throughput depends on the active channels, driver and host.

[Y590neo specifications](https://www.yunsdr.com/resource-center/Y590neo/specification)

## 03 RF and digital architecture

One module conditions four TX/RX pairs. A matching network and two gain stages drive each TX output. On receive, a switch selects the input before low-noise amplification and matching into the ADRV9026.

![Fig. 2   Orange marks TX, green marks RX and dashed green marks the TDD receive path.](assets/system-en.png)

*Fig. 2   Orange marks TX, green marks RX and dashed green marks the TDD receive path.*

### Port selection and observation inputs

| Mode | Module logic levels | RF path |
| --- | --- | --- |
| FDD | FDD_TDD = 1 | Separate TX and RX antennas. |
| TDD transmit | FDD_TDD = 0, TRX_SW = 1 | TX drives the antenna. RX is off. |
| TDD receive | FDD_TDD = 0, TRX_SW = 0 | Both switches route the shared TX port to the receive amplifier. |

T/RX denotes the TX port. SPDT marks a switch and GB a gain block. ORX1–ORX4 connect separately to the transceiver for external PA feedback. The Zynq exchanges I/Q over JESD204 and controls the RF switches.

> Firmware determines how the radio selects modes and times the switches.

## 04 Reference clocks and GPS timing

Two timing references matter in a distributed capture. The sample clock sets the interval between samples. GPS supplies a pulse per second and time information. Associate the same second with each local sample counter to compare recording windows.

![Fig. 3   Frequency distribution above the divider and sample timing below it.](assets/clock-en.png)

*Fig. 3   Frequency distribution above the divider and sample timing below it.*

### Choosing the frequency reference

The LMK04828 connects to a 30.72 MHz onboard reference and a 122.88 MHz VCXO. It distributes clocks and SYSREF to the ADRV9026 and FPGA. For an external reference, drive CLK_IN at an integer multiple of 80 kHz with 3 to 7 dBm at the input.

### From a GPS pulse to a sample timestamp

Connect a GPS antenna, check the fix and select the onboard GPS 1 PPS. Log the time of day, first-sample count and sample rate together. Repeat a common-signal timing check after a power cycle or a reference change.

> After a GPS fix, verify that the capture logic detects 1 PPS. Subsample delay measurements require path calibration. Array bearings also require phase calibration.

## 05 Front and rear panel connections

![Fig. 4   REV23 front panel render. Read the markings above each port.](assets/front.png)

*Fig. 4   REV23 front panel render. Read the markings above each port.*

| Position | Labels and function |
| --- | --- |
| Upper left | ORX4, ORX3, ORX1, ORX2 for observation signals. |
| Upper middle | CLK_IN and CLK_OUT for the frequency reference. TRIG and PPS carry timing signals. GPS connects to the timing antenna. |
| Lower RF row | TX4, RX4, RX3, TX3, TX2, RX2, RX1, TX1. Use TX for transmit paths and RX for receive paths. |
| Right | D1–D4 indicators, GPIO connector and power switch. |

![Fig. 5   REV23 rear panel render. Use the wider of the two optical ports for the FX125.](assets/back.png)

*Fig. 5   REV23 rear panel render. Use the wider of the two optical ports for the FX125.*

| Label | Connection |
| --- | --- |
| SFP+ / QSFP28 | SFP+ carries the 10G link. Use the supplied 40G active optical cable between the port marked QSFP28 and the FX125. |
| microSD / LAN | Install the supplied microSD card. RJ45 provides Gigabit Ethernet. |
| UART | Connect a USB Type-C data cable to the host for serial access and JTAG. |
| DC12V | Connect the 12 V adapter using the supplied power lead. |

> Adjacent TX and RX pairs change order across the panel. Label both ends of each cable with its TX or RX channel number.

## 06 Host wiring and FX125 installation

Host mode transports I/Q through the FX125. Power down and disconnect the PC before fitting the card in a slot wired for PCIe Gen3 ×8. Connect the 40G cable, then the debug cable and power supply.

![Fig. 6   Host connection diagram. Blue shows the 40G data link and dashed purple shows USB debug.](assets/wiring-en.png)

*Fig. 6   Host connection diagram. Blue shows the 40G data link and dashed purple shows USB debug.*

![Fig. 7   Align the edge connector, seat the card and fasten the bracket.](assets/seat-en.png)

*Fig. 7   Align the edge connector, seat the card and fasten the bracket.*

### First connection checks

Check the microSD card and power lead. After startup, verify that the host detects the FX125. Open the radio and check the spectrum and sample count on one receiver. Add a GPS antenna for satellite timing.

> The diagram shows FDD wiring. For cabled loopback, calculate the input level and fit a suitable fixed attenuator to protect the receiver.

[Quick start and drivers](https://www.yunsdr.com/resource-center/Y590neo/quick-start)

## 07 YunSDR Studio waveforms and demodulation

Generate or import I/Q samples and transmit once or in a loop. Compare spectra, inspect constellations and decode frames across channels. Save captures for offline analysis.

![Fig. 8   Offline tone test. A 3,500 MHz LO and a +3.75 MHz offset place both peaks at 3,503.75 MHz.](assets/studio-rx.png)

*Fig. 8   Offline tone test. A 3,500 MHz LO and a +3.75 MHz offset place both peaks at 3,503.75 MHz.*

| Signal | Transmit waveform or input | Receive analysis |
| --- | --- | --- |
| Tone and I/Q | Tone, raw INT16 I/Q, Studio I/Q or MATLAB v7 I/Q | Compare peak frequencies and levels, inspect I/Q plots and replay captures. |
| Custom OFDM | BPSK, QPSK or 16/64/256-QAM with MIMO support | View each stream’s constellation, error vector magnitude (EVM) and channel state information (CSI). |
| Wi-Fi | 802.11a, 802.11n HT20 and 802.11ac VHT80 | Estimate frequency offset, inspect each stream’s EVM and check frame CRCs. |
| LTE RMC | FDD reference channels at 1.4, 3, 5, 10 or 20 MHz | Synchronize subframes and check payload CRCs using a known schedule. |
| 5G NR | TM3.1 test model and DL-SCH/PDSCH downlink | Check BER and EVM for known bits and block CRCs for known allocations. |
| OFDM-ISAC | SISO, 2×2 Alamouti STBC or spatial multiplexing | Check payloads and frame CRCs. Extract CSI across frames for sensing. |

> The table lists Studio functions. Connect the FX125 as shown on page 6. Apply and read back sample rate, LO and gain in Device Settings. For unsupported rates, analyze a matching I/Q recording offline.

## 08 Studio sensing, video and interference rejection

Studio Lab uses OFDM-ISAC frames in two modes. Sensing estimates the channel from pilots to track moving targets. Video mode recovers the picture from the frame payload.

![Fig. 9   Offline sensing with 64 frames of simulated echoes. The bright peak marks the simulated target.](assets/studio-sensing.png)

*Fig. 9   Offline sensing with 64 frames of simulated echoes. The bright peak marks the simulated target.*

### OFDM-ISAC sensing

Choose frequency-multiplexed pilots or front-loaded DM-RS. Studio coherently integrates CSI across frames to form a range–Doppler map. CFAR detection lists each candidate’s range and radial velocity. A calibrated array also supports angle-of-arrival estimation.

![Fig. 10   Two-channel RF loopback on a Y790. The top row shows the decoded video and constellation.](assets/studio-video.png)

*Fig. 10   Two-channel RF loopback on a Y790. The top row shows the decoded video and constellation.*

### Live H.264 video

Stream live or recorded video over a 2×2 STBC link in simulation, on one radio in RF loopback or between two radios. View the recovered picture, constellation and channel response together. Compare EVM and packet loss with visible freezes.

### Video reception under interference

Use four synchronized Y590neo inputs for one video stream. Studio supports RF loopback, two radios, simulation and I/Q replay. Model Gaussian noise or up to two co-channel interferers in software and compare all three methods on the same recording.

| Receiver | What to compare |
| --- | --- |
| Single antenna | Decode one channel to establish baseline frame rate, packet loss and physical-layer CRC results. |
| Beamforming | Steer the four-channel beam toward the signal. Compare the main lobe with the MUSIC spectrum. |
| Adaptive nulling | LCMV places nulls in resolved interference directions. Compare constellation spread, CRC pass rate and video continuity. |

[YunSDR Studio software overview](../yunsdr-studio/YunSDR_Studio_Overview_EN.md)

## 09 Software development guide

Start with a known tone to verify channel mapping and timestamps. Install a host driver and SDK compatible with the FX125, operating system and radio firmware. Choose a development path below.

### C / C++   Multichannel streaming

Run yunsdr_ss_txrx_multiport on Windows or Linux. Start with one channel and expand the mask. Use yunsdr_read_samples_multiport for data and first-sample timestamps, and yunsdr_write_samples_multiport to transmit.

### MATLAB   Waveforms and phase calibration

Start with yunsdr_tx_rxcyclic.m and replace the baseband sequence. Apply a common signal, measure relative amplitude and phase, then repeat after compensation to check residual phase error.

### Python   Automated sweeps

Use yunsdr_tx_rxcyclic.py in Python 3.11. Sweep LO or gain, saving the actual settings, timestamp and samples at each step. Compare channel responses with one analysis script.

### GNU Radio   Flowgraph development

Install the PCIe driver, libyunsdr and gr-yunsdr on Linux. Open file_sink_yunsdr_ss.grc in GNU Radio Companion. Add a spectrum display and check the peak and file length before adding filters or demodulation.

### FPGA and Arm   Onboard processing

With a matching Vivado project, retain the clock, RF interface and transport logic. Add power estimation or channel filters in the FPGA. Set parameters from Arm and check outputs against a host reference.

> The links below open Y590neo guides. Check the supplied SDK and FPGA package for the matching examples and project versions.

[C / C++](https://www.yunsdr.com/resource-center/Y590neo/c) · [MATLAB](https://www.yunsdr.com/resource-center/Y590neo/matlab) · [Python](https://www.yunsdr.com/resource-center/Y590neo/python1) · [GNU Radio](https://www.yunsdr.com/resource-center/Y590neo/gnuradio) · [IQXpert](https://www.yunsdr.com/resource-center/Y590neo/cj)

## 10 Recording and replaying I/Q data

Start with a known signal. In IQXpert, select the receiver and set frequency, gain and sample rate. Check that the signal falls inside the passband, then use the waterfall to identify intermittent transmissions.

![Fig. 11   Spectrum and waterfall in IQXpert.](assets/iq.png)

*Fig. 11   Spectrum and waterfall in IQXpert.*

### Keep the timing metadata

Choose a directory and duration. After recording, read the buffer status. Parse each 64-byte header for channel ID, length and timestamp before reading the I/Q payload.

### Sizing the recording path

With 16 bits each for I and Q, multiply sample rate by channel count and four bytes. The table estimates storage for a ten-second recording on four receivers.

| MS/s per channel | Four RX, MB/s | GB in 10 s |
| --- | --- | --- |
| 15.36 | 245.76 | 2.458 |
| 61.44 | 983.04 | 9.830 |
| 245.76 | 3,932.16 | 39.322 |

Allow extra space for headers and filesystem overhead. Increase the channel count and rate in steps, checking timestamps and overflow counters. For replay, match the recorded rate and verify channel mapping and TX attenuation.

> The IQXpert guide limits evaluation recordings to 5 s. The 10 s example is a capacity estimate. Verify licensing and sustained disk speed for longer runs.

[IQXpert](https://www.yunsdr.com/resource-center/Y590neo/cj) · [C API](https://www.yunsdr.com/resource-center/Y590neo/c) · [MATLAB](https://www.yunsdr.com/resource-center/Y590neo/matlab)

## 11 5G NR transmit modulation quality

MATLAB controlled four transmitters. Each output was measured separately on an N9020B analyzer at 12 frequencies from 0.5 to 6 GHz. The 48 RMS EVM readings ranged from 0.69% to 1.44%. The highest reading was on TX3 at 5 GHz.

![Fig. 12   Four-channel 5G NR EVM from test report Table 2.](assets/evm.png)

*Fig. 12   Four-channel 5G NR EVM from test report Table 2.*

![Fig. 13   TX1 analyzer capture at a 2.001 GHz carrier reference.](assets/nr.jpg)

*Fig. 13   TX1 analyzer capture at a 2.001 GHz carrier reference.*

### Reading the analyzer

The left side shows the constellation and spectrum. The lower-right summary gives RMS EVM of 0.84% and peak EVM of 3.80%. The chart uses RMS values.

| GHz | TX1 (%) | TX2 (%) | TX3 (%) | TX4 (%) |
| --- | --- | --- | --- | --- |
| 0.5 | 0.69 | 0.70 | 0.71 | 0.70 |
| 2 | 0.84 | 0.90 | 0.82 | 0.87 |
| 3.5 | 1.27 | 1.20 | 1.21 | 1.35 |
| 5 | 1.38 | 1.39 | 1.44 | 1.41 |
| 6 | 1.37 | 1.39 | 1.33 | 1.32 |

> The published EVM rating refers to a 100 MHz signal. The chart uses the nominal frequencies in the sample report. The CSV contains all four channels.

## 12 TX power and in-band flatness

The single-tone test varied TX attenuation and measured output power one channel at a time. These 52 readings at 0 dB attenuation show the spread among transmitters at each frequency.

![Fig. 14   TX output power in dBm from Table 4.](assets/power.png)

*Fig. 14   TX output power in dBm from Table 4.*

| GHz | TX1 (dBm) | TX2 (dBm) | TX3 (dBm) | TX4 (dBm) |
| --- | --- | --- | --- | --- |
| 0.1 | 9.10 | 9.00 | 9.40 | 8.90 |
| 0.5 | 16.04 | 16.35 | 16.54 | 16.33 |
| 2 | 16.07 | 17.50 | 16.19 | 16.85 |
| 3.5 | 15.91 | 14.06 | 14.35 | 15.84 |
| 5 | 17.69 | 14.94 | 15.39 | 18.91 |
| 5.5 | 15.91 | 18.54 | 19.31 | 17.18 |
| 6 | 16.15 | 11.73 | 14.82 | 17.90 |

![Fig. 15   Wideband TX spectrum at 2 GHz, 250 MHz span.](assets/flat.jpg)

*Fig. 15   Wideband TX spectrum at 2 GHz, 250 MHz span.*

### Passband variation

The wideband test used a separate output level. Table 8 reports ±0.5 dB at 2 GHz and ±1.5 dB at both 3.5 and 6 GHz.

> The published maximum is 15 dBm. TX3 reached 19.31 dBm at 5.5 GHz on the test unit. Table 4 omits per-point linear extrapolation data, so these values do not establish guaranteed P1dB or linear modulated output.

## 13 RX input levels and dynamic range

The input 1 dB compression point was determined by varying the generator level and tracking departure from a linear response. At the low end, the test used a signal 5 dB above noise. The difference defines dynamic range for this test.

![Fig. 16   Upper trace, RX P1dB. Lower trace, small-signal threshold.](assets/rx.png)

*Fig. 16   Upper trace, RX P1dB. Lower trace, small-signal threshold.*

| GHz | P1dB (dBm) | Threshold (dBm) | Range (dB) | Flatness (dB) |
| --- | --- | --- | --- | --- |
| 0.5 | -31.87 | -114.87 | 83 | ±1 |
| 1 | -32.25 | -111.25 | 79 | ±0.5 |
| 1.5 | -31.54 | -113.54 | 82 | ±0.5 |
| 2 | -30.18 | -114.18 | 84 | ±1 |
| 2.5 | -28.19 | -110.19 | 82 | ±0.5 |
| 3 | -26.57 | -112.57 | 86 | ±0.5 |
| 3.5 | -27.39 | -116.39 | 89 | ±1.5 |
| 4 | -23.96 | -114.96 | 91 | ±1.5 |
| 4.5 | -23.88 | -113.88 | 90 | ±0.5 |
| 5 | -22.03 | -110.03 | 88 | ±0.5 |
| 5.5 | -18.35 | -108.35 | 90 | ±0.5 |
| 5.9 | -17.95 | -101.95 | 84 | ±1 |

At 4 GHz the difference between −23.96 and −114.96 dBm is 91 dB. Flatness was measured separately with tones at offsets of −90, −30, +30 and +90 MHz.

> Tables 14–16 and 18 describe the sample. Gain and measurement bandwidth affect the threshold. The compression point is not an absolute maximum input rating.

## 14 Phase noise and receive spectrum

The test used a single tone with output backed off to avoid saturation. Each trace compares single-sideband phase noise across carriers at one fixed frequency offset.

![Fig. 17   TX phase noise from Table 6 versus nominal carrier frequency.](assets/phase.png)

*Fig. 17   TX phase noise from Table 6 versus nominal carrier frequency.*

![Fig. 18   Two analyzer traces at the 2 GHz setting.](assets/phase.jpg)

*Fig. 18   Two analyzer traces at the 2 GHz setting.*

### Selecting the trace

At a 10 kHz offset, blue Trace 2 reads −94.39 dBc/Hz, matching the 2 GHz entry in Table 6. Yellow Trace 1 reads −95.73 dBc/Hz at the same offset.

### Single-tone RX analysis

A tone offset by 4 MHz reveals the fundamental, image and spurs. At 2 GHz, Table 12 reports 40.7 dB SNR, 57.5 dB SFDR and −94.3 dB THD.

![Fig. 19   RX spectrum with the image marked.](assets/rx.jpg)

*Fig. 19   RX spectrum with the image marked.*

> Data from the Y590neo Rev. 1.0 test record. Screens illustrate each measurement. The CSV follows the report tables and leaves unreported points blank.

## 15 Package contents and resources

![Fig. 20   Y590neo rear perspective render (REV23).](assets/rear.png)

*Fig. 20   Y590neo rear perspective render (REV23).*

### Host-mode kit

The kit includes an FX125 and a 2 m link cable. Provide a workstation with a compatible PCIe slot. The eight test antennas cover 1427–5925 MHz. Choose suitable antennas for other frequencies.

Plan separately for a GPS antenna, fixed attenuators and array calibration accessories.

| Item | Model or specification | Qty |
| --- | --- | --- |
| Software-defined radio | Y590neo | 1 |
| Omnidirectional test antenna | ANT-1427-5925MHZ | 8 |
| PCIe interface card | FX125 | 1 |
| Active optical cable | 40G / 2 m | 1 |
| SMA cable | SMA–SMA | 4 |
| USB data cable | USB 3.0 / Type-C | 1 |
| microSD card | 32 GB | 1 |
| Power adapter | 12 V / 8.5 A | 1 |
| AC mains cord (China) | AC 220 V | 1 |
| DC adapter lead | DC25-ATX6 | 1 |

### Online development resources

After installing the driver, inspect spectra and record data in IQXpert, test waveforms in MATLAB or use the C API to read timestamped multichannel samples.

[Specifications](https://www.yunsdr.com/resource-center/Y590neo/specification) · [Quick start](https://www.yunsdr.com/resource-center/Y590neo/quick-start) · [C API](https://www.yunsdr.com/resource-center/Y590neo/c) · [MATLAB](https://www.yunsdr.com/resource-center/Y590neo/matlab) · [IQXpert](https://www.yunsdr.com/resource-center/Y590neo/cj)

## 16 Application Examples

### Airborne spectrum monitoring and coverage mapping

A repeated flight path supports two measurements. With an airborne receiver, where does signal strength drop? With an airborne transmitter, which ground stations can receive the test waveform consistently along each leg?

![Fig. 21   Two flight profiles. Select one radio role per run.](assets/air-en.png)

*Fig. 21   Two flight profiles. Select one radio role per run.*

### A    Map spectrum occupancy from the air

Use a known ground signal and keep the airborne Y590neo gain fixed. Match spectral peaks, in-band power and occupancy to the flight track. Map each altitude separately and inspect raw I/Q in weak sections to distinguish brief interruptions from sustained fading.

### B    Compare coverage at ground receivers

Within an authorized test band, transmit a repeated sequence from the Y590neo. Ground receivers log power and correlation peaks. Compare stations over the same flight segment, keeping antenna orientation, aircraft attitude and transmit settings with each record.

> Budget for a 3.0 kg radio drawing 45 W, plus antennas, power conversion, cooling and storage. Keeping the Y590neo on the ground reduces airborne payload.

AERPAW Dataset 12 illustrates how to organize I/Q, GPS coordinates and received power for air-to-ground measurements. That project used USRP hardware.

[AERPAW  /  Dataset 12](https://aerpaw.org/dataset/uav-based-signal-data-collected-at-varying-altitudes-and-sampling-rates-for-wireless-communication-studies/)

### Multisite TDOA localization

Place a Y590neo at each of three known, noncollinear sites. Capture the same wideband burst from a test transmitter. A central processor uses arrival-time differences and station coordinates to estimate a two-dimensional position.

![Fig. 22   Three-site processing concept. Dashed markers show the same feature arriving at different times.](assets/tdoa-en.png)

*Fig. 22   Three-site processing concept. Dashed markers show the same feature arriving at different times.*

### Align the stations to the same second

Connect a GPS antenna and check the fix with yunsdr_get_gps_status. Select PPS_GPS_EN with yunsdr_set_pps_select. At a common pulse, map each local count to UTC. Match center frequency, sample rate and recording duration.

Read I/Q and the first-sample timestamp with yunsdr_read_samples_multiport. Save site ID, coordinates, UTC second, rate and lock status. Flag missing frames, counter jumps and loss of lock before uploading.

### Convert correlation peaks to range differences

Correct fixed delays in antennas, cables and receivers. Align overlapping windows and correlate B and C separately with A. Multiply each measured delay by propagation speed to obtain range differences. Solve the corresponding hyperbolas using the station coordinates.

> Check residual delays with a transmitter at a surveyed point. Geometry, multipath, occupied bandwidth and timing errors all affect the result.

[ITU-R SM.2211-2  /  TDOA & AOA](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-SM.2211-2-2018-PDF-E.pdf)

### Four-channel arrays and multisite AOA

Connect four array elements to RX1–RX4 at each direction-finding site. Each site estimates angle of arrival (AOA) from interchannel phase differences. Convert bearings to a common coordinate frame and compare their intersections.

![Fig. 23   Y790S circular-array software. Map view above and three-site AOA plot below.](assets/aoa.png)

*Fig. 23   Y790S circular-array software. Map view above and three-site AOA plot below.*

### Reading the two views

The map identifies sites and the target. Colored lines show bearings in plan view. Black and green stars mark the reference and estimated positions. Near-parallel bearings make the intersection sensitive to small angle errors.

### From four sample streams to a bearing

Calibrate gain, phase and delay with a common source. Check phase stability across LO groups. Build the array model from measured element coordinates and form a spatial spectrum from simultaneous snapshots. Verify the peak against a known direction and repeat calibration checks after retuning.

### Cross-check position with TDOA

Overlay bearings and TDOA hyperbolas for the same burst. If they disagree, check orientation, delay calibration and multipath before selecting observations for the position estimate.

> The screen illustrates an eight-channel project. A four-channel Y590neo implementation requires a matching array and software adaptation. The screen provides no Y590neo accuracy measurement.

### Four-path cabled loopback and channel checks

Before connecting an array, use a bench test to check channel mapping, relative gain and sample alignment. Measure each cable and attenuator at the test frequency so their losses can be separated from channel differences.

![Fig. 24   Four independent loopback paths. Supply fixed attenuators separately.](assets/loop-en.png)

*Fig. 24   Four independent loopback paths. Supply fixed attenuators separately.*

### Start with one path

Measure transmit power and subtract external attenuation and cable loss. Check receiver headroom before connecting. Start with maximum TX attenuation and minimum RX gain. Send a short sequence on TX1, confirm its peak on RX1 and add the other paths one at a time.

| Check | What to look for |
| --- | --- |
| Mapping | Enable one transmitter at a time. Check which receiver shows the main correlation peak. |
| Relative gain | Use identical settings and compensate for measured path losses before comparing received powers. |
| Alignment | Compare peak indices in the same time window. Repeat to check whether the offsets are stable. |
| Isolation of faults | Swap two cable assemblies. Check whether the discrepancy follows the cable or remains on the original channel. |

> A loopback includes both TX and RX responses. To isolate receiver differences, drive all inputs from one source through a calibrated four-way splitter.
