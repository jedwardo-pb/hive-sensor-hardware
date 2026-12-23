# Hive Sensor — Hardware

Case and PCB for the battery-powered LoRa **beehive sensor**. This is the
hardware companion to the firmware in the **hive-sensor-v2** project.

The sensor is built around a **Heltec Wireless Stick Lite V3** (ESP32-S3 +
Semtech SX1262), with a **Sensirion SHT3x** temperature/humidity sensor and an
**INMP441** I²S MEMS microphone, powered from a 1S LiPo.

## Contents

```
pcb/
  hive-sensor-pcb-v3b3-oshpark.kicad_pcb   latest board layout (rev v3b.3, OSHPark)
  hive-sensor-pcb-v2-kicad-project.zip     full KiCad project (rev v2: .kicad_pcb/.pro + sources)
  hive-sensor-pcb-v2-gerbers-jlcpcb.zip    fabrication gerbers + drills (rev v2, JLCPCB set)
enclosure/
  hive-sensor-enclosure-v7-no-antenna.3mf  latest enclosure (OrcaSlicer project, ASA)
  hive-sensor-enclosure-base-v4.stl        enclosure base mesh
  hive-sensor-enclosure-lid-v3.stl         enclosure lid mesh
print/
  hive-sensor-carrier-v3b.3-plus-enclosure-v10-oneplate.3mf
                                           final integrated print: carrier plate + enclosure on one plate
  hive-sensor-carrier-plate-v2.2.stl       standalone PCB-carrier plate mesh
```

## PCB

The `v3b.3` board (`pcb/hive-sensor-pcb-v3b3-oshpark.kicad_pcb`) is the latest
layout. A complete, fabrication-ready package — full KiCad project and
JLCPCB-style gerbers/drills — is provided for revision `v2` in the two zips; the
v3b.3 board carries the same design forward with the sensor-side pin changes
used by the firmware's `PCB_V3B` build (SHT on SDA/SCL 33/34, mic on 40/39/38).

Open the `.kicad_pcb` in KiCad 7+. The silkscreen carries a project logo baked
into the layout.

## Case

Print the enclosure in **ASA** (UV/weather resistant for outdoor apiary use).
The `.3mf` files are OrcaSlicer projects with the plate and settings that were
used; the `.stl` meshes are provided for any slicer. The integrated
`...oneplate.3mf` in `print/` lays out the PCB carrier and enclosure together
for a single print job.

## Related projects

- [hive-sensor-v2](https://github.com/jedwardo-pb/hive-sensor-v2) — firmware for this board
- [hive-sensor-monitor](https://github.com/jedwardo-pb/hive-sensor-monitor) — logger, dashboard and receiver firmware
- [format-hive-devices](https://github.com/jedwardo-pb/format-hive-devices) — flash / read ID / RFID-tag provisioning station

## License

Released under the MIT License — see [`LICENSE`](LICENSE). The files include
third-party module footprints (Heltec, Sensirion, InvenSense); those vendors'
own terms apply to their parts.
