# UAV-Assisted IoT-Based Water Body Health Analysis

A distributed environmental-monitoring system combining solar-powered floating IoT probes with a UAV platform for probe deployment, periodic data collection, and aerial visual inspection. Each probe measures key water-quality parameters, stores readings locally, and sleeps between scheduled samples. The project reuses the NIDAR delivery drone and a repurposed Linux-enabled smartphone for UAV-side data collection and camera-based photogrammetry.

<p align="center">
  <img src="Images/Probe_Deployed_1.jpeg" alt="Solar-powered water monitoring probe deployed on a water body" width="82%">
</p>

## Project overview

The project explores a low-maintenance approach to monitoring water bodies. Each floating probe uses an ESP32 to acquire temperature, total dissolved solids (TDS), pH, and turbidity readings. A DS3231 real-time clock (RTC) maintains time and generates alarm interrupts to wake the ESP32 for scheduled sensing. Readings are buffered locally in the EEPROM associated with the RTC module and transferred during a later UAV visit.

The probe is powered by a single 18650 Li-ion cell, charged through a solar charging circuit connected to four panels mounted on the enclosure. Between scheduled operations, the ESP32 enters deep sleep to reduce average power consumption.

The project reuses the NIDAR delivery drone to deploy probes and revisit the monitoring area. A previously used smartphone, running Linux, acts as the UAV companion computer. Its built-in camera captures aerial imagery for a photogrammetry workflow.

## System highlights

- Floating probe enclosure made from PVC foam.
- Four solar panels and a solar charge controller.
- Single 18650 Li-ion energy-storage cell.
- ESP32-based sensor acquisition, data logging, and low-power operation.
- Temperature, TDS, pH, and turbidity sensing.
- DS3231 RTC alarm-interrupt scheduling.
- Local data logging to the EEPROM associated with the RTC module.
- Two sensor readings per day, followed by ESP32 deep sleep.
- Reuse of the NIDAR delivery drone for probe deployment and data-collection visits.
- Repurposed Linux-enabled smartphone as the UAV companion computer.
- Smartphone camera imagery used for photogrammetry and visual mapping.

## System architecture

```mermaid
flowchart TB
    subgraph PROBE["Solar-powered floating IoT probe"]
        SOLAR["4 solar panels"] --> CHARGER["Solar charge controller"] --> CELL["18650 Li-ion cell"]
        CELL --> ESP["ESP32<br/>Sampling, logging, sleep"]
        CELL --> SENSORS["Temperature · TDS<br/>pH · Turbidity sensors"]
        RTC["DS3231 RTC<br/>Timekeeping and alarm"] -->|"Alarm interrupt"| ESP
        ESP -->|"Acquire readings"| SENSORS
        ESP -->|"Timestamped records"| MEM["EEPROM associated<br/>with RTC module"]
    end
    subgraph UAV["UAV inspection and collection platform"]
        DRONE["Reused NIDAR delivery drone"]
        PHONE["Linux-enabled smartphone<br/>Companion computer"]
        CAMERA["Built-in camera"]
        PHOTO["Photogrammetry workflow"]
        DRONE --- PHONE
        PHONE --> CAMERA --> PHOTO
    end
    ESP <-->|"Probe data exchange"| DRONE
```

The diagram shows functional roles rather than electrical wiring. The exact probe-to-drone radio, host interface, and smartphone-to-flight-controller connection are not specified in the current repository.

## Probe specifications

| Subsystem | Implementation |
|---|---|
| Probe type | Floating water-monitoring probe |
| Enclosure / float body | PVC foam |
| Solar generation | 4 solar panels |
| Energy storage | 1 × 18650 Li-ion cell |
| Charging | Solar charge controller |
| Controller | ESP32 |
| Temperature measurement | Temperature sensor |
| Dissolved-solids indicator | TDS sensor |
| Acidity / alkalinity indicator | pH sensor |
| Optical water-clarity indicator | Turbidity sensor |
| Timekeeping | DS3231 RTC |
| Local data storage | EEPROM associated with the RTC module |
| Sampling schedule | 2 readings per day |
| Low-power mode | ESP32 deep sleep |
| Wake-up mechanism | RTC alarm interrupt |

**RTC memory clarification:** The DS3231 chip provides real-time clock and alarm functions; it does not contain general-purpose EEPROM for storing an arbitrary history of sensor readings. Many DS3231 breakout boards include a separate EEPROM device alongside the RTC. The project uses the EEPROM associated with its RTC module. The exact EEPROM part number should be confirmed from the module revision before naming its capacity or model. See the [DS3231 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ds3231.pdf).

## Probe design and construction

<p align="center">
  <img src="Images/Probe_3D.png" alt="3D CAD render of the floating water monitoring probe" width="70%">
</p>

The probe uses a PVC-foam floating body with four solar panels around a central electronics compartment.

- [Top CAD view](Images/Probe_Top.png)
- [Side CAD view](Images/Probe_Side.png)
- [Download the STEP model](CAD/Probe.step)

## Sensor electronics

