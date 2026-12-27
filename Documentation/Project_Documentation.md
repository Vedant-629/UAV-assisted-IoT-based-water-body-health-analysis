# UAV-Assisted IoT-Based Water Body Health Analysis
## Project Documentation

## 1. Project overview

This project combines solar-powered IoT water-monitoring probes with a UAV platform for deployment, periodic data collection, and aerial visual inspection of water bodies.

Each probe is a floating sensing unit. An ESP32 acquires readings from temperature, total dissolved solids (TDS), pH, and turbidity sensors. A DS3231 real-time clock (RTC) maintains the time and provides alarm interrupts that wake the ESP32 for scheduled sampling. Sensor records are stored locally in the EEPROM associated with the RTC module.

The probe uses four solar panels, a solar charge controller, and a single 18650 Li-ion cell. The ESP32 spends most of its time in deep sleep between scheduled measurements to reduce power consumption.

The project reuses the NIDAR delivery drone as the aerial deployment and collection platform. At scheduled visits, the UAV returns to the water body, collects the locally stored probe readings, and captures aerial imagery. A repurposed smartphone running Linux is used as a companion computer, with its built-in camera providing imagery for photogrammetry.

## 2. Project objectives

- Develop a floating IoT probe for periodic water-body monitoring.
- Measure temperature, TDS, pH, and turbidity.
- Log readings locally to support operation without a continuous connection.
- Use an RTC alarm interrupt to schedule sensor acquisition and wake the ESP32.
- Reduce energy consumption through deep sleep between sampling intervals.
- Harvest solar energy using four panels and a single 18650 Li-ion cell.
- Reuse the NIDAR delivery drone for deploying probes and revisiting them for data retrieval.
- Capture aerial images of the monitored water body and use photogrammetry to create visual reconstructions.

## 3. System overview

The project is organized into four functional subsystems:

1. **Floating probe:** Enclosure, buoyancy, sensor mounting, and solar-panel mounting.
2. **Sensing and logging electronics:** ESP32, water-quality sensors, DS3231 RTC, and EEPROM-backed local storage.
3. **Power subsystem:** Four solar panels, solar charge controller, and one 18650 Li-ion cell.
4. **UAV and imaging subsystem:** Reused NIDAR delivery drone, Linux-enabled smartphone companion computer, camera capture, and photogrammetry.

### 3.1 Functional architecture

```mermaid
flowchart TB
    subgraph PROBE["Floating IoT water probe"]
        PV["4 solar panels"] --> SC["Solar charge controller"] --> BAT["18650 Li-ion cell"]
        BAT --> MCU["ESP32"]
        BAT --> SENSORS["Temperature · TDS<br/>pH · Turbidity sensors"]
        RTC["DS3231 RTC"] -->|"Alarm interrupt"| MCU
        MCU -->|"Sensor acquisition"| SENSORS
        MCU -->|"Timestamped records"| EEPROM["EEPROM associated<br/>with RTC module"]
    end
    subgraph UAV["UAV visit"]
        UAVPLAT["Reused NIDAR delivery drone"]
        HOST["Linux-enabled smartphone<br/>Companion computer"]
        CAM["Built-in camera"]
        PHOT["Photogrammetry processing"]
        UAVPLAT --- HOST
        HOST --> CAM --> PHOT
    end
    MCU <-->|"Probe data collection link<br/>(protocol not specified)"| UAVPLAT
```

This is a functional architecture diagram, not an electrical wiring diagram. It does not specify connector pinout, radio hardware, power rails, or flight-controller configuration.

## 4. Floating probe mechanical design

### 4.1 Enclosure and structure

The probe body was fabricated using PVC foam. It provides a floating platform for the sensing electronics and solar-energy subsystem. The CAD model shows a central electronics compartment and four solar panels distributed around the top surface.

The deployed photographs show the probe floating on the water surface during field testing.

**3D CAD assembly**

![Probe 3D CAD render](../Images/Probe_3D.png)

**Top view**

![Probe top CAD view](../Images/Probe_Top.png)

**Side view**

![Probe side CAD view](../Images/Probe_Side.png)

### 4.2 CAD source

The repository includes the STEP model:

- [Probe.step — downloadable CAD model](../CAD/Probe.step)

The STEP file can be opened in CAD software that supports STEP exchange, such as FreeCAD or Fusion 360. PNG previews are included for quick inspection.

## 5. Water-quality sensing subsystem

The probe measures four water parameters.

| Sensor | Measurement | Purpose |
|---|---|---|
| Temperature sensor | Water temperature | Tracks thermal conditions of the water body |
| TDS sensor | Total dissolved solids estimate | Indicates the concentration of dissolved substances |
| pH sensor | Acidity / alkalinity | Tracks the acid-base condition of the water |
| Turbidity sensor | Optical turbidity estimate | Indicates suspended particles and water clarity |

