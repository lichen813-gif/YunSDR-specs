# YunSDR Studio Software Overview

[Documentation home](../../README.md) · [中文版](YunSDR_Studio_Overview_CN.md) · [Watch the 0.16.24 walkthrough on YouTube](https://www.youtube.com/watch?v=WINtKmoUqNg)

YunSDR Studio is a desktop workbench for RF and baseband experiments. Engineers can configure a radio, generate and transmit waveforms, capture synchronized multichannel I/Q, and inspect spectra, channels, constellations, and decoded results in one application. The offline demo runs a software loopback without an SDR.

This overview covers version 0.16.25. The accompanying video shows version 0.16.24 with Mandarin narration and Chinese and English subtitles.

## Workbench features

| Feature | What you can do |
| --- | --- |
| Device setup and transmission | Configure sample rate, TX and RX local oscillators, bandwidth, gain, attenuation, and triggering. Generate a waveform or load an I/Q file for one-shot or cyclic transmission. |
| Capture, recording, and replay | Capture synchronized multichannel I/Q and record raw samples with acquisition settings. Replay a capture to inspect its spectrum, time-domain waveform, channel estimates, constellation, and decoded results. |
| Waveforms and demodulation | Work with Custom OFDM, MATLAB-compatible MIMO, Wi-Fi 11a/11n/11ac, LTE RMC, NR TM3.1, NR DL-SCH/PDSCH, and OFDM-ISAC. View synchronization, frequency offset, CRC, EVM, or BER as supported by the selected mode. |
| Lab | Run channel simulation, phase calibration, beamforming, direction-of-arrival estimation, ADC measurements, LFM and FMCW radar, and OFDM-ISAC sensing, live video, and interference suppression demos. |

## Startup and device connections

| Platform | Start the portable application |
| --- | --- |
| Windows x64 | Extract the entire ZIP and run `YunSDRStudio.exe`. |
| Linux x86-64 | Extract the TAR.GZ and run `./YunSDRStudio` from a desktop terminal. |
| Linux ARM64 | Extract the TAR.GZ on a compatible ARM64 desktop, such as Jetson Orin, and run `./YunSDRStudio`. |
| macOS Apple Silicon | Version 0.16.24 provides a signed app archive. Extract it with `ditto -x -k` and open `YunSDRStudio.app`. Hardware access over PCIES requires the matching DriverKit extension and authorization. |

Version 0.16.25 packages are available for Windows x64, Linux x86-64, and Linux ARM64. Hardware connections and channel counts depend on the radio, firmware, platform SDK, and driver. [libyunsdr SDK and C API Guide](https://github.com/lichen813-gif/libyunsdr-docs)

## Application Examples

### Verify a four-stream MATLAB-compatible MIMO link

Select **Custom OFDM → MATLAB-compatible MIMO** in the transmit and receive pages. Choose 2, 4, or 8 streams and set the FFT size, active subcarriers, and modulation. For a four-stream cabled bench test, connect TX CH 0–3 to the corresponding RX channels through four independent, attenuated paths.

Inspect the RX × TX channel matrix in the heatmap. Select an equalized spatial stream to view its constellation and EVM, or select a physical channel to inspect its raw I/Q. Studio reports how many spatial streams the measured channel can separate when signal or channel conditions limit reception.

### Observe a moving target with OFDM-ISAC

In **Lab → OFDM-ISAC Sensing / Video → Sensing**, run the offline moving-target demo or use I/Q containing consecutive OFDM-ISAC frames. In version 0.16.25, cyclic sensing updates the range–Doppler map and CFAR target list during cyclic capture. The transmitter can generate up to 512 consecutive frames, and the sensing processor can coherently integrate up to 256 frames. With the first two synchronized RX channels, Studio estimates azimuth using the array element spacing and calibrated phase offset.

![Range–Doppler map and CFAR target list from the offline OFDM-ISAC synthetic target demo](assets/ofdm-isac-sensing-demo.png)

*Version 0.16.25 built-in synthetic target demo. The readings illustrate the interface and processing workflow.*

### Monitor live video and interference suppression

Regular live video uses 2 × 2 Alamouti STBC in local simulation, RF loopback, and separate device transmit and receive modes. The transmitter accepts a local file or camera. Local files loop by default. The receive display shows the video, constellation, EVM trend, and channel estimates.

The **Interference Suppression Video** experiment uses one TX and four or eight RX channels. Start with the built-in example, a local video, or synchronized I/Q replay, or connect a radio for RF loopback. Compare single-antenna reception, conventional beamforming, and adaptive nulling on the same I/Q and watch the received video, MUSIC direction-finding spectrum, constellation, receive beam pattern, and link statistics. Radio reception can independently inject digital co-channel interference and Gaussian noise. With co-channel injection enabled, switch to the spatial-power view to read its level.
