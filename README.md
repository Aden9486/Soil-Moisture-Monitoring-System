# Soil Moisture Detection and Alarm System

## Project overview

This repository documents a standalone soil-moisture detection and alarm kit. A two-prong soil probe is connected to a small sensor-control module. The circuit uses a buzzer to provide an audible indication when the soil is dry.

The kit shown in the project photograph is a pre-assembled circuit. It does **not** contain an Arduino UNO, and this repository therefore does not include an Arduino sketch or claim that the project is Arduino-based.

## Components visible in the kit

- Two-prong soil-moisture probe
- Sensor-control module (exact model not confirmed)
- Buzzer
- 9V battery
- Inline switch
- Connecting wires

See [`Components.txt`](Components.txt) for the component list.

## Observed operation

1. The soil probe is placed in the soil.
2. The sensor circuit responds to the soil condition.
3. In the test reported for this project, the buzzer sounds when the probe is placed in dry soil.

Only the dry-soil buzzer response has been recorded here. Add the result of a separate wet-soil test after checking it on your kit; do not assume the buzzer's wet-soil behaviour without testing.

## Project photograph

![Photograph of the soil moisture detection and alarm kit](Images/project-overview.jpg)

## Test record

| Test | Observed result |
|---|---|
| Probe placed in dry soil | Buzzer sounds |
| Probe placed in wet soil | Not recorded yet |

## Scope and limitations

- This is a standalone sensor-and-buzzer circuit, based on the hardware visible in the supplied photograph.
- No Arduino UNO or other programmable controller is visible in the photograph.
- No source code, circuit schematic, exact module model, or verified pin-by-pin wiring information has been provided.
- This repository documents the kit as received and the behaviour observed by its owner. It does not claim that the owner designed or programmed the original circuit.

## How to extend this documentation

If you later identify the sensor module model or obtain a circuit diagram from the seller, add that verified information here. You can also add clear photographs of the wet-soil test and the complete working setup.

## Repository contents

```text
Soil-Moisture-Monitoring-System/
├── Images/
│   └── project-overview.jpg
├── Components.txt
├── Test-Observations.md
└── README.md
```
