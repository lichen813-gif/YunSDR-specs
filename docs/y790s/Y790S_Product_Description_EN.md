# YunSDR Y790S Product Description

Applies to the Y790S configuration with a TX gain block and an RX low-noise amplifier (LNA). This edition corresponds to the Chinese manual dated November 26, 2026.

The Y790S is a software-defined radio (SDR) based on the AMD Zynq UltraScale+ RFSoC. It provides eight transmit and eight receive channels across 16 dedicated SMA RF ports. Each channel can be tuned independently for multichannel I/Q capture, waveform playback, array algorithm experiments, and wideband communications prototyping. The unit runs embedded applications on its own or connects over a 100G link to an FX200 accelerator card in a host computer for host-side I/Q processing.

![Y790S unit showing the front panel and enclosure ventilation openings](assets/y790s-overview.png)

*Figure 1. Y790S exterior.*

## 1 Key Specifications

| Parameter | Specification and conditions |
| --- | --- |
| RFSoC | XCZU47DR with 14-bit RF-ADCs and 14-bit RF-DACs. The processing system (PS) integrates a quad-core Arm Cortex-A53 (up to 1.33 GHz) and a dual-core Cortex-R5F (up to 533 MHz). |
| RF channels | 8 TX + 8 RX. Each channel can be tuned independently. External connections use 50 Ω SMA connectors. |
| RF tuning range | 1 MHz to 7.125 GHz for both TX and RX. The default center frequency at startup is 1.5 GHz in both directions. |
| Instantaneous bandwidth | Up to 2 GHz in single-channel real-sampling mode, or 200 MHz per channel in eight-channel mode. |
| Complex I/Q sample rate | Up to 1,000 MS/s, with additional configurations including 983.04 and 960 MS/s. The default rate at PS startup is 245.76 MS/s. |
| Transmit attenuation | Software-adjustable from 0 to 25 dB in 0.1 dB steps. Defaults to maximum attenuation at power-on. |
| Receive gain | Software-adjustable from 0 to 27 dB in 1 dB steps. Defaults to minimum gain at power-on. |
| High-speed data link | 40G/100G QSFP28 with Aurora and custom protocol support. In host mode, the FX200 connects to the host over PCIe Gen3 ×16. |
| Management and expansion | 10/100/1000 Mb/s RJ45, 1G/10G SFP+, USB 3.0, Console/JTAG, TF (microSD) card, and FPGA GPIO. |
| Clocking and triggering | External 10 MHz reference input at +3 to +7 dBm, reference output, differential SYSREF input, dedicated trigger input and output, and optional GPS. |
| Dimensions and weight | 217 mm wide × 385 mm deep × 52.5 mm high, including the 8.5 mm feet. The complete unit weighs approximately 3.3 kg. |
| Power and temperature | 12 V DC supply, 90 W unit power consumption, and a supplied 12 V / 8.5 A adapter. The published operating temperature range is −20 to +65 °C. |