<p align="center">
  <img src="Images/Probe_Circuit.jpeg" alt="Water probe sensor and controller electronics" width="85%">
</p>

The ESP32 reads temperature, TDS, pH, and turbidity sensors. The RTC supplies the time reference used to timestamp records and schedule wake-up events. Sensor readings are written to the module's associated EEPROM for retrieval during a later UAV visit.

Exact sensor models, calibration constants, pin mappings, and sensor warm-up timing are not currently included in the repository.

## Energy management and sampling schedule

Four solar panels feed a solar charge controller that charges the 18650 cell. The ESP32 spends most of its time in deep sleep and wakes on the DS3231 alarm interrupt for scheduled measurements.

1. The RTC tracks time while the ESP32 is asleep.
2. An alarm interrupt wakes the ESP32 for a scheduled sample.
3. The ESP32 reads all four water-quality sensors.
4. The reading and timestamp are stored in local EEPROM.
5. The ESP32 returns to deep sleep until the next scheduled wake-up.

Two readings are taken per day. Solar charging and low-power scheduling were intended to support long-duration unattended operation. Actual service life depends on panel output, sunlight, charging losses, battery capacity and ageing, sensor active time, and communication energy. Multi-year operation should be treated as a design goal unless supported by long-term field measurements.

## UAV-assisted deployment and data collection

The custom NIDAR delivery drone was reused as the aerial platform. It carries the probe to the monitoring location and returns for scheduled data-collection visits. At a collection visit, the stored sensor records are transferred from the probe to the UAV-side host. The exact data-transfer protocol is not documented in this repository.

<p align="center">
  <img src="Images/Probe_Deployed_2.jpeg" alt="Floating probe on the water surface" width="82%">
</p>

Deployment videos:
- [Probe deployment video](Images/Probe_Drop.mp4)
- [Probe drop-test video](Images/Probe_Drop_Test.mp4)

## UAV imaging and photogrammetry

An older smartphone was repurposed by installing Linux, allowing it to serve as a companion-computing device on the UAV. Its built-in camera captured aerial images of the water body for photogrammetric processing.

<p align="center">
  <img src="Images/Probe_Deployed_1.jpeg" alt="Water body and deployed floating probe" width="82%">
</p>

The smartphone-based approach reused existing hardware instead of adding a separate camera-computing payload. The current repository does not specify the smartphone model, Linux distribution, photogrammetry software, camera settings, image overlap, or reconstruction accuracy.

**Photogrammetry output**

<p align="center">
  <img src="Images/Photogrametry_Map.png" alt="Photogrammetric top-down mosaic of the monitored water body" width="95%">
</p>

The uploaded result is a stitched, top-down visual composite showing the water surface and surrounding shoreline. It provides a visual record of the aerial imaging and photogrammetry stage. The image itself does not show a scale, coordinate reference system, ground-control points, or accuracy information, so it is presented as a visual reconstruction rather than a validated survey map.

## Repository contents

```text
UAV-assisted-IoT-based-water-body-health-analysis/
├── CAD/
│   └── Probe.step
├── Documentation/
│   ├── Documentation_PPT.pdf
│   ├── README.md
│   └── Project_Documentation.md
├── Images/
│   ├── Probe_3D.png
│   ├── Probe_Circuit.jpeg
│   ├── Probe_Deployed_1.jpeg
│   ├── Probe_Deployed_2.jpeg
│   ├── Probe_Drop.mp4
│   ├── Probe_Drop_Test.mp4
│   ├── Photogrametry_Map.png
│   ├── Probe_Side.png
│   ├── Probe_Test_1.jpeg
│   ├── Probe_Test_2.jpeg
│   └── Probe_Top.png
├── LICENSE
└── README.md
```

## Detailed documentation

See **[Documentation/Project_Documentation.md](Documentation/Project_Documentation.md)** for system design, sensor acquisition, RTC scheduling, EEPROM logging, power strategy, UAV integration, and photogrammetry workflow.



## Project presentation

The accompanying project presentation is available as a PDF export: [Documentation/Documentation_PPT.pdf](Documentation/Documentation_PPT.pdf).

## Current repository scope

The repository contains the STEP model, CAD renders, circuit and prototype photographs, deployment photographs, deployment videos, the photogrammetry map image, and the accompanying presentation PDF. It does not currently include the ESP32 firmware, sensor calibration data, EEPROM data format, solar power budget, wireless communication implementation, Linux smartphone setup, photogrammetry scripts, or adapted UAV companion-computer software.

## Future development

- Publish ESP32 firmware, RTC alarm configuration, and EEPROM record format.
- Document the exact RTC breakout and EEPROM part number.
- Add sensor calibration procedures and repeatability measurements.
- Characterize solar charging, battery autonomy, and low-light operation.
- Document the wireless data-transfer protocol and UAV-side host software.
- Publish the smartphone Linux setup and photogrammetry workflow.
- Add georeferenced outputs and quantitative reconstruction accuracy.
- Validate unattended service life through long-duration field measurements.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
