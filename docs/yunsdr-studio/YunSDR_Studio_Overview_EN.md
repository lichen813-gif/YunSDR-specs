# YunSDR Studio 0.16.25 Software Overview

[Documentation home](../../README.md) · [中文版](YunSDR_Studio_Overview_CN.md) · [Watch the 0.16.24 walkthrough on YouTube](https://www.youtube.com/watch?v=WINtKmoUqNg)

YunSDR Studio is a desktop workbench for RF and baseband experiments. Configure a radio, generate waveforms, capture synchronized multichannel I/Q, and analyze or demodulate signals in one application. A capture can be examined again in the receive page or used as input to direction finding, radar, or integrated sensing experiments. The offline demo lets you run a software loopback without an SDR.

**Version 0.16.25** adds cyclic OFDM-ISAC sensing, dual-RX azimuth estimation, and longer coherent integration. The screenshots show offline loopback, built-in examples, and synthetic I/Q. Read each result in the context of its example settings. The companion YouTube video shows **0.16.24** with Mandarin narration and Chinese and English subtitles.

## Contents

- [1 Device setup and quick start](#1-device-setup-and-quick-start)
- [2 Transmission](#2-transmission)
- [3 Reception and analysis](#3-reception-and-analysis)
- [4 Waveforms and protocols](#4-waveforms-and-protocols)
- [5 Channel, array, and measurement tools](#5-channel-array-and-measurement-tools)
- [6 OFDM-ISAC sensing and video](#6-ofdm-isac-sensing-and-video)
- [7 Interference suppression video](#7-interference-suppression-video)
- [8 Application Examples](#8-application-examples)

## 1 Device setup and quick start

| Platform | Version and startup |
| --- | --- |
| Windows x64 | 0.16.25. Extract the entire ZIP and run `YunSDRStudio.exe`. |
| Linux x86-64 | 0.16.25. Extract the TAR.GZ and run `./YunSDRStudio` from a desktop terminal. |
| Linux ARM64 | 0.16.25. Extract the TAR.GZ in a compatible ARM64 desktop environment such as Jetson Orin and run `./YunSDRStudio`. |
| macOS Apple Silicon | The existing signed app archive is version 0.16.24. Extract it with `ditto -x -k` and open `YunSDRStudio.app`. Hardware access over PCIES requires the matching DriverKit extension and signing authorization. |

Use **Device Settings** to configure the interface, node, sample rate, TX and RX local oscillators, bandwidth, gain, attenuation, reference clock, and triggering. Set RX and TX MTUs, check the values read back by the device, and configure individual RF channel groups. On compatible devices, diagnostics include RF and FPGA temperatures, AUX DAC, external reference, ADC reference clock, and UART logs. Available interfaces and channel counts depend on the radio, firmware, and platform driver. [libyunsdr SDK and C API Guide](https://github.com/lichen813-gif/libyunsdr-docs)

![Device setup with offline connection, sample rate, local oscillator, and RF channel group controls](assets/device-settings.png)

1. In **Device Settings**, connect using the **No SDR / Offline Demo** option.
2. In **Transmit**, select channels and the tone source. Generate and preview the waveform, check the spectrum, and transmit once.
3. In **Receive & Analysis**, reuse the transmission settings and capture once. Compare the received spectrum and time-domain samples. The loopback runs entirely in software.

## 2 Transmission

On the **Transmit** page, select the physical TX channels and a waveform source. Set the tone offset and samples per channel to check the local oscillator, channel mapping, and signal path. You can also load a raw I/Q or MATLAB v7 I/Q file and use the preview to check channels and amplitude.

Protocol waveforms include Custom OFDM, Wi-Fi, LTE RMC, NR-TM3.1, NR DL-SCH/PDSCH, and OFDM-ISAC frames under Custom OFDM. Depending on the waveform, configure baseband bandwidth, FFT size, pilots, modulation, spatial streams, payload, or frame count. Generate the waveform, then transmit once or cyclically. The page shows the required sample rate or channel configuration for modes that need them.

![Transmit page with tone settings, spectrum, and waveform preview](assets/transmit-waveform.png)

## 3 Reception and analysis

Select synchronized RX channels, samples per channel, and an analysis mode. Capture once or cyclically. **Reuse Transmission Settings** copies the applicable mode and parameters. For linked hardware capture, use the cyclic TX/RX option and check the capture length against the current RX MTU.

| View | What it shows |
| --- | --- |
| Signal preview | Spectrum, channel estimates, time-domain I/Q, and constellation. The channel view follows the selected mode, and multistream constellations can be inspected one spatial stream at a time. |
| Demodulation results | Synchronization, frequency offset, EVM, BER, CRC, payload, and per-stream diagnostics as supported by the protocol. Validated Wi-Fi, LTE, NR DL-SCH, and OFDM-ISAC payloads can be saved from their respective modes. |
| I/Q recording and replay | Save the current capture or record live I/Q blocks. Studio recordings store samples in `.iq` and channel, sample-rate, and block metadata in `.iq.json`. For raw files, enter the actual channel count and sample rate. |

![Receive and Analysis page showing the spectrum, time-domain waveform, and I/Q](assets/receive-and-analysis.png)

## 4 Waveforms and protocols

### Custom OFDM and MATLAB-compatible MIMO

The MATLAB-compatible mode lets you choose the FFT size, number of active subcarriers, modulation, and waveform seed. The default is a 1024-point FFT, 300 active subcarriers, and 16-QAM. BPSK, QPSK, and 16/64/256-QAM are available. After demodulation, inspect the frequency response and equalized constellation of each synchronized RX channel.

![MATLAB-compatible Custom OFDM spectrum, channel estimates, and equalized constellation](assets/matlab-custom-ofdm.png)

MATLAB-compatible MIMO supports two, four, or eight spatial streams. Training symbols are used to estimate the RX × TX channel matrix. The receive page provides a link heatmap, frequency responses from each TX to a selected RX, and per-stream EVM. The constellation view can also show raw I/Q from physical channels. Studio reports how many streams the channel can separate when reception conditions limit stream recovery.

![Four-stream MATLAB-compatible MIMO with the RX × TX heatmap and equalized constellation](assets/matlab-mimo.png)

### Wi-Fi

Generate 11a, 11n HT20, and 11ac VHT80 waveforms. The 11a mode is single-stream. The 11n and 11ac modes support spatial multiplexing and STBC in the available configurations. Select the standard reference bandwidth, a custom baseband bandwidth, or an interpolation factor. The receiver reports PHY rate or MCS, per-stream EVM, and PSDU CRC. Reference bandwidths are 20 MHz for 11a/11n and 80 MHz for 11ac. Changing the baseband clock also changes symbol duration and the actual PHY rate.

![Frame synchronization, CRC, and PSDU results from a Wi-Fi software loopback](assets/wifi-demodulation.png)

### LTE RMC

The LTE module implements single-port FDD reference measurement channels at 1.4, 3, 5, 10, and 20 MHz. Generate an RMC waveform from the transmit page, or analyze the current capture or a file in the Lab. The receiver decodes the configured PDSCH schedule and reports PCI, frame start, CFO, per-subframe payloads and CRC, and RMS EVM. PSS/SSS cell search is available for synchronization analysis.

![Per-subframe CRC and EVM in an LTE RMC offline loopback](assets/lte-rmc.png)

### NR-TM3.1

Use the single-port 64-QAM test model at 20 MHz with 15/30 kHz subcarrier spacing, or at 100 MHz with 30/60/120 kHz spacing. The module offers a 20 ms TDD PN23 pattern and a 10 ms continuous downlink with zero data bits. It reports synchronization, CFO, EVM, and per-RNTI test bit counts, errors, and BER.

![NR-TM3.1 synchronization, EVM, and per-RNTI BER results](assets/nr-tm31.png)

### NR DL-SCH/PDSCH

Generate and verify NR downlink transport blocks. At 30 kHz subcarrier spacing, choose a 5–100 MHz bandwidth, MCS, redundancy version (RV), and one, two, four, or eight layers. Eight-layer mode uses CW0 and CW1, each with its own MCS, RV, and payload. The receiver processes the configured resource allocation and reports transport-block and code-block CRC, per-layer EVM, and DM-RS ports. In the Lab, a second I/Q capture of the same transport block can be used for RV soft combining.

![Eight-layer NR DL-SCH/PDSCH offline loopback and two-codeword verification](assets/nr-pdsch.png)

## 5 Channel, array, and measurement tools

### Channel simulation

Apply AWGN, LO offset, delay and gain for up to four paths, Rayleigh fading, and time-varying Doppler to the loaded TX waveform. Set the random seed to repeat the experiment. Transmit and capture again to compare the injected conditions with the receiver’s CFO, EVM, or CRC. The original waveform can be restored.

![Channel simulation showing AWGN, frequency offset, multipath controls, and waveform preview](assets/channel-simulation.png)

### TX beamforming

Set an element spacing and look angle. Studio computes the complex weights for a uniform linear array, plots the transmit pattern, and applies the weights to the loaded waveform. You can also import a complex weight vector or a `Wght` scan matrix from a MAT file. Map the physical TX channels to array elements in the same order.

![TX beamforming with look angle, element spacing, and radiation pattern](assets/tx-beamforming.png)

### Direction finding and phase calibration

Use synchronized multichannel I/Q and set the element spacing and number of sources in physical array order. Select MUSIC or LSMI to inspect the angle spectrum. Estimate relative channel phases from a common calibration signal, import or save a MAT phase vector, and apply the correction before estimating direction. The receive page can also update direction finding as it acquires I/Q blocks.

![MUSIC spectrum from synthetic array I/Q, with phase-calibration controls](assets/doa-phase-calibration.png)

### ADC measurements

Analyze a single-channel capture or I/Q file and view the spectrum, SNR, SINAD, SFDR, and ENOB. Use a stable input to compare noise, distortion, and spurs. The frequency axis follows the I/Q sample rate.

![ADC spectrum and metrics for a synthetic tone with a spur](assets/adc-measurement.png)

### LFM and FMCW

Set the sweep limits, period, pulse length, and number of pulses in the coherent processing interval (CPI). Generate a TX waveform or analyze I/Q aligned to the start of the CPI. LFM uses matched filtering for pulse compression. FMCW estimates range from the beat-frequency spectrum of the dechirped signal. Results depend on the sample rate, waveform settings, propagation speed, and echo.

![LFM pulse compression with a synthetic delayed echo](assets/lfm-radar.png)

![FMCW dechirped range curve with a synthetic delayed echo](assets/fmcw-radar.png)

## 6 OFDM-ISAC sensing and video

### OFDM-ISAC frames

Under **Transmit → Custom OFDM → OFDM-ISAC**, select SISO, 2 × 2 Alamouti STBC, or two, four, or eight spatial layers. Choose FDM or front-loaded DM-RS pilots and the modulation order. The frame uses a 1024-point FFT, a 128-sample cyclic prefix, and 816 active subcarriers. Use the built-in test payload or import binary data.

The receiver displays synchronization, CFO, SFO, per-layer EVM, and frame CRC-16. It can export complex CSI with a frequency axis and display channel responses in the receive page.

![OFDM-ISAC frame demodulation results from a software loopback](assets/ofdm-isac-frame.png)

### Range–Doppler and cyclic sensing

In **Lab → OFDM-ISAC Sensing / Video → Sensing**, run the built-in synthetic moving-target example or use I/Q containing consecutive OFDM-ISAC frames. The processor extracts CSI, coherently integrates 16, 32, 64, 128, or 256 frames, and displays a range–Doppler map with CFAR detections. The interface also shows integration time, radial-velocity bin spacing, and the target list.

In version 0.16.25, start cyclic sensing during continuous acquisition to update the display from the latest capture block. Each processed block must contain enough consecutive frames. The transmitter can generate up to 512 consecutive frames. With the first two synchronized RX channels, enter the actual element spacing and the phase offset measured at broadside to estimate azimuth. Monostatic range and velocity depend on I/Q sample rate, frame interval, and RF center frequency.

![Version 0.16.25 range–Doppler map and CFAR results for synthetic OFDM-ISAC targets](assets/ofdm-isac-sensing-demo.png)

*Built-in synthetic target example showing coherent integration, velocity bin spacing, and dual-RX azimuth results.*

### Short-clip loopback

Short-clip loopback carries an MP4 or MPEG-TS source as MPEG-TS payload through OFDM-ISAC framing, I/Q loopback, and receiver reassembly. Save the recovered TS and compare it byte for byte with the TS input to the PHY. With video-frame sensing enabled, use CSI from the video frames to inspect a range–Doppler map.

![Reassembled short clip playing after offline OFDM-ISAC frame loopback](assets/short-clip-loopback.png)

### 2 × 2 STBC live video

The **Live Video** tab sends H.264 video using 2 × 2 Alamouti STBC. Choose local simulation, RF loopback, or separate device transmit and receive modes. The transmitter accepts a local file or a camera. Local files loop by default. Match the sample rate, pilots, modulation, and carrier frequency at each end. RF operation requires two synchronized channels.

The monitor shows received video, the STBC-equalized constellation, RMS EVM over time, and amplitude responses for all four RX←TX links. Packet sequence gaps, timestamp discontinuities, dropped host blocks, and rejected PHY frames help locate link or processing problems.

![Simulated 2 × 2 STBC live video loopback showing the picture, constellation, EVM, and channel responses](assets/stbc-live-video.png)

## 7 Interference suppression video

In **Lab → Interference Suppression Video**, use an OFDM-ISAC single-stream link with one TX and four or eight RX channels. Select the built-in demo, a local source clip, synchronized I/Q replay, device transmission, device reception, or RF loopback. During hardware reception, Gaussian noise and digital co-channel interference can be enabled independently.

| Receiver mode | What to compare |
| --- | --- |
| Single antenna | Use the first RX path as a reference. Inspect the constellation, CRC, and decoded video. |
| Conventional beamforming | Combine synchronized RX channels toward the desired arrival angle and inspect the receive pattern. |
| Adaptive nulling | Suppress estimated or configured interference directions in the combined signal. Compare the receive pattern, constellation, and video statistics. |

Read directions from the MUSIC spectrum and compare relative levels in the spatial-power view. With digital co-channel injection during hardware reception, the solid line shows total power before combining and the dashed line shows injected interference. With the desired signal before injection as the 0 dB reference, a single interferer at −10 dB S/I produces a dashed peak near +10 dB at its injection angle.

The four panels show received video, the direction-finding spectrum, constellation, and receive beam pattern. The statistics bar shows frame rate, packet counts, losses, and PHY CRC. Hardware reception also reports DMA sample rate, timestamp discontinuities, and dropped host blocks. For eight IQ16 channels at 61.44 MSa/s, the theoretical input payload is about 1.97 GB/s. Sustained capture depends on the radio, driver, and host.

![Eight-channel interference suppression example showing video, MUSIC, constellation, and receive pattern](assets/interference-suppression-video.png)

## 8 Application Examples

### Verify four-stream MIMO channel mapping

Start offline with four streams, a 4096-point FFT, 3000 active subcarriers, and 64-QAM. Inspect the channel heatmap and per-stream constellations. For a cabled bench test, connect TX CH 0–3 to their corresponding RX channels through four independent, attenuated paths. Verify the TX/RX mapping, stream separation, and each stream’s EVM.

### Move from a single sensing result to cyclic sensing

Generate 128 consecutive 2 × 2 FDM frames and choose a 64-frame coherent interval. Reuse the transmit configuration on the receive page and start cyclic acquisition. Then start cyclic sensing in the Lab and watch the map and target list update. Use the built-in target example first to confirm the azimuth sign convention and find the calibration controls.

### Compare three receivers under co-channel interference

Use the eight-channel built-in interference suppression example and keep the input settings fixed. Switch between single antenna, conventional beamforming, and adaptive nulling while comparing the constellation, CRC, and video. For a cabled single-TX setup, connect TX CH 0 through suitable attenuation and a four- or eight-way splitter to synchronized RX channels.
