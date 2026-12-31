# ADTi 26MP 26S V2 Surveyor Lite Mapping Camera

The ADTi 26S V2 is an ADTi self-developed 26 MP APS-C camera module using a Sony IMX571 back-illuminated sensor, drive control circuit and image processing algorithm, with a Socionext Milbeaut imaging processor. ADTi can open the SDK control protocol to users. It uses customized surveying/mapping lenses and a customized mechanical global intermirror shutter.

## Highlights

- APS-C Sony CMOS back-illuminated sensor (IMX571), 26.1 MP
- Mechanical shutter with fixed-focus lenses (16 / 25 / 35 mm, f/5.6)
- Built-in multi-interface hot shoe output for PPK
- Direct geotagging with Pixhawk — requires the ADTi POS & CTRL Module (purchased separately)
- Full aluminum structure; 110 g with lens
- Recommended shutter interval: 1.0 s per capture

## Key data

| Item | Value |
| --- | --- |
| Power | 12–28 V DC |
| Dimensions | 68.8 × 48.5 × 62.5 mm |
| Weight | 110 g with lens (aluminum case) |

Full data: [Camera specifications](specifications/adti-26s-v2-specifications.md)

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- MAVLink control and triggering via the ADTi POS/CONTROL module

Set parameters with ADTi Camera Assistant, or in QGroundControl via the POS/CONTROL module.

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-26s-v2-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Product information, options and purchasing are maintained on the
ADTi website: [ADTi 26MP 26S V2 Surveyor Lite Mapping Camera](https://www.adti.camera/products/adti-26mp-26s-v2-surveyor-lite-drone-mapping-cameras)

## Power warning

Power the camera from a clean 12–28 V DC supply; do not exceed the
rated range. Avoid noisy, unregulated wall AC-DC adapters; use a
low-noise supply or the aircraft power system.

[Documentation history](CHANGELOG.md)
