# Notes for further development: Pi Multitool

Handheld device on a Raspberry Pi 3B. Software in `software/multitool/` (`core` hardware access, `dsp`, `modes`, `web`, `ui`), hardware test scripts in `software/tools/`, parametric housing in `CAD/Gehaeuse_V2/gehaeuse_v2.py`.

## Run and install

- Simulation on a PC: `python -m multitool --sim` inside `software/`, then `http://localhost:8080`.
- On the Pi: `sudo bash install.sh` (see `software/README.md`).

## State

The printed housing exists and the software runs on the device (drone detection shown on the display). Which of the other modes are verified on the hardware is not recorded.

## Open

- The web interface and the Word manual are German.
- MakerWorld page of the housing is not linked in the README yet.

## Rules for this repository

- It is public (MIT). Publish only under the name Hokahn. Before every push, check files, images and built programs for real names, e-mail addresses and local user paths. Remove image metadata.
- Commit as `Hokahn <101795462+Hokahn@users.noreply.github.com>`.
- README text is plain English: short sentences, active voice, no dashes or semicolons.
- The owner writes in German (Swiss spelling) and likes to see a sketch or picture before a larger change.
