# Y790S Circular Array Direction Finding and Multi-Station Localization

[Topic Home](README.md) · [中文](Y790S_Circular_Array_Direction_Finding_CN.md) · [Y790S Product Description](../Y790S_Product_Description_EN.md)

[Watch the English Video on YouTube (4:25)](https://www.youtube.com/watch?v=_pOdVKgoUig) · English narration, Chinese and English subtitles

This distributed, ground-based system passively locates RF emitters. Each station displays the received spectrum and waterfall and estimates signal azimuth and elevation. In a multi-station deployment, the central application combines those bearings with surveyed station positions and installation orientations. It estimates the emitter's three-dimensional position and displays it on a map.

## Station Hardware

| Component | Function |
| --- | --- |
| Eight-element Vivaldi circular array | Samples the incident wave at eight positions around the array for direction finding |
| Eight-channel RF filter bank | Filters each antenna output before reception |
| Y790S software-defined radio | Acquires eight receive channels and supplies complex I/Q samples to the station host |
| Station host, rack, tripod, and power supply | Support local acquisition, direction finding, status reporting, and independent field deployment |

![Vivaldi circular array and acquisition rack deployed in the field](assets/field-deployment.jpg)

## Signal Chain and Algorithms

```mermaid
flowchart TD
    A["Eight-element Vivaldi circular array"] --> B["Eight-channel RF filter bank"]
    B --> C["Y790S eight-channel I/Q acquisition"]
    C --> D["Channel amplitude and phase compensation"]
    D --> E["Covariance estimation and SVD"]
    E --> F["2D MUSIC spectrum search"]
    F --> G["Station azimuth and elevation"]
    G --> H["Central multi-station AOA solver"]
    K["Station positions and orientations"] --> H
    H --> I["Position estimate and map display"]
```

1. **Eight-channel amplitude and phase calibration.** The station applies complex calibration coefficients to the I/Q data to reduce the effects of channel mismatch on the array response.
2. **Noise subspace estimation.** The processor estimates the spatial covariance matrix from simultaneous I/Q snapshots and uses singular value decomposition (SVD) to extract the noise subspace.
3. **Two-dimensional MUSIC search.** The processor evaluates how the circular-array steering vectors project onto the noise subspace across an azimuth and elevation grid. The peaks of the MUSIC pseudospectrum identify the estimated arrival directions.
4. **Multi-station angle-of-arrival (AOA) localization.** Surveyed positions and installation orientations transform each station bearing into a ray in a common east-north-up (ENU) frame. For two stations, the solver finds the closest points on the bearing rays and uses their midpoint as the position estimate, then converts it to geographic coordinates.

## Software and Live Interfaces

| Module | Environment | Function |
| --- | --- | --- |
| Station application | Windows x64, Qt 6.5.3, YunSDR device interface | Configure channels and sampling, display spectrum and waterfall, record and replay I/Q, and report bearing estimates |
| Central application | Windows x64, Qt 6.5.3, WebSocket and JSON for station communication | Manage stations, send acquisition commands, monitor spectra and status, and solve and display emitter positions |
| Algorithms and offline tools | Python 3.11, NumPy, SciPy, MATLAB | Calibrate the receive channels, estimate bearings, and analyze recorded data |

![Recorded central application with live spectrum, waterfall, and station table](assets/control-software.jpg)

![Recorded station application with device settings and local spectrum and waterfall](assets/station-software.jpg)

## Field Demonstration and Localization Results

In the three-station demonstration, each station estimated its bearing independently and the central application combined the bearings to solve for position. In the AOA top view, the black star marks the reference position and the green star marks the estimate.

![Three-station AOA top view with bearing rays, reference position, and estimated position](assets/three-station-aoa.png)

The two-station field trials used a 2450 MHz acquisition center frequency and a 10 MHz signal bandwidth. Each position estimate was compared with its corresponding reference position.

| Two-station trial | Approx. 100 m | Approx. 1 km |
| --- | ---: | ---: |
| Station baseline | 15 m | 280 m |
| Sample count | 7 | 6 |
| 3D localization RMSE | 3.29 m | 31.82 m |

**Calculation method.** The error for each sample is the three-dimensional Euclidean distance between the estimated and reference positions. RMSE is the square root of the arithmetic mean of the squared errors. In the approximately 100 m trial, one reference point was less than 100 m from both stations. The remaining six samples yield an RMSE of 3.26 m. The table applies to the listed field deployments and test conditions.
