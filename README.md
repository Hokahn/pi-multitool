# Pi Multitool – handheld acoustic camera, camcorder and drone detector on a Raspberry Pi 3B

**An open-source handheld device built around a Raspberry Pi 3B with a 6+1 microphone array, camera and display.** It works as an **acoustic camera** (a colour sound map over the live video), a **camcorder**, a **drone detector**, a **motion and noise surveillance** unit and a **BirdNET bird-sound recognizer**, all in one 3D-printable housing. Python software, CAD files (STEP/STL), wiring guide and an RP2040 firmware for the 8-channel USB microphone are included.

![Exploded view of the 3D-printed housing: front shell, module carrier, diffuser ring, handle with TPU grip pads and back cover](CAD/Gehaeuse_V2/Vorschau_explosion.jpg)

> **Status:** the software is completely written and tested in the simulation, but has not yet run on the real hardware. The screenshots below come from the PC simulation (`--sim`, with simulated microphones and camera). The web interface is currently in German.

## Modes

| Mode | What it does |
| --- | --- |
| Acoustic camera | Colour sound map over the live image, photo and video with the map |
| Machine diagnosis | Sound map plus spectrum of the targeted spot, listen in through headphones |
| Camcorder | Video with sound, speaker tracking, time-lapse, start by clapping or whistling |
| Drone detection | Alarm with flashing light and siren, then the LED ring shows the direction |
| Surveillance camera | Records on motion, with pre-roll |
| Surveillance microphone | Reports noises with their direction |
| BirdNET | Recognizes bird calls |

![Web interface in the acoustic camera mode: live image with a colour sound map, the level of the loudest spot and the settings on the right](docs/acoustic-camera.jpg)

![Machine diagnosis mode: sound map with the spectrum of the targeted spot below](docs/machine-diagnosis.jpg)

## Hardware

Raspberry Pi 3 B, Sipeed Mic Array 6+1, Raspberry Pi Camera Module 3, RP2040-Zero (as 8-channel USB microphone), 3.5-inch DSI display, UPS HAT, siren.

## Folders

| Folder | Contents |
| --- | --- |
| [`Dokumentation/`](Dokumentation) | Full manual (Word, German), soldering and wiring guide |
| [`CAD/Gehaeuse_V2/`](CAD/Gehaeuse_V2) | Housing as STEP and STL, print parts, exploded view, parametric script |
| [`software/`](software) | Program, installation, firmware for the RP2040-Zero, YAMNet model |

## Quick start

The complete guide is in [`Dokumentation/Pi_Multitool_Dokumentation.docx`](Dokumentation/Pi_Multitool_Dokumentation.docx) (German), the short version in [`software/README.md`](software/README.md).

Try it on a PC without any hardware (Python 3.10+):

```
cd software
pip install numpy scipy opencv-python-headless pillow pyyaml flask qrcode
python -m multitool --sim
```

Then open `http://localhost:8080` and set a password on first use.

## Frequently asked questions

**What is an acoustic camera and how does this one work?**
It overlays a colour map of where sound comes from on the camera image. Here a microphone array estimates the direction of the loudest sources (delay-and-sum beamforming) and the map is drawn over the live video.

**Can I build a DIY acoustic camera with a Raspberry Pi?**
Yes, that is what this project is: a Raspberry Pi 3B, a Sipeed 6+1 microphone array, a camera module and a printable housing.

**Does it detect drones?**
It has a drone detection mode with alarm and direction display. It is a hobby tool, not a certified security system.

**Does it work without internet?**
Yes. The sound classification uses an included YAMNet model; BirdNET needs the optional runtime from `install_extras.sh`.

**Can I try the software without the hardware?**
Yes, with `python -m multitool --sim`.

## License

Own code, CAD files and documentation: [MIT License](LICENSE).

Third-party parts keep their own licenses:

- `software/models/yamnet.tflite` and `yamnet_class_map.csv`: YAMNet by Google, Apache-2.0
- `software/firmware/*.uf2`: built from [microphone-array-library-for-pico](https://github.com/denisgav/microphone-array-library-for-pico), MIT
- `Dokumentation/AED6-6+1 Mikrofon-Array … AliExpress.pdf`: manufacturer's product page, for information only

<sub>Keywords: acoustic camera, sound camera, DIY acoustic camera, microphone array, beamforming, Raspberry Pi 3B, Sipeed Mic Array 6+1, drone detection, BirdNET, YAMNet, surveillance, camcorder, 3D printable housing, STEP, STL, RP2040.</sub>
