# GPS Inspection Rover (ECE/MAE 148, Team 11)

UC San Diego · MAE/ECE 148 Autonomous Vehicles · Fall 2026 · Team of 4

A 1/10-scale autonomous car that drives a recorded RTK GPS lap at night, stops at each checkpoint, finds an LED status board with a pan/tilt camera, reads which LED is lit, and reports faults by email, on a live dashboard and in an end-of-lap report.

This page covers my part of the project: the ROS 2 inspection side and the system integration, the power system and electrical debugging, and the LED reader. The full team code is in the team repository: https://github.com/UCSD-Silberman-Classes-and-Projects/UCSD-ECEMAE148-FALL_26-Final_Project-11

![The rover](docs/images/rover_side.jpg)

## Demo

https://youtu.be/jI2VPZzATx0

Team results (final night run, Dec 9 2026):
- One full RTK lap with stops at all 4 checkpoints, within about 0.5-1 m of each saved point.
- All 4 boards found and read correctly at night: red, yellow, green and blue.
- A fault email with a camera photo for every fault, plus an end-of-lap report.
- LiDAR obstacle stop: stopped for an object 0.8 m ahead, waited until it was clear, then drove on.

## Contributions

- **Power system.** Designed and wired the power distribution before assembly: one 4S LiPo through an anti-spark switch and XT-60/XT-30 splitters to the VESC (drive), the servo board and three 5 V DC-DC converters (Pi 5, USB hub, turret). Drew the wiring diagram below and checked the wiring with a multimeter.
- **USB dropouts.** USB devices were dropping out when the camera started. It worked with the camera plugged straight into the Pi, and the Pi's log showed port 3 on the USB hub failing over and over, even when empty, so the most likely cause was a bad hub port. Stopped using that port and ran the camera from a working one. The hub has its own 5 A supply, and only the low-current devices (VESC, controller dongle, turret XIAO) are on the Pi's own ports.
- **ROS 2 and integration.** Planned how the system is split: DonkeyCar keeps the GPS driving, and the inspection (turret, camera, LED reading) runs as ROS 2 nodes in a Docker container, joined by a UDP bridge. Integrated and tested on the two ROS 2 packages (checkpoint_bridge and inspector), the turret firmware on the XIAO ESP32-S3, and the scripts that build the packages in the container and start the whole system. Tested and debugged all of it on the car, at night and in daylight.
- **LED reader.** Built the OpenCV HSV reader that names the lit LED inside the board crop from YOLO. Brightness (V >= 200) decides on or off. The colour is read from the saturated glow ring around the bright spot, because the centre of a lit LED blows out to white. A wrap-around median hue keeps red (hues near both 0 and 179) from being misread as blue. As part of the full pipeline, it read 97.7% of test-set LED colours correctly.
- **Final presentation.** Presented the power and sensors, promised-vs-delivered and perception-problems slides.

## Power and wiring

![Full wiring diagram](docs/images/wiring_full_v2.png)

*Full layout: every wire, with pin names at both ends. Editable source: [docs/rover_wiring_full.drawio](docs/rover_wiring_full.drawio) (opens in diagrams.net).*

| 5 V converter | Part | Powers | Load |
|---|---|---|---|
| #1 | Luobannm buck: 6-24 V in, 5.1 V out, 16 A max | Raspberry Pi 5 + AI HAT, and the devices on its own USB ports (VESC, controller dongle, turret XIAO) | under 5 A |
| #2 | Luobannm buck: 6-24 V in, 5.1 V out, 16 A max | Powered USB hub: OAK-D Lite camera, RTK GPS, LiDAR | about 0.7-1.8 A + GPS |
| #3 | SoloGood UBEC: 5.5-35 V in, 5.25 V out, 5 A continuous | Turret: L298N motor supply (VS) and the tilt servo | about 3.5 A (estimate) |

Current estimates noted on the diagram:

| Device | Current |
|---|---|
| OAK-D Lite camera | 0.5-0.9 A, 1.2-1.5 A under heavy load |
| LiDAR | 0.3 A at start-up, 0.18 A running |
| NEMA 17 stepper | about 3 A for both coils (estimate, likely a 17HS4401 at 1.5 ohms per coil) |
| Tilt servo | 0.4 A |

The Pi 5 allows only 600 mA in total across its USB ports unless its power supply tells it, over USB-C, that it can deliver 5 A. The official Pi supply does this; a plain buck converter can't, even one rated for 16 A. With the max-current setting the limit is 1.6 A. The camera can need more than the 600 mA default, so it was planned on the separately powered hub.

The turret could pass its converter's 5 A if the tilt servo stalls (up to about 2.5 A) while the stepper is on. The firmware stops the servo before its upper stop and turns both motors off between checkpoints. The stepper's exact model wasn't recorded, so next time: measure the coil first and use a bigger converter.

### Original sketch

