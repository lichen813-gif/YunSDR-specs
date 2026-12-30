# YunSDR Y790S Open 5G Base Station and Programmable UE Test Platform

[中文](Y790S_5G_CN.md) · [Case overview](README.md) · [PDF](YunSDR_Y790S_5G_EN.pdf) · [Word](YunSDR_Y790S_5G_EN.docx) · [Watch on YouTube · 2:25](https://www.youtube.com/watch?v=LlCUiyVKJhg)

**OCUDU Split 7.2 | 100G RDMA | Open Baseband Processing | GPU Acceleration Options**

A Y790S radio connects the OCUDU base station to a commercial phone or a programmable UE. Engineers can keep the cell configuration fixed and switch between a Y750S and a second Y790S to study receiver algorithms and burst timing.

![YunSDR Y790S](assets/photo.png)

*Y790S radio. The base station and the UE each use role-specific firmware.*

### From network access to receiver design

OCUDU and the Open5GS core run on one DGX Spark. With a phone attached, the team can observe scheduling and fronthaul timing. With the OpenAirInterface (OAI) programmable UE, engineers can inspect I/Q samples and decoding results.

Both UE configurations completed random access, registration and PDU session setup. Each returned four replies in each direction. The OAI plug-in uses the same libyunsdr interface for channel selection and timed transmission.

## Two radios connect the base station and UE

A Y790S acts as the radio unit (O-RU) and exchanges frequency-domain I/Q with OCUDU. A Y750S or a second Y790S streams time-domain samples to OAI over RDMA. RF cables connect the radios so both directions exercise the RF hardware.

![Cabled RF setup with separate fronthaul and RDMA connections.](assets/system_EN.png)

*Figure 1. The Ethernet labels show link speeds. The downlink tests distinguish UE counter estimates from base station measurements.*

### How the base station divides the work

The DGX Spark hosts the 5G core and the OCUDU base station. On downlink, the radio turns frequency-domain samples into a waveform using an inverse FFT, inserts the cyclic prefix and transmits on schedule. On uplink, it performs the FFT and captures random access signals.

### How the programmable UE schedules a burst

OAI reads 122.88 million complex samples per second per channel. Its radio plug-in sends only active uplink samples and the target timestamp. The FPGA controls transmission and switching, so the host can leave gaps between bursts.

*Timing. A TF1000 supplies 10 MHz and PPS to the base station radio and PTP to the Spark.*

[OCUDU Open Fronthaul](https://docs.ocudu.org/releases/release_notes/)

## Both UE radios reached about 600 Mbps

### The Y750S completed a 30-minute, two-layer downlink test

With a Y790S O-RU and a 1T2R Y750S UE, the link stayed up without late transmissions, underflows, overflows or RX gaps. The sender logged 112,500,005 datagrams. The UE host counted 112,500,004.

![One-minute UDP payload estimates at the Y750S UE host](assets/downlink_EN.png)

*Figure 2. Both tests used n78, 100 MHz, 30 kHz spacing and 273 PRBs. At a 600 Mbps load, we estimated UDP payload from NoPorts counts and 1,200 bytes per packet, cross-checked against tunnel counters. No receiving app measured packet loss.*

A second Y790S with the new dual-model plug-in reached about 600 Mbps over 60 seconds. One late uplink transmission (TX Late) ended the planned 30-minute retest at about 15 min 08 s.

| Test date | UE radio | Datagrams sent | UE host count increase | Completed interval |
| --- | --- | ---: | ---: | ---: |
| 2026-12-26 | Y750S | 112,500,005 | 112,500,004 | 30 min |
| 2026-12-28 | Y790S | 3,750,009 | 3,750,008 | 60 s |

The Y750S run used the earlier plug-in. The Y790S run used the updated plug-in. Multiplying each counter increase by 9,600 payload bits and dividing by the sending interval gives about 600 Mbps in both cases. A one-packet difference in counters does not establish application loss.

### The gNB averaged 657.25 Mbps with a commercial phone

OCUDU logged downlink throughput and rank every second for two hours. The phone ran no measurement app, so the rates below describe the base station.

![Ten-minute averages from the OCUDU base station.](assets/hand_EN.png)

*Figure 3. One handset, band n78, 100 MHz, 4T2R and an 800 Mbps UDP load. Each point covers 600 samples.*

The one-second readings ranged from 445 to 806 Mbps. All 7,200 samples showed rank 2. The O-RU recorded no late fronthaul packets.

## OCUDU and NVIDIA Aerial in the lab

The tested base station uses OCUDU for cell control and scheduling. Split 7.2 divides physical layer work between the host and the radio. A separate NVIDIA Aerial design would let researchers study GPU processing and its timing requirements.

![OCUDU test configuration and Aerial integration concept.](assets/platform_EN.png)

*Figure 4. The upper path was tested. Aerial interoperability with the Y790S remains to be verified.*

### How OCUDU connects the core to the radio

OCUDU is an open-source 5G base station stack. Its central unit (CU) handles connections and user data. The distributed unit (DU) schedules radio resources and runs the upper physical layer. Both run on Spark. DPDK handles fronthaul packets and the Y790S runs the lower physical layer.

For a scheduling experiment, change the resource block allocation while keeping the channel fixed. Compare modulation and coding, retransmissions, late fronthaul packets and receiver throughput.

### How Aerial connects scheduling to the GPU

In the proposed design, OAI sends FAPI scheduling messages over nvIPC. The Aerial L2 adapter maps them to physical layer tasks. The cuPHY driver schedules GPU work, cuPHY performs baseband processing and the fronthaul driver exchanges control and user data with the O-RU.

Start with an RU emulator to check scheduling and latency. Before connecting a radio, verify port mapping, I/Q width, compression, synchronization and timing windows. The reported rates exclude Aerial.

[OCUDU](https://docs.ocudu.org/releases/) · [NVIDIA Aerial](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/overview.html) · [cuBB](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/quickstart_guide/running_cubb-end-to-end.html)

## Five ways to connect to YunSDR

Applications that process time-domain I/Q can use libyunsdr through a radio adapter. Split 7.2 carries frequency-domain I/Q directly to the O-RU over Ethernet.

![Time-domain radio adapters and frequency-domain fronthaul.](assets/printarch_EN.png)

*Figure 5. Solid arrows show tested paths. Dashed arrows show other drivers or integration options.*

### Where each software stack connects

| Software | Interface | Integration path |
| --- | --- | --- |
| Amarisoft | TRX API | A driver such as trx_yunsdr can map radio settings and sample transfers to libyunsdr. |
| OAI | NR UE callbacks | The plug-in passes buffers and transmit times to libyunsdr for the Y750S or Y790S. |
| srsRAN | Radio API | The YunSDR driver maps receive and transmit streams to channel buffers. |
| OCUDU | Split 8 or Split 7.2 | Split 8 needs an SDR adapter. The tested Split 7.2 path uses DPDK and eCPRI. |
| NVIDIA Aerial | GPU PHY | FAPI scheduling messages reach cuBB via nvIPC. The GPU processes physical layer tasks. |

*The 25GbE link describes the OCUDU setup. Aerial and other configurations require separate validation.*

[Amarisoft TRX API](https://tech-academy.amarisoft.com/TRX_API.html) · [OCUDU splits](https://docs.ocudu.org/knowledge_base/glossary/) · [NVIDIA Aerial cuBB](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/quickstart_guide/running_cubb-end-to-end.html)

## How OAI and srsRAN share libyunsdr

OAI uses callbacks. The srsRAN driver manages streams. Both pass channel masks, sample counts, timestamps and buffers to the same C functions, so the radio can use the same capture and playback logic.

![Common C functions for two software stacks.](assets/api_EN.png)

*Figure 6. The OAI test plug-in and the public srsRAN driver use these multi-channel I/Q functions.*

### Add a second receive channel

Allocate another buffer and change the channel mask from 0x01 to 0x03. The read function stays the same. Update the antenna configuration, capability report and decoder to compare one and two downlink layers on the same hardware.

### Schedule uplink bursts while reception continues

In the OAI UE, the plug-in translates the UE timestamp to a target sample time on the radio. The FPGA starts each burst on schedule and handles gaps without zero padding on the host.

| Action | API example | UE behavior over RDMA |
| --- | --- | --- |
| Open | yunsdr_open_device | Select the radio with rdma:0. |
| Configure | yunsdr_uc_configure_timed | Set the channel count and enable timed transmission. |
| Start | yunsdr_uc_arm | Select the start time. |
| Timing | yunsdr_uc_timed_stats | Read burst and expiry counts. |
| Status | yunsdr_get_channel_event | Check for TX underflow or RX overflow. |

*Functions prefixed with yunsdr_uc_ are UC extensions. Check driver support, timestamp units and burst handling when switching to PCIe.*

[OpenAirInterface](https://github.com/v3tech/openairinterface5g) · [srsRAN YunSDR driver](https://github.com/v3tech/srsRAN_Project/tree/yunsdr-rebase/lib/radio/yunsdr) · [GNU Radio](https://github.com/v3tech/gr-yunsdr)

[Y790S product description](../Y790S_Product_Description_EN.md)