These measurements provide useful indicators for monitoring water-body conditions. They do not, by themselves, constitute a complete water-quality or potability assessment. Sensor calibration, compensation, placement, and periodic validation against reference instruments are necessary for meaningful comparisons.

### 5.1 Sensor electronics

The ESP32 acts as the central controller for sensor acquisition. It reads the sensors during scheduled sampling windows and stores the resulting measurements with a time reference.

![Probe electronics and sensor assembly](../Images/Probe_Circuit.jpeg)

The current repository does not include exact sensor model numbers, analog-front-end details, ADC resolution, GPIO pin mapping, calibration coefficients, or sensor warm-up timing.

## 6. Timekeeping and scheduled sampling

### 6.1 DS3231 real-time clock

A DS3231 RTC is used to maintain time and schedule wake-up events. Its alarm output is connected to the ESP32 wake-up path so that the microcontroller can remain in deep sleep between scheduled operations.

The probe takes two readings per day. The schedule is maintained by the RTC rather than requiring the ESP32 to remain continuously awake.

### 6.2 RTC alarm and ESP32 wake-up

The sampling cycle is:

1. The ESP32 completes its current sampling and logging operation.
2. The RTC remains active and tracks the time.
3. The ESP32 enters deep sleep.
4. At the programmed alarm time, the RTC asserts its interrupt output.
5. The interrupt wakes the ESP32.
6. The ESP32 reads the water-quality sensors and obtains the timestamp.
7. The new record is written to local non-volatile storage.
8. The next alarm is configured and the ESP32 returns to deep sleep.

The project schedule is two readings per day. Exact sample times and the date/time rule for a UAV collection visit are not included in the current repository.

### 6.3 EEPROM clarification

The DS3231 integrated circuit is a real-time clock with timekeeping registers and programmable alarms. It does **not** contain general-purpose EEPROM for storing an arbitrary history of sensor records. Many commonly available DS3231 breakout modules include a separate EEPROM device, often an AT24C32, on the same module.

The project description refers to storing readings in the EEPROM associated with the DS3231 module. The EEPROM is a separate memory component on the breakout board, not storage inside the DS3231 RTC silicon. The exact memory part should be verified against the hardware revision before specifying its capacity, endurance, or I²C address.

Reference: [Analog Devices DS3231 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ds3231.pdf).

## 7. Local data logging

The probe stores readings locally so that each sampling event does not require a continuously available radio link.

A logical record contains:

- Date and time of sampling.
- Temperature reading.
- TDS reading.
- pH reading.
- Turbidity reading.

The ESP32 writes sampled values to the EEPROM associated with the RTC module. The records remain available for collection during a later UAV visit.

The actual binary or text record format, EEPROM page layout, addressing strategy, rollover handling, and data-integrity checks have not been published in the current repository.

## 8. Solar power and low-power operation

### 8.1 Power architecture

The probe uses four solar panels connected to a solar charging circuit. The charging circuit replenishes a single 18650 Li-ion cell, which powers the ESP32 and sensing electronics.

```text
4 × Solar panels
       |
       v
Solar charge controller
       |
       v
18650 Li-ion cell
       |
       +---- ESP32
       +---- Sensor subsystem
       +---- RTC / logging electronics
```

![Probe prototype showing solar panels and electronics](../Images/Probe_Test_1.jpeg)

### 8.2 Deep-sleep strategy

The ESP32 is not required to run continuously. It wakes for the scheduled sensor measurement, stores the reading, performs any required communication, and returns to deep sleep.

Reducing active time is central to the probe's energy strategy. The RTC remains responsible for timekeeping and raises the alarm interrupt at the next scheduled wake-up time.

### 8.3 Long-duration operating goal

The combination of solar charging and low-power scheduling was intended to support long-term unattended deployment. The project concept aimed to extend operation over a multi-year period without routine manual charging.

Actual operational lifetime depends on:

- Solar panel output and placement.
- Daily sunlight availability and seasonal variation.
- Charging-controller efficiency and quiescent current.
- 18650 cell capacity, age, and temperature.
- ESP32 deep-sleep current and wake-up duration.
- Sensor power-up, stabilization, and measurement time.
- Communication duration and transmit power.
- Battery protection and conversion losses.

No multi-year field-life measurement or full power-budget calculation is included in the current repository. The multi-year statement should therefore be treated as a design target, not a verified service-life result.

## 9. UAV-assisted probe deployment and data collection

### 9.1 Reusing the NIDAR delivery drone

The project reused the custom NIDAR delivery-drone platform as the UAV component. The aircraft was adapted from its delivery role to support deployment of water-monitoring probes and periodic visits to collect stored measurements.

This reuse reduced the need to build a separate aerial platform for the water-monitoring project.

### 9.2 Deployment workflow