![Original wiring sketch](docs/images/wiring_diagram.png)

*hand-drawn wiring sketch table*

| Line | Meaning |
|---|---|
| Red, thick | Battery power (4S LiPo): anti-spark switch -> XT-60 Y-splitter -> VESC |
| Blue, thick (top) | XT-60 to XT-30 adapter |
| Green, thick | XT-30 battery splits to the servo board and the three 5 V converters |
| Black | 5 V power and USB cables (converters, Pi 5, USB hub, GPS, LiDAR, dongle) |
| Blue, thick (bottom) | OAK-D Lite USB cable to the USB hub |
| Purple | USB from the Pi 5 to the turret XIAO ESP32-S3 |
| Red, thin | 5 V from the third converter to the L298N and the tilt servo |
| Blue, thin | XIAO control signals to the L298N |
| Green, thin | L298N outputs to the NEMA 17 coils (coil 1: OUT1-2, coil 2: OUT3-4) |
| Orange / brown | Tilt servo signal / ground |

## ROS 2 and integration

DonkeyCar already drove the GPS lap well, so we kept driving there and put the inspection in ROS 2, where the turret, camera and reporting could be separate pieces. A small UDP bridge connects the two.

```mermaid
flowchart LR
    subgraph DC["DonkeyCar (Pi 5)"]
        GPS["RTK GPS lap<br/>gps_predict"] --> CP["checkpoint_stop"]
    end
    subgraph ROS["ROS 2 (Docker container)"]
        BR["checkpoint_bridge"] -->|"/checkpoint/arrived"| IN["inspector_node<br/>scanner + turret"]
        IN -->|"/checkpoint/scan_result"| BR
    end
    CP -->|"UDP 5600: ARRIVED cp, pan, tilt, dist"| BR
    BR -->|"UDP 5601: DONE cp"| CP
    IN <-->|"USB serial: HOME, PAN, TILT"| XIAO["XIAO ESP32-S3<br/>turret firmware"]
    IN ---|"USB: camera frames"| CAM["OAK-D Lite<br/>YOLO + LED reader"]
    BR -->|"HTTP POST"| MC["Mission control<br/>dashboard, email, lap report"]
    CP -.->|"UDP 5602: position"| MC
```

One checkpoint, step by step:

1. DonkeyCar reaches a saved GPS checkpoint, stops, works out where the board should be, and sends `ARRIVED` with the turret aim over UDP.
2. The bridge publishes it on `/checkpoint/arrived`.
3. `inspector_node` runs the scan: aim the turret, search around the aim point, centre the board, then read the lit LED over 5 frames (majority vote). The turret moves by text commands over USB serial to the XIAO, which drives the NEMA 17 (pan) and the servo (tilt).
4. The result goes out on `/checkpoint/scan_result`. The bridge sends `DONE` back so the car drives on, and posts the result and photo to mission control.

If the turret or camera fails, or no board is found within 90 s, the node still reports `found=false`, so the car is never stuck at a checkpoint.

| Piece | Runs on | Job |
|---|---|---|
| `checkpoint_bridge` (ROS 2 package) | ROS container | UDP <-> ROS topics, forwards results to mission control. Includes `fake_vision` to test stops without the turret |
| `inspector` (ROS 2 package) | ROS container | `inspector_node` (the ROS node), `scanner` (aim -> search -> centre -> read), `turret` (serial link to the XIAO), `settings` (all tuning numbers) |
| `turret_nano.ino` | XIAO ESP32-S3 | Turret firmware: takes the direction it is pointing at start-up as straight ahead (point it forward by hand first), then answers `PAN`/`TILT` commands with `DONE` |
| `start_mission.sh` | Pi | Starts RTK, mission control, the bridge, vision and DonkeyCar in one tmux session, and finds the XIAO's serial port |
| `install_from_repo.sh` | Pi | Copies the ROS packages into the Docker container and builds them |

## Problems found while testing on the car

- **Lights detected as boards.** At night, street lights and lit windows far away were picked up as boards, even with a confidence threshold and the rule that a box only counts if it has a lit LED inside. The boards always sit on the ground, below the camera, so we added a horizon filter: any detection whose centre is more than 1° above horizontal is ignored. The trade-off is that a board placed up high would also be ignored.
- **GPS lap drift.** With 1 Hz GPS, the car weaved around the recorded path and stopped about 0.5-1 m away from the saved checkpoints. It still stopped near each one, and the turret's search around the aim point covers that offset, so all 4 boards were still found.
- **Camera exposure.** Testing the model on the real camera, auto exposure made unlit LEDs look lit, and settings that worked at night washed out in daylight. We set a fixed exposure for each condition (night 33,000 µs at ISO 1600, daylight 4,000 µs at ISO 100), set when the mission starts.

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

## Team

Jacob Kim, Aarush Rai Shankar, Kelvin Kau, Ishani Srinivasan