The 1 MHz to 7.125 GHz specification describes the RF tuning range. See Section 6 for published curves covering gain, linear output, and receive dynamic range at different frequencies. The 2 GHz real-sampling mode uses a different data format from normal complex I/Q sampling. Use the firmware and data interface for the selected mode. [YunSDR Y790S product specifications](https://www.yunsdr.com/resource-center/Y790s/specification)

## 2 Exterior and Panel Interfaces

![Y790S front panel with eight TX ports on the left and eight RX ports on the right](assets/y790s-front-panel.png)

*Figure 2. Front panel. When facing the unit, each group of RF ports is labeled from 7 down to 0.*

| Front-panel marking | Function |
| --- | --- |
| TX7 to TX0, RX7 to RX0 | The lower row contains eight transmit ports in the red area on the left and eight receive ports on the right. |
| TRIG_IN / TRIG_OUT | External hardware trigger input and output. Firmware configures the trigger source, active edge, and event routing. |
| SYS_IN_P / SYS_IN_N | Differential system synchronization input connected to the mainboard SYSREF input. |
| CLK_IN / CLK_OUT | Reference clock input and output. Connect an external 10 MHz reference to CLK_IN at +3 to +7 dBm. |
| GPS | Antenna connector for the optional internal GPS module. |
| GPIO / D_0 to D_3 | FPGA general-purpose I/O and four status indicators. The GPIO marking specifies a maximum of 3.3 V DC. |

![Y790S rear panel showing power, boot switches, debug, TF card, USB, RJ45, QSFP28, SFP+, and chassis ground](assets/y790s-rear-panel.png)

*Figure 3. Rear panel.*

| Rear-panel marking | Function |
| --- | --- |
| PWR 12V / Power switch | Connect the supplied DC adapter and use the switch to control unit power. The chassis ground terminal is at the far right. |
| Boot switches / TF | The panel markings show QSPI, eMMC, and TF card boot options. Set the switches for the boot medium and firmware supplied with the unit. |
| CONSOLE / JTAG | USB Type-C debug port for the serial console and JTAG. |
| USB 3.0 / 10/100/1000 | USB 3.0 and Gigabit Ethernet RJ45 ports. |
| 40/100G QSFP28 | High-speed data link to the FX200 accelerator. |
| SFP+ | Dedicated 1G/10G optical transceiver port. The Ethernet function depends on the firmware configuration. |

[YunSDR panel diagram](https://yunsdr.com/pic/y790sInterface-3.png) · [YunSDR connection diagram](https://yunsdr.com/pic/790sConnection.png)

## 3 Host Connection, Installation, and Software Development

### Connecting the Host and Installing the FX200

![Y790S front and rear panels, 12 V DC power, TF card, USB console, 100G QSFP28 cabling, and an exploded view of FX200 installation](assets/y790s-host-installation-cn.png)

*Figure 4. Host connections and FX200 installation. The Y790S panels and FX200 are shown in product photographs. The host chassis is shown in perspective. Blue indicates the 100G data link and purple indicates the USB debug console.*

Power off the host before installing the FX200. Fully seat the card in the motherboard slot, secure its bracket, and leave clearance for airflow and cable bending. Connect the 12 V power supply and use the designated QSFP28 port on the Y790S rear panel. Connect the debug cable to CONSOLE/JTAG and set the switches for the boot medium. Connect the front-panel TX and RX SMA ports to antennas or RF instruments. [YunSDR connection diagram](https://yunsdr.com/pic/790sConnection.png)

### Host Mode (100G to PCIe)

Install the FX200 accelerator in a host PCIe slot with ×16 electrical lanes. Use the supplied 100G cable to connect the enabled Y790S QSFP28 port to the FX200. The FX200 uses a Kintex UltraScale+ KU15P FPGA, has two QSFP28 ports, and connects to the host over PCIe Gen3 ×16. The host uses the matching Windows or Linux PCIe driver to access the FX200 and exchange control messages and sample data with the Y790S. [YunSDR Y790S quick start](https://www.yunsdr.com/resource-center/Y790s/quick-start) · [YunSDR connection diagram](https://yunsdr.com/pic/790sConnection.png)

| Tool or interface | Typical use |
| --- | --- |
| YunSDR Studio | Connect the unit, set frequency and gain, view the receive spectrum, capture I/Q samples on selected channels, or play back waveforms. The YunSDR quick start lists the Y790 series FX200 connection under `pciex`. |
| C/C++ and libyunsdr | Control the unit, transmit and receive I/Q samples on single or multiple channels, stream continuously, and integrate with applications. Use the matching SDK, FX200 driver, and firmware. |
| Python | Use the supplied Python bindings with tools such as NumPy to automate tests, capture samples, and analyze data. |
| MATLAB | Generate waveforms, capture and play back samples, or analyze data offline through the supplied interface or I/Q files. For a live connection, use the MATLAB interface that matches the supplied SDK. |

The libyunsdr developer guide covers building C and Python components, controlling the device, and handling I/Q buffers. [YunSDR software downloads](https://www.yunsdr.com/download) · [libyunsdr developer guide](https://github.com/lichen813-gif/libyunsdr-docs)

### Standalone Mode (Embedded)

The supplied embedded system runs on the RFSoC Arm processing system and handles configuration, task scheduling, and data management. The programmable logic (PL) moves RFDC data and processes signals in real time. It can implement triggered acquisition, digital filtering, decimation, channelization, or beamforming on the device. Use the console for boot and runtime status and RJ45 for application management. For FPGA development, start with the supplied Vivado project and board constraints, and use the matching toolchain, boot image, and clock configuration. [YunSDR Y790S product specifications](https://www.yunsdr.com/resource-center/Y790s/specification)

### First Connection

1. Check the boot medium and switch settings, then connect the 12 V supply. In host mode, install the FX200 driver and establish the data link.
2. Open YunSDR Studio or a supplied SDK example. Connect to the device and configure the channels, clock, and sample rate.
3. For RF loopback, insert a suitable external attenuator between TX and RX.

## 4 System Architecture and Signal Paths

The enclosure houses the **MRF8 mainboard** and an **eight-channel RF front-end board** mounted ahead of it. The front-end board carries 8 TX and 8 RX SMA ports at the front panel and connects to the mainboard through internal MCX RF interconnects. The MRF8 integrates the RFSoC, clock circuitry, DDR4, and high-speed interfaces for RF data conversion, digital signal processing, and buffering. It provides one PS DDR4 interface and two PL DDR4 interfaces.

![Y790S block diagram showing the TX gain block, RX LNA, MRF8 mainboard, and 100G link to the FX200](assets/y790s-system-block-cn.png)

*Figure 5. Y790S functional block diagram. Each RF path represents one channel. Both TX and RX have eight channels.*

- **Transmit path.** On-device logic or the host supplies I/Q samples. The PL and RF Data Converter (RFDC) perform interpolation, digital upconversion, and RF-DAC conversion. The analog signal passes through the mainboard RF network and MCX interconnect, then through a **gain block** and low-pass filter on the front-end board before reaching the TX SMA port.
- **Receive path.** The signal enters the RX SMA port, passes through the front-end low-pass filter and **LNA**, and returns to the mainboard over MCX. After RF-ADC conversion, the RFDC and PL perform digital downconversion and decimation to produce I/Q data for the host or for on-device processing.
- **Synchronization.** The MRF8 clock circuitry supplies the converter reference clocks and distributes SYSREF to the converters and PL. Figure 6 shows the clock, SYSREF, and hardware trigger paths.

The hardware uses the MRF8 Rev2.1 mainboard and RF_LNA_8CH Rev1.0 RF front-end board.

## 5 Clocking, Sample Rates, and Synchronization

![MRF8 clock diagram showing the external 10 MHz reference, onboard 19.2 MHz TCXO, 122.88 MHz VCXO, LMK04828, RFDC reference clocks, SYSREF, GPS PPS, and hardware triggering](assets/y790s-clock-block-cn.png)

*Figure 6. Clock paths based on the MRF8 Rev2.1 RF clock, PL I/O, and PIO schematic sheets.*

| Parameter | Hardware path and configuration |
| --- | --- |
| External reference | Front-panel CLK_IN connects through J55 to CLKin1 on the LMK04828. The published input specification is 10 MHz at +3 to +7 dBm. |
| Onboard reference and phase locking | The 19.2 MHz TCXO connects to the pin configured as CLKin2. PLL1 tunes the 122.88 MHz VCXO, which supplies the PLL2 reference through OSCin. Firmware selects the reference and sets the divider parameters. |
| Differential synchronization | SYS_IN_P/N connects through J53/J54 to CLKin0 on the SYSREF_IN_P/N nets. The synchronization firmware configures the differential input and enables it. |
| Clock and SYSREF distribution | The LMK04828 supplies four ADC REFCLK pairs, two DAC REFCLK pairs, and DAC_SYSREF to the converters. It supplies PL_CLK and PL_SYSREF to the PL and distributes the GTY reference clocks. |
| Reference and event interfaces | CLK_OUT is the reference output. SYS_OUT_P/N is also available on the board. The optional GPS module's 1 PPS signal and the dedicated TRIG_IN feed the PL, which drives TRIG_OUT. |

Multichannel synchronization uses RFDC multi-tile synchronization (MTS), NCO phase updates, and timed triggers. For multiple units, share a reference and synchronization events, then calibrate channel amplitude and phase at the operating frequency. [TI LMK04828 data sheet](https://www.ti.com/lit/ds/symlink/lmk04828.pdf) · [AMD RFDC multi-tile synchronization](https://docs.amd.com/r/en-US/pg269-rf-data-converter/Detailed-Description)

### Sample Rate Configuration and Data Rate

The converter sample rates are the direct conversion rates of the RF-ADC and RF-DAC. Digital decimation or interpolation relates them to the complex I/Q rate. The table lists the published ADC and DAC rate pairings and selected complex I/Q configurations. All rates are in MS/s.

| ADC converter sample rate | DAC converter sample rate | Example I/Q rates and effective RX decimation factors |
| ---: | ---: | --- |
| 5000 | 10000 | 1,000 (×5), 250 (×20) |
| 4915.2 | 9830.4 | 983.04 (×5), 245.76 (×20) |
| 4800 | 9600 | 960 (×5), 200 (×24) |
| 4500 | 9000 | 900 (×5), 225 (×20) |
| 4423.68 | 8847.36 | 884.74 (×5), 221.18 (×20) |
| 4320 | 8640 | 864 (×5), 216 (×20) |
| 4000 | 8000 | 1,000 (×4), 200 (×20) |
| 3932.16 | 7864.32 | 983.04 (×4), 245.76 (×16) |
| 3200 | 6400 | 800 (×4), 200 (×16) |
| 3000 | 6000 | 1,000 (×3), 187.5 (×16) |
| 2880 | 5760 | 960 (×3), 180 (×16) |
| 2700 | 5400 | 900 (×3), 168.75 (×16) |

The appendix lists the complex I/Q sample-rate calculations by decimation factor. [YunSDR converter and I/Q sample rates](https://www.yunsdr.com/resource-center/Y790s/specification) · [AMD DS926 RF-DAC electrical characteristics](https://docs.amd.com/r/en-US/ds926-zynq-ultrascale-plus-rfsoc/RF-DAC-Electrical-Characteristics)

With 16 bits for I and 16 bits for Q, 8 channels at 245.76 MS/s carry **7.864 GB/s (62.91 Gb/s) of raw sample payload in each direction**. Calculate TX and RX payloads separately for bidirectional operation.

## 6 Published Typical RF Performance

The tables give approximate readings at representative frequencies from the original YunSDR Y790S plots. The receive power and dynamic range curves are for the **LNA-equipped configuration**. Measurement results vary with frequency, sample rate, clocking, waveform, and gain setting. [YunSDR Y790S product specifications](https://www.yunsdr.com/resource-center/Y790s/specification)

### Transmit Output Power and Attenuation

| Carrier frequency (GHz) | 0.1 | 0.5 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TX output P1dB (dBm) | +1.1 | 0.0 | −0.3 | −1.1 | −2.3 | −4.4 | −9.9 | −11.8 | −13.9 |

TX attenuation is software-adjustable from 0 to 25 dB in 0.1 dB steps. P1dB is the single-tone 1 dB compression point. [YunSDR TX output P1dB plot](https://yunsdr.com/pic/17863411466587634_y790_tx_power_result.png)

![Published Y790S TX output P1dB versus carrier frequency](assets/y790s-tx-p1db.png)

*Figure 7. TX output P1dB.*

### Receive Input Power and Dynamic Range (With LNA)

| Carrier frequency (GHz) | RX input P1dB (dBm) | Small-signal input power (dBm) | Dynamic range (dB) |
| ---: | ---: | ---: | ---: |
| 0.5 | −22 | −106 | 83 |
| 1 | −23 | −112 | 89 |
| 2 | −20.5 | −109 | 88 |
| 3 | −18 | −108 | 90 |
| 4 | −15 | −99 | 84 |
| 5 | −11 | −92 | 81 |
| 6 | −8 | −95 | 87 |

RX gain is software-adjustable from 0 to 27 dB in 1 dB steps. The blue trace represents small-signal input power. [YunSDR RX input power plot](https://yunsdr.com/pic/17859080828387021_y790_rx_power_result.png) · [YunSDR RX dynamic range plot](https://yunsdr.com/pic/17859081488365507_y790_rx_dynamic_range_result.png)

![Published RX input P1dB and small-signal input power for the Y790S with LNA](assets/y790s-rx-power-lna.png)

*Figure 8. RX input P1dB and small-signal input power with LNA.*

![Published RX dynamic range for the Y790S with LNA](assets/y790s-rx-dynamic-lna.png)

*Figure 9. RX dynamic range with LNA.*

### System Phase Noise

| Carrier frequency (GHz) | 100 Hz offset | 1 kHz offset | 10 kHz offset | 100 kHz offset | 1 MHz offset |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | −90 | −103 | −113 | −111 | −129 |
| 2 | −85 | −96 | −110 | −109 | −125 |
| 4 | −78 | −92 | −108 | −105 | −117 |
| 6 | −78 | −89 | −105 | −99 | −114 |

Phase noise is given in dBc/Hz. The legend shows the offset frequencies relative to the carrier. [YunSDR system phase noise plot](https://yunsdr.com/pic/17860828472602589_y790_phase_noise_sqrt_result.png)

![Y790S system phase noise at five offset frequencies from 100 Hz to 1 MHz](assets/y790s-phase-noise.png)

*Figure 10. System phase noise versus carrier frequency.*

### 100 MHz Transmit EVM

| Carrier frequency (GHz) | 0.5 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TX RMS EVM (%) | 0.96 | 1.06 | 1.00 | 1.11 | 1.19 | 1.52 | 1.42 | 1.62 |

[YunSDR 100 MHz transmit EVM plot](https://yunsdr.com/pic/17863377497362031_y790_tx_evm_rms_result.png)

![Y790S transmit RMS EVM at a signal bandwidth of 100 MHz](assets/y790s-tx-evm.png)

*Figure 11. TX RMS EVM at 100 MHz signal bandwidth.*

## 7 RF Signal-Chain Estimates

These estimates apply to the 8T8R configuration with the MRF8 Rev2.1 mainboard and RF_LNA_8CH Rev1.0 front end. The reference plane is the external **50 Ω SMA port**. The model uses typical component data at 25 °C, small-signal operation, and zero added attenuation. On the mainboard, each TX and RX path has a low-pass filter and a balun. The front-end board adds another low-pass filter in each path. The TX gain block precedes the front-end filter, and the RX LNA follows it. The model includes estimated interconnect losses. Section 6 provides the published product measurements.

### Receiver Noise Figure Budget

The loss before the LNA is the typical front-end filter insertion loss plus 0.5 dB for connectors, coupling, and traces. The loss after the LNA includes the typical mainboard filter and balun insertion losses plus 0.8 dB for the MCX interconnect, coupling, and traces. The model uses linear interpolation between adjacent component data points and typical LNA data at 35 mA. With thermal noise of −174 dBm/Hz at 290 K, an ADC full-scale input of approximately +1 dBm, and a small-signal noise density of −154 dBFS/Hz, the ADC contributes an equivalent noise figure of approximately 21 dB. [Typical LNA data](https://www.minicircuits.com/pages/s-params/GALI-39%2B_VIEW.pdf) · [Typical low-pass filter data](https://www.minicircuits.com/pages/s-params/LFCN-5000%2B_VIEW.pdf) · [Typical balun data](https://www.minicircuits.com/pages/s-params/TCM2-63WX%2B_VIEW.pdf) · [AMD DS926 RF-ADC performance, Table 9](https://docs.amd.com/r/en-US/ds926-zynq-ultrascale-plus-rfsoc/RF-ADC-Performance-Characteristics)

| Frequency (GHz) | Loss before LNA (dB) | LNA gain (dB) | LNA NF (dB) | Loss after LNA (dB) | Estimated equivalent NF at SMA (dB) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 | 0.61 | 22.86 | 2.34 | 2.49 | 5.2 |
| 1.0 | 0.68 | 21.91 | 2.24 | 2.19 | 5.5 |
| 2.0 | 0.78 | 19.89 | 2.32 | 1.95 | 6.5 |
| 3.0 | 0.88 | 18.16 | 2.43 | 2.31 | 7.9 |
| 4.0 | 1.04 | 16.91 | 2.70 | 2.58 | 9.2 |
| 5.0 | 1.39 | 16.25 | 2.77 | 2.91 | 10.3 |

The Friis cascaded noise model gives approximately **−107.5 dBm** of input-referred noise at 2 GHz with a 1 MHz equivalent noise bandwidth.

### Transmit Noise Spectral Density Budget

The budget uses the 20 mA low-noise, external sample clock, 0 dBFS single-tone data from AMD DS926 Table 6. The gain block uses typical gain and noise figure at 9 V and 25 °C. The loss before the gain block includes the mainboard filter, balun, and 0.8 dB for interconnects. The loss after it includes the front-end filter and 0.5 dB for interconnects. [Typical gain block data](https://www.minicircuits.com/pages/s-params/LHA-83W%2B_VIEW.pdf) · [AMD DS926 RF-DAC performance, Table 6](https://docs.amd.com/r/en-US/ds926-zynq-ultrascale-plus-rfsoc/RF-DAC-Performance-Characteristics)

| Frequency (GHz) | Loss before / after gain block (dB) | Gain block gain (dB) | DAC noise density (dBm/Hz) | Estimated TX SMA noise density (dBm/Hz) |
| ---: | ---: | ---: | ---: | ---: |
| 0.24 | 2.70 / 0.58 | 16.59 | −164.4 | −149.9 |
| 1.9 | 1.95 / 0.77 | 16.40 | −160.4 | −146.4 |
| 2.4 | 2.05 / 0.82 | 16.37 | −159.9 | −146.1 |
| 3.5 | 2.51 / 0.96 | 16.33 | −158.8 | −145.6 |
| 4.9 | 2.87 / 1.36 | 16.33 | −157.3 | −144.9 |

### Linearity and Channel Characteristics

Unless otherwise specified, these estimates use 2 GHz and the loss model above. Typical component values apply under the manufacturer's test conditions. [AMD RF-ADC performance](https://docs.amd.com/r/en-US/ds926-zynq-ultrascale-plus-rfsoc/RF-ADC-Performance-Characteristics) · [AMD RF-DAC performance](https://docs.amd.com/r/en-US/ds926-zynq-ultrascale-plus-rfsoc/RF-DAC-Performance-Characteristics) · [AMD PG269 NCO](https://docs.amd.com/r/en-US/pg269-rf-data-converter/NCO-Frequency-Hopping)

| Parameter | Estimate or typical component value |
| --- | --- |
| NCO tuning resolution | The theoretical 48-bit step is Fₛ / 2⁴⁸, approximately **18 µHz** for the ADC at 5.0 GS/s and **35 µHz** for the DAC at 9.85 GS/s. |
| Converter SFDR and IM3 | DS926 lists typical DAC SFDR of **73.6 dBc** at 2.4 GHz and 0 dBFS in 20 mA low-noise mode. Typical ADC SFDR is **82 dBc** at 3.5 GHz, −1 dBFS, and zero DSA attenuation. Typical ADC IM3 is **−75 dBc** at 1.9 or 2.4 GHz with −7 dBFS per tone and 20 MHz tone spacing. |
| TX OIP3 and RX IIP3 | The TX final stage alone gives an estimated OIP3 of **+34.7 dBm** at the output port. Combining the third-order contributions of the LNA and ADC gives an estimated input-referred RX IIP3 of **+5.7 dBm**. |
| RX digital full scale and input compression | With 17.16 dB net small-signal gain, linear extrapolation puts ADC 0 dBFS at approximately **−16.2 dBm** at the input. The published RX input P1dB at 2 GHz is approximately **−20.5 dBm**. |
| TX ACLR | At 2.4 GHz, with −12 dBm average carrier power and a 3.84 MHz adjacent-channel integration bandwidth, integrated noise is approximately **−80.2 dBm**. The noise-limited ACLR estimate is **68.2 dB**. |
| RX RMS EVM | At 2 GHz with −30 dBm input power, 100 MHz equivalent noise bandwidth, and 6.5 dB noise figure, the estimated noise contribution to RMS EVM is approximately **0.13%**. |
| Passband amplitude flatness | A matched small-signal estimate at three points from 1.8 to 2.2 GHz gives approximately **0.14 dB** peak-to-peak for TX and **0.85 dB** for RX. The model includes the amplifier, both low-pass filters, the balun, and fixed interconnect losses. |
| Port return loss | Summing the near-end reflection from the front-end low-pass filter and the amplifier reflection in phase gives estimates of **20.0 dB** for TX and **18.2 dB** for RX. |
| Phase flatness, group delay, and channel matching | Group delay is −dφ/dω. In a PCB model with an effective dielectric constant of 3.2, a 1 mm trace-length difference corresponds to approximately **6.0 ps**, or **4.3°** at 2 GHz. |

## 8 Package Contents

| Item | Specification or model | Quantity |
| --- | --- | ---: |
| Software-defined radio platform | Y790S | 1 |
| 5G omnidirectional test antenna | ANT-1427-5925MHZ | 16 |
| PCIe data-link accelerator card | FX200 | 1 |
| 100G integrated cable assembly | 2 m | 2 |
| Straight-through SMA cable | SMA–SMA | 8 |
| SFP-to-RJ45 module | SFP-RJ45 | 1 |
| USB 3.0 data cable | USB 3.0–Type-C | 1 |
| TF (microSD) card | 32 GB | 1 |
| Power adapter | 12 V / 8.5 A | 1 |
| China-standard AC power cord | AC 220 V | 1 |

[YunSDR package contents](https://www.yunsdr.com/resource-center/Y790s/specification)

![Y790S unit, FX200, and included accessories such as the test antenna, 100G and SMA cables, TF card, and power supply](assets/y790s-package-contents.png)

*Figure 12. Y790S unit and accessories.*

## Appendix Complex I/Q Sample Rate Calculations

Divide the ADC converter sample rate by the effective RX decimation factor to obtain the complex I/Q sample rate. All rates are in MS/s. A dash indicates an unlisted combination.

| Effective decimation factor | 5000 | 4915.2 | 4800 | 4500 | 4423.68 | 4320 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | — | — | — | — | — | — |
| 4 | 1250.00 | 1228.80 | 1200.00 | 1125.00 | 1105.92 | 1080.00 |
| 5 | 1000.00 | 983.04 | 960.00 | 900.00 | 884.74 | 864.00 |
| 6 | 833.33 | 819.20 | 800.00 | 750.00 | 737.28 | 720.00 |
| 8 | 625.00 | 614.40 | 600.00 | 562.50 | 552.96 | 540.00 |
| 10 | 500.00 | 491.52 | 480.00 | 450.00 | 442.37 | 432.00 |
| 12 | 416.67 | 409.60 | 400.00 | 375.00 | 368.64 | 360.00 |
| 16 | 312.50 | 307.20 | 300.00 | 281.25 | 276.48 | 270.00 |
| 20 | 250.00 | 245.76 | 240.00 | 225.00 | 221.18 | 216.00 |
| 24 | 208.33 | 204.80 | 200.00 | 187.50 | 184.32 | 180.00 |
| 32 | 156.25 | 153.60 | 150.00 | 140.63 | 138.24 | 135.00 |
| 40 | 125.00 | 122.88 | 120.00 | 112.50 | 110.59 | 108.00 |
| 48 | 104.17 | 102.40 | 100.00 | 93.75 | 92.16 | 90.00 |
| 64 | 78.13 | 76.80 | 75.00 | 70.31 | 69.12 | 67.50 |
| 80 | 62.50 | 61.44 | 60.00 | 56.25 | 55.30 | 54.00 |
| 96 | 52.08 | 51.20 | 50.00 | 46.88 | 46.08 | 45.00 |
| 128 | 39.06 | 38.40 | 37.50 | 35.16 | 34.56 | 33.75 |
| 160 | 31.25 | 30.72 | 30.00 | 28.13 | 27.65 | 27.00 |
| 192 | 26.04 | 25.60 | 25.00 | 23.44 | 23.04 | 22.50 |
| 256 | 19.53 | 19.20 | 18.75 | 17.58 | 17.28 | 16.88 |
| 320 | 15.63 | 15.36 | 15.00 | 14.06 | 13.82 | 13.50 |
| 384 | 13.02 | 12.80 | 12.50 | 11.72 | 11.52 | 11.25 |
| 640 | 7.81 | 7.68 | 7.50 | 7.03 | 6.91 | 6.75 |

| Effective decimation factor | 4000 | 3932.16 | 3200 | 3000 | 2880 | 2700 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | — | — | 1066.67 | 1000.00 | 960.00 | 900.00 |
| 4 | 1000.00 | 983.04 | 800.00 | 750.00 | 720.00 | 675.00 |
| 5 | 800.00 | 786.43 | 640.00 | 600.00 | 576.00 | 540.00 |
| 6 | 666.67 | 655.36 | 533.33 | 500.00 | 480.00 | 450.00 |
| 8 | 500.00 | 491.52 | 400.00 | 375.00 | 360.00 | 337.50 |
| 10 | 400.00 | 393.22 | 320.00 | 300.00 | 288.00 | 270.00 |
| 12 | 333.33 | 327.68 | 266.67 | 250.00 | 240.00 | 225.00 |
| 16 | 250.00 | 245.76 | 200.00 | 187.50 | 180.00 | 168.75 |
| 20 | 200.00 | 196.61 | 160.00 | 150.00 | 144.00 | 135.00 |
| 24 | 166.67 | 163.84 | 133.33 | 125.00 | 120.00 | 112.50 |
| 32 | 125.00 | 122.88 | 100.00 | 93.75 | 90.00 | 84.38 |
| 40 | 100.00 | 98.30 | 80.00 | 75.00 | 72.00 | 67.50 |
| 48 | 83.33 | 81.92 | 66.67 | 62.50 | 60.00 | 56.25 |
| 64 | 62.50 | 61.44 | 50.00 | 46.88 | 45.00 | 42.19 |
| 80 | 50.00 | 49.15 | 40.00 | 37.50 | 36.00 | 33.75 |
| 96 | 41.67 | 40.96 | 33.33 | 31.25 | 30.00 | 28.13 |
| 128 | 31.25 | 30.72 | 25.00 | 23.44 | 22.50 | 21.09 |
| 160 | 25.00 | 24.58 | 20.00 | 18.75 | 18.00 | 16.88 |
| 192 | 20.83 | 20.48 | 16.67 | 15.63 | 15.00 | 14.06 |
| 256 | 15.63 | 15.36 | 12.50 | 11.72 | 11.25 | 10.55 |
| 320 | 12.50 | 12.29 | 10.00 | 9.38 | 9.00 | 8.44 |
| 384 | 10.42 | 10.24 | 8.33 | 7.81 | 7.50 | 7.03 |
| 640 | 6.25 | 6.14 | 5.00 | 4.69 | 4.50 | 4.22 |

## Application Examples

- [Y790S Circular Array Direction Finding and Multi-Station Localization](circular-array/README.md)
- [YunSDR Y790S Open 5G Base Station and Programmable UE Test Platform](ocudu-rdma/Y790S_5G_EN.md) · [Watch on YouTube · 2:25](https://www.youtube.com/watch?v=LlCUiyVKJhg)
