# OpenISAC Integrated Sensing and Communications

[Application Spotlight](README.md) · [中文](OpenISAC_System_Overview_CN.md) · [YunSDR Product Documentation](../../README.md)

[Watch the OpenISAC field demo on YouTube](https://www.youtube.com/watch?v=PU_c7HmpIfE) · 4:09 · English narration with Chinese and English subtitles

## System overview

OpenISAC carries video and probes the environment with a shared OFDM waveform. The demonstration uses two YunSDR units. The base station (BS) transmits the downlink and processes echoes locally. The user equipment (UE) receives the downlink through an omnidirectional antenna and reconstructs the video for display.

![Roadside field setup with double-ridged horns, tripods, and a workstation](assets/field-setup.png)

*Two views of the field installation. The photograph was retouched for presentation.*

## Base-station and user-equipment signal paths

```mermaid
flowchart LR
    Source["FFmpeg video source"] --> BS["YunSDR base station<br/>OFDM transmit"]
    BS --> UE["YunSDR user equipment<br/>Synchronize, equalize, decode"]
    UE --> Player["UDP to FFplay"]
    BS --> Scene["Environmental reflections"]
    Scene --> Echo["Base-station echo receiver"]
    BS -->|Local transmit reference| Sense["Echo processing"]
    Echo --> Sense
    Sense --> Viewer["Range–Doppler and micro-Doppler display"]
```

FFmpeg provides the compressed video to the BS over RTP/UDP. The BS frames the data, modulates it onto OFDM, and sends I/Q samples to YunSDR over PCIe. The UE synchronizes, equalizes, and decodes the reception with LDPC before sending the recovered stream over UDP to FFplay. The BS processes the received echoes using a local transmit reference and sends sensing outputs to its Python viewer over ZeroMQ.

The documented two-node deployment runs on Ubuntu. OpenISAC accesses the YunSDR backend through the UHD device interface and uses libyunsdr to operate the PCIe cards. AFF3CT supports LDPC coding and decoding. The documented example uses 61.44 MSa/s, a 1024-point FFT, a 128-sample cyclic prefix, and 100 OFDM symbols per frame.

## YunSDR platform and RF equipment

| Equipment | Quantity or rating | Role |
| --- | --- | --- |
| YunSDR platform | 2 units | One at the BS and one at the UE for RF and I/Q acquisition |
| Double-ridged horn antenna | 2 antennas, 1–18 GHz, 16 dBi | BS transmit and sensing receive antennas. The frequency range is the antenna rating |
| External transmit power amplifier | 35 dB gain | BS transmit path |
| External receive low-noise amplifier | 25 dB in the system equipment list | BS echo receiver. Gain depends on the fitted device and frequency |
| Omnidirectional antenna | 1 antenna | UE video downlink reception |

![Close-up of the two double-ridged horns at the field site](assets/horn-antennas.jpg)

The OpenISAC system documentation lists IQX7400 and IQX8400 as supported YunSDR platforms. The photo below shows the IQX8400 Rev 1.1 card and an example of its installation in a host. The platform uses an XCZU47DR RFSoC, 50 Ω SMA RF connectors, and a PCIe 4.0 ×8 host interface. It supports an onboard reference, an external 10 MHz reference, and PPS. Use the equipment labels or device identification to confirm the exact models deployed in the field. [IQX8400 Product Description](../iqx8400/IQX8400_Product_Description_EN.md)

![IQX8400 card and example host installation](assets/iqx8400-platform.jpg)

## Sensing algorithms

The BS aligns the capture with the known transmit reference, removes the cyclic prefix, and applies an FFT. It removes the known modulation on each subcarrier to obtain complex channel state information (CSI). Phase variation across subcarriers carries delay information. Phase variation across observations carries Doppler information.

```mermaid
flowchart LR
    CSI["Complex CSI"] --> Profiles["IFFT across subcarriers<br/>Range profiles"]
    Profiles --> RD["FFT across slow time per range bin<br/>Range–Doppler map"]
    Profiles --> MD["Sliding-window FFT at selected range bin<br/>Micro-Doppler spectrogram"]
```

1. **Range profiles.** Applying an IFFT across subcarriers resolves the delay bins for each observation.
2. **Range–Doppler map.** An FFT across slow time at each range bin distributes the echo energy across range and Doppler bins.
3. **Micro-Doppler spectrogram.** A sliding-window FFT at a selected range bin reveals the changes in Doppler components over time.
4. **Clutter suppression and candidate detection.** MTI can reduce static reflections and direct leakage. It can also attenuate slowly moving returns. When enabled, OS-CFAR estimates a detection threshold from the local background and marks candidates.

## YunSDR Studio and recovered video

YunSDR Studio 0.16 is a Windows SDR workstation for device setup, waveform generation, I/Q capture and playback, and OpenISAC communications, sensing, and video experiments. The live-video experiment shows the recovered video, received constellation, EVM, and CSI on one screen. [YunSDR Studio Software Overview](../yunsdr-studio/YunSDR_Studio_Overview_EN.md)

![Received video, constellation, EVM, and CSI in the YunSDR Studio cabled video experiment](assets/studio-loopback.png)

The Linux two-node run shows FFplay displaying the decoded stream at the UE.

![FFplay displaying the recovered stream at the Linux user end](assets/ue-playback.png)

| Record | Conditions | Observed result |
| --- | --- | --- |
| Studio cabled video loopback | 3.5 GHz, 30.72 MSa/s, STBC with 64-QAM, front-loaded DM-RS | Recovered 995,869 / 995,869 datagrams after shutdown and buffer drain. The log recorded zero timestamp gaps and zero dropped host blocks. P95 display latency was 222.5 ms |
| Studio cabled spatial-multiplexing loopback | Same bench, 64-QAM, FDM pilots | The 128-byte payload matched byte for byte, the CRC-16 passed, and the receiver produced CSI |
| Offline sensing front-end simulation | 64-QAM spatial multiplexing, a channel model with a static reference and a moving echo | All 64 frames passed CRC. Processing detected the injected target at range bin 5 and Doppler bin +1 |

## Application Examples

### Roadside walking trial and downlink video demonstration

The field base station sits at the roadside with separate transmit and receive horns. The participant walks away, turns, and heads back. The field camera shows how the walking route relates to the hardware. Direct screen captures show the range–Doppler and micro-Doppler plots with legible axes and color scales.

![Three frames of the participant walking away, turning, and returning](assets/walking-trial.jpg)

![Field camera footage alongside direct captures of the sensing display](assets/field-and-capture.png)

![Recorded range–Doppler map at 122.88 MSa/s and micro-Doppler spectrogram at 61.44 MSa/s](assets/recorded-spectra.png)

The two plots come from separate captures. The left panel is the range–Doppler map recorded at 122.88 MSa/s. The right panel is the micro-Doppler spectrogram recorded at 61.44 MSa/s. OS-CFAR was disabled in both selected captures. The plots retain their original bin axes. Conversion to physical distance and speed requires the waveform, frequency, and processing parameters for each run.

The demonstration documents system setup, UE video recovery, and BS sensing displays. A quantitative field assessment of end-to-end latency, useful throughput, range accuracy, or velocity accuracy would require synchronized timestamps, the operating conditions, and independent reference measurements from the same run.