1. The probe is prepared with its sensing electronics, battery, and solar charging system.
2. The probe is carried to the target water body using the UAV.
3. The probe is released and floats on the water surface.
4. The probe performs scheduled measurements and stores them locally.
5. On a planned collection visit, the UAV returns to the water body.
6. The probe transfers its stored records to the UAV-side host.
7. The UAV performs an aerial visual survey of the water body.
8. The aircraft returns after the inspection and data-collection operation.

The repository includes video evidence of the probe deployment:

- [Probe deployment video](../Images/Probe_Drop.mp4)
- [Probe drop-test video](../Images/Probe_Drop_Test.mp4)

### 9.3 Data-transfer interface

The probe communicates with a host during a UAV visit and transfers its locally stored data. The exact wireless technology, radio module, frequency, protocol, authentication method, and data framing are not documented in the current repository. These should be added from the actual implementation rather than inferred.

## 10. Smartphone-based companion computer and photogrammetry

### 10.1 Repurposed smartphone

An older smartphone was repurposed by installing Linux. In this project, it served as the UAV's companion-computing device and provided access to its built-in camera.

The approach reused an existing smartphone rather than adding a separate camera and companion-computer payload.

### 10.2 Aerial image capture

During a UAV visit, the smartphone camera was used to capture images of the water body. These images formed the input to a photogrammetry workflow.

For photogrammetric processing, a set of images with sufficient overlap and consistent visual features is generally needed. The current repository does not specify the capture interval, camera orientation, overlap percentage, focal calibration, flight altitude, or image geotagging procedure.

### 10.3 Photogrammetric output

The captured images were used to create photogrammetric visual output of the water body. This provides a spatial visual record that complements the point measurements collected by the IoT probes.

The repository now includes a photogrammetry image output. It appears as a stitched, top-down composite of the monitored water body and its surrounding shoreline. The image documents the visual-mapping stage and shows the coverage of the captured scene.

![Photogrammetry map output](../Images/Photogrametry_Map.png)

The image itself does not provide a scale bar, coordinate reference system, ground-control-point information, or reconstruction-error metrics. It should therefore be treated as a visual reconstruction result, not as a validated, survey-grade georeferenced map. The exact photogrammetry software, Linux distribution, processing settings, camera calibration, image overlap, point-cloud or mesh format, and reconstruction accuracy are not currently documented.

## 11. Field deployment and prototype media

**Probe deployed on the water body**

![Probe deployed on water](../Images/Probe_Deployed_1.jpeg)

**Second deployment view**

![Second view of deployed probe](../Images/Probe_Deployed_2.jpeg)

**Probe prototype and electronics**

![Probe prototype test photograph](../Images/Probe_Test_2.jpeg)

The photographs provide a visual record of the probe prototype, solar-panel placement, electronics compartment, and deployment on the water surface.

## 12. Current repository contents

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

The repository currently contains the STEP CAD model, CAD preview renders, circuit and prototype photographs, deployment photographs, deployment videos, a photogrammetry map image, and a project-presentation PDF export. It does not include the ESP32 firmware, sensor calibration files, EEPROM record format, solar power budget, probe-to-UAV communication source, Linux smartphone setup, photogrammetry project files, or the original editable presentation source. The presentation is stored in the repository as a PDF export at [Documentation_PPT.pdf](Documentation_PPT.pdf).

## 13. Future development

- Publish the ESP32 firmware, scheduled sampling logic, deep-sleep configuration, and RTC alarm setup.
- Identify the exact RTC breakout and EEPROM part number.
- Add sensor model numbers, wiring diagram, pin mapping, and calibration procedures.
- Document solar panel ratings, charge-controller model, cell specification, and measured energy budget.
- Measure probe current consumption in sleep, sampling, and data-transfer states.
- Characterize solar recharge and battery autonomy under realistic outdoor conditions.
- Publish the probe-to-UAV data-transfer protocol and receiving-host software.
- Document the drone payload interface and repeatable deployment procedure.
- Record smartphone model, Linux distribution, camera configuration, and photogrammetry toolchain.
- Publish sample datasets and photogrammetric outputs with georeferencing and accuracy information.
- Perform long-duration field trials to validate the intended maintenance interval and service life.

## 14. Safety and data interpretation

This project is an engineering prototype. Its sensor readings should not be treated as certified laboratory measurements or proof of drinking-water safety. Sensors require calibration and periodic validation, and environmental measurements should be interpreted with appropriate reference methods.

The floating enclosure must be checked for water ingress, stability, solar-panel attachment, and long-term material degradation. The Li-ion cell and charging circuit require suitable protection against overcharge, over-discharge, short circuit, and water exposure.

UAV operations near water must be conducted in a controlled area, with suitable flight planning, payload retention, recovery provisions, and compliance with applicable aviation requirements.
