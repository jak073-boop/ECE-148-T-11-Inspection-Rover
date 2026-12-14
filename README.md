# GPS Inspection Rover (ECE/MAE 148, Team 11)

UC San Diego · MAE/ECE 148 Autonomous Vehicles · Fall 2026 · Team of 4

A 1/10-scale autonomous car that drives a recorded RTK GPS lap at night, stops at each checkpoint, finds an LED status board with a pan/tilt camera, reads which LED is lit, and reports faults by email, on a live dashboard and in an end-of-lap report.

This page covers **my part of the project: the power system, the electrical debugging and the system integration.** The full team code is in the team repository (link coming).

![The rover](docs/images/rover_side.jpg)

## Demo

<!-- Final demo video link goes here -->

## What I did

- **Power system.** Designed and wired the power distribution before assembly: one 4S LiPo through an anti-spark switch and XT-60/XT-30 splitters to the VESC (drive), the servo board and three 5 V DC-DC converters (Pi 5, USB hub, turret). Drew the wiring diagram below and checked the wiring with a multimeter.
- **USB dropouts.** Traced USB devices dropping out at camera start-up to the Pi 5's 600 mA USB current limit when it runs from a DC-DC converter. Moved the high-current USB devices to a 5 A powered hub and kept only the low-current devices (VESC, controller dongle, turret XIAO) on the Pi's own ports.
- **LED reader.** Wrote the OpenCV HSV reader that names the lit LED inside the board crop from YOLO. Brightness (V ≥ 200) decides on or off. The colour is read from the saturated glow ring around the bright spot, because the centre of a lit LED blows out to white. A wrap-around median hue keeps red (hues near both 0 and 179) from being misread as blue. Also tuned a fixed camera exposure so unlit LEDs weren't read as lit. As part of the full pipeline, it read 97.7% of test-set LED colours correctly.
- **Integration.** Co-integrated DonkeyCar GPS driving with the ROS 2 inspection nodes over a UDP bridge, then night-tested and debugged the full system on the car.
- **Final presentation.** Presented the power and sensors, promised-vs-delivered and perception-problems slides.

## Power and wiring

![Wiring diagram](docs/images/wiring_diagram.png)

*My hand-drawn wiring diagram.*

| Line | Meaning |
|---|---|
| Red, thick | Battery power (4S LiPo): anti-spark switch → XT-60 Y-splitter → VESC |
| Blue, thick (top) | XT-60 to XT-30 adapter |
| Green, thick | XT-30 battery splits to the servo board and the three 5 V converters |
| Black | 5 V power and USB cables (converters, Pi 5, USB hub, GPS, LiDAR, dongle) |
| Blue, thick (bottom) | OAK-D Lite USB cable to the USB hub |
| Purple | USB from the Pi 5 to the turret XIAO ESP32-S3 |
| Red, thin | 5 V from the third converter to the L298N and the tilt servo |
| Blue, thin | XIAO control signals to the L298N |
| Green, thin | L298N outputs to the NEMA 17 coils (coil 1: OUT1–2, coil 2: OUT3–4) |
| Orange / brown | Tilt servo signal / ground |

| 5 V converter | Powers |
|---|---|
| 1 | Raspberry Pi 5 |
| 2 | Powered USB hub (OAK-D Lite camera, RTK GPS, LiDAR) |
| 3 | Turret: L298N driver for the NEMA 17 pan stepper, and the tilt servo (the XIAO ESP32-S3 is powered over USB from the Pi 5) |

Current estimates noted on the diagram, used to split the loads:

| Device | Current |
|---|---|
| OAK-D Lite camera | 0.5–0.9 A, 1.2–1.5 A under heavy load |
| LiDAR | 0.3 A at start-up, 0.18 A running |
| NEMA 17 stepper | about 0.8 A |
| Tilt servo | 0.4 A |

The Pi 5 allows only 600 mA in total across its USB ports by default when it isn't on its official 5 A supply (1.6 A with the higher setting). The camera alone can draw more than that, which is why it goes through the powered hub.

## The rover

<p>
<img src="docs/images/rover_top_open.jpg" alt="Electronics with the top deck folded back" width="400">
<img src="docs/images/night_checkpoint.jpg" alt="Rover at a checkpoint at night next to an LED status board" width="300">
</p>

*Left: top deck folded back, with the NEMA 17 pan stepper and L298N driver on the top deck and the USB hub and Pi 5 on the lower deck. Right: at a checkpoint during a night run, next to an LED status board.*

| Part | Role |
|---|---|
| Raspberry Pi 5 | Runs DonkeyCar (driving), the ROS 2 inspection nodes and mission control |
| RTK GPS | Lap following and checkpoint stops (1 Hz) |
| OAK-D Lite on a pan/tilt turret | Finds the LED board (YOLOv8n running on the camera) |
| LD19 LiDAR | Obstacle stop |
| XIAO ESP32-S3 + L298N + NEMA 17, 5 V servo | Turret pan (360°) and tilt |
| VESC | Drive motor |

## Team results (final night run, Dec 9 2026)

- One full RTK lap with stops at all 4 checkpoints, within about 0.5–1 m of each saved point.
- All 4 boards found and read correctly at night: red, yellow, green and blue.
- A fault email with a camera photo for every fault, plus an end-of-lap report.
- LiDAR obstacle stop: stopped for an object 0.8 m ahead, waited until it was clear, then drove on.

## Team

Kelvin Kau, Aarush Rai Shankar, Ishani Srinivasan, Jacob Kim
