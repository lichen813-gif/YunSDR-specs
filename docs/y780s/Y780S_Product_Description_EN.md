# YunSDR Y780S Product Description

[Documentation home](../../README.md) · [中文版](Y780S_Product_Description_CN.md) · [English PDF (14 pages)](YunSDR_Y780S_Product_Guide_EN.pdf) · [Watch on YouTube (English, 03:10)](https://www.youtube.com/watch?v=ObSMFavFtWg)

The Y780S is an eight-transmit, eight-receive software-defined radio with a **75 MHz to 6 GHz** tuning range and **200 MHz** signal bandwidth. Two ADRV9026 transceivers and an XCZU19EG support multichannel I/Q capture, waveform playback and array processing. Run experiments on a workstation or implement real-time baseband processing on the radio.

![Y780S enclosure and front panel](assets/y780s-overview.jpg)

## 1. Specifications

| Item | Specification and conditions |
| --- | --- |
| RF channels | 8 TX + 8 RX via 16 SMA connectors. Each TX pair shares an LO, as does each RX pair |
| Tuning and bandwidth | 75 MHz to 6 GHz, 200 MHz bandwidth. Aggregation up to 400 MHz depends on the firmware and channel combination |
| Conversion and sampling | 16-bit ADC, 14-bit DAC, 245.76 MS/s by default, decimation up to 128× |
| RX gain | 0 to 30 dB in 0.5 dB steps. Minimum gain at startup |
| TX attenuation | 0 to 41.95 dB in 0.25 dB steps. Maximum attenuation at startup |
| Baseband | XCZU19EG MPSoC with quad-core Arm Cortex-A53, dual-core Cortex-R5F and FPGA fabric |
| External reference | Integer multiples of 80 kHz at +3 to +7 dBm |
| Host connection | 100G optical fronthaul via an FX200 card on PCIe Gen3 x16 |
| Size and weight | 217 × 385 × 52.5 mm (W × D × H including feet), 3.3 kg |
| Power and temperature | 12 V DC, 80 W system power, operating temperature 0 to 45 °C |

## 2. Panels and connectors

**Front panel.** GPS, TRIG IN/OUT, CLK IN/OUT and GPIO are on the upper row. TX0–TX7 and RX0–RX7 alternate on the lower row. The test tables use channels 1–8. Check the mapping between connectors, software channels and antenna elements before connecting an array.

![Front-panel RF, synchronization and trigger ports](assets/y780s-front-panel.jpg)

**Rear panel.** Two QSFP28 ports sit between Gigabit Ethernet (RJ45) and 10G SFP+. Use the QSFP28 port selected by the firmware. Connect CONSOLE/JTAG to a workstation USB port to view boot logs and debug the radio.

![Rear-panel power, network and debug connectors](assets/y780s-rear-panel.jpg)

## 3. System architecture and signal paths

![Eight RF paths, XCZU19EG, DDR4 and host data paths](assets/y780s-system-en.png)

- **Transmit.** The FPGA buffers and interpolates I/Q samples, then sends them over JESD204 to the ADRV9026. After conversion and upconversion, each signal passes through a balun and an RF amplifier to the TX port.
- **Observation.** A tap at the TX amplifier output feeds the observation receiver (ORx) through attenuation and an RF switch.
- **Receive.** Each RX signal passes through a low-noise amplifier (LNA) and a balun before downconversion and sampling. The FPGA aligns channels, decimates samples and handles timestamps.

The 100G reference design assigns one 64-bit, 4 GB DDR4 bank to the processing system (PS) and two independent 64-bit, 4 GB DDR4 banks to the programmable logic (PL). The TX buffers serve channels 0–3 and 4–7 respectively and support cyclic playback. Storage includes 64 MB of QSPI flash, a microSD slot and an optional M.2 NVMe SSD. Capacity depends on the installed hardware.

## 4. Host connection and FX200 installation

![Y780S fiber, USB, power and antenna connections](assets/y780s-host-en.png)

1. Shut down and unplug the workstation. Align the FX200 edge connector with the key in a PCIe Gen3 x16 slot, press evenly and secure the bracket. Leave clearance for the fan and cable.
2. Connect the 100G cable and optional USB debug cable. Connect antennas or instruments according to the panel labels. The supplied test antennas cover 1427 to 5925 MHz.
3. Apply 12 V DC and start the system. Check that the driver detects the FX200 and the optical link is up. Verify the spectrum and timestamps on one receive channel.

![Align, seat and secure the FX200](assets/y780s-fx200-en.png)

## 5. Clock distribution and synchronization

The LMK04828 locks to the onboard **19.2 MHz** reference or external CLK IN. PLL1 tunes the **96 MHz VCXO** and PLL2 synthesizes the output clocks. With a 10 MHz external input, the startup configuration divides the external reference, onboard reference and oscillator feedback by 50, 96 and 480 respectively to obtain a 200 kHz comparison frequency.

![LMK04828 dual PLL, device clocks, SYSREF and triggers](assets/y780s-clock-en.png)

In the 245.76 MS/s configuration, each ADRV9026 receives a 245.76 MHz device clock and SYSREF. The XCZU19EG receives transceiver reference clocks and SYSREF and handles GPS 1 PPS and external triggers separately. When radios share a reference and trigger, verify sample alignment after lock and calibrate interchannel amplitude and phase offsets.

## 6. Software and FPGA development

[YunSDR Studio 0.16.24 walkthrough (Mandarin with English subtitles)](https://www.youtube.com/watch?v=WINtKmoUqNg) · [libyunsdr SDK overview (English with English and Chinese subtitles)](https://www.youtube.com/watch?v=L3sH3_99jZ8)

**YunSDR Studio** lets you set and read back center frequency, sample rate and gain. Load a known waveform, capture multichannel I/Q and inspect each spectrum and time trace. Save the raw samples and settings to replay the same data and compare results with MATLAB or Python.

![YunSDR Studio offline receiver example](assets/y780s-studio.png)

| Environment | Application | Starting point |
| --- | --- | --- |
| [C/C++](https://www.yunsdr.com/resource-center/Y780s/c) | Multichannel streaming on Windows or Linux, sample counts and timestamps | `yunsdr_ss_txrx_multiport` |
| [MATLAB](https://www.yunsdr.com/resource-center/Y780s/matlab) | Timed streaming, phase calibration and EVM measurements | `yunsdr_trx_phase.m`, `yunsdr_tx_EVM.m` |
| [Python](https://www.yunsdr.com/resource-center/Y780s/python1) | Frequency and gain sweeps, batch I/Q analysis | `yunsdr_ss_txrx.py` |
| [GNU Radio](https://www.yunsdr.com/resource-center/Y780s/gnuradio) | Connect the receiver to a spectrum display and a file sink | GNU Radio Companion, `gr-yunsdr`, File Sink |
| FPGA and Arm | Implement channelization or beamforming in the XCZU19EG and update coefficients from Arm | Vivado, `YunSDR_y780.xpr` |

Match the driver, SDK, firmware and reference design to the hardware revision. For multichannel I/O, see `yunsdr_read_samples_multiport` and `yunsdr_write_samples_multiport` in the [libyunsdr SDK documentation](https://github.com/lichen813-gif/libyunsdr-docs).

## 7. Selected RF measurements

Single-tone power and 5G NR modulation quality were measured separately. The table lists selected results from the Y780S test report, Rev. 1.1.

| Frequency (GHz) | TX power (dBm) | RMS EVM (%) | RX dynamic range (dB) | SNR (dB) | SFDR (dB) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 | 19.2 | 0.6 | 71 | 47.8 | 60.6 |
| 1.5 | 21.0 | 1.6 | 74 | 38.2 | 55.5 |
| 2 | 19.3 | 0.8 | 73 | 39.0 | 50.4 |
| 2.5 | 19.8 | 0.9 | 73 | 46.6 | 64.5 |
| 3.5 | 18.2 | 1.4 | 77 | 42.7 | 55.9 |
| 4 | 17.1 | 1.1 | 82 | 43.1 | 62.0 |
| 5 | 15.2 | 1.2 | 76 | 40.9 | 60.7 |
| 6 | 9.4 | 1.6 | 75 | 38.7 | 61.8 |

![Single-tone output power from 0.1 to 6 GHz](assets/y780s-tx-power-en.png)

With the RX gain parameter set to 60, the 3.5 GHz input compression point (1 dB) was −26.6 dBm. The input at 5 dB above noise was −103.6 dBm, giving a 77 dB difference. RX flatness at 5.8 GHz was ±0.5 dB at offsets of −90, −30, +30 and +90 MHz.

![Input compression and small-signal detection levels](assets/y780s-rx-levels-en.png)

### Measurements near 2 GHz

| 5G NR modulation | Single-tone spectrum |
| --- | --- |
| ![5G NR EVM](assets/y780s-tx-evm.png) | ![TX spectrum](assets/y780s-tx-tone.png) |
| 2.001 GHz, RMS EVM 0.81%, peak EVM 3.33% | Marker at 2.0038 GHz, reading 17.98 dBm |
| **TX phase noise** | **RX tone analysis** |
| ![TX phase noise](assets/y780s-tx-noise.jpg) | ![RX spectrum](assets/y780s-rx-tone.jpg) |
| Trace 1 reads −94.78 dBc/Hz at 10 kHz offset | 10 MHz baseband tone, SNR 39.021 dB |

Table 4 lists 19.3 dBm at 2 GHz. The report does not explain the 1.32 dB difference from the marker reading.

### Channel phase repeatability

The Gen4 cross-loopback test used phase-stable cables between transceivers at 1 GHz intervals from 1 to 6 GHz. The procedure specified 100 restarts with a 1 ms synchronous capture after temperature stabilization, using channel 1 as the phase reference. The 3 GHz mean offsets below include the TX, RX and cable paths.

![Mean phase offsets relative to channel 1 at 3 GHz](assets/y780s-phase.png)

## 8. Package contents

![Y780S, FX200, test antennas, optical cable, leads and power accessories](assets/y780s-kit-en.png)

Supplied accessories depend on the order. See the [product specifications](https://www.yunsdr.com/resource-center/Y780s/specification) and [quick start](https://www.yunsdr.com/resource-center/Y780s/quick-start).

## 9. Application Examples

### Circular array direction finding and two-station positioning

Each station captures eight synchronized I/Q streams through a circular Vivaldi array and a filter bank. Station software corrects amplitude and phase offsets before estimating azimuth and elevation with MUSIC. The controller uses the two station positions and antenna orientations to calculate the three-dimensional source position.

![Field equipment racks, circular array and Vivaldi elements](assets/y780s-field-test.jpg)

The field trial used **2.45 GHz and 10 MHz bandwidth**. The errors describe the complete two-station system under the indicated deployment conditions.

| Test distance | Baseline | Sample sets | Three-dimensional position RMSE |
| --- | --- | ---: | ---: |
| ≈ 100 m | 15 m | 7 | 3.29 m |
| ≈ 1 km | 280 m | 6 | 31.82 m |

#### Anechoic chamber calibration

![Reference horn, 6 m separation and azimuth turntable](assets/y780s-chamber-en.png)

Three arrays were measured at 1176, 1227, 1575, 2450 and 5800 MHz. A reference horn faced the array center from 6 m away. The turntable swept from −30° to +30°. Comparing measured responses with theoretical steering vectors yielded correction tables for each array.

Separate boresight and two-dimensional calibration files are available for **2.45 GHz and 5.8 GHz**. At 5.8 GHz, array 01 uses channel 1 as the phase reference. Channel 4 has an amplitude coefficient of 0.97 and a phase correction of 123.78°. Positioning accuracy at 5.8 GHz requires a separate field test.

### Multichannel OFDM channel sounding

Transmit known OFDM pilots from one antenna and capture eight receive channels simultaneously. Estimate each subcarrier’s channel response in MATLAB or Python. Compare constellations and EVM for a single antenna, equal-gain combining and maximal-ratio combining using the same samples to keep channel conditions identical.

![OFDM pilot capture and comparison of combining algorithms](assets/y780s-ofdm-en.png)

### Capture and replay of transient signals

Keep multichannel I/Q in a circular buffer on the host. When the signal power crosses the threshold, save samples from before and after the trigger. Record channel order, sample rate, center frequency, gain and timestamps.

![Illustrative power trigger and sample windows before and after the event](assets/y780s-capture-en.png)

Run both receiver algorithms on the saved samples and compare frame timing, frequency offset estimates and demodulated data. For a hardware test, replay the waveform over an attenuated cable, calibrate the input level with a reference signal and check whether the event recurs.
