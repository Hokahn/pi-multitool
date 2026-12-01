# Pi Multitool: software

The full guide is the Word manual in the folder `Dokumentation` (German). This page holds the essentials.

## Folders

| Folder | Contents |
| --- | --- |
| `multitool/` | The program (Python) |
| `tools/` | Test tools for the first start-up |
| `firmware/` | Firmware for the RP2040-Zero (.uf2) |
| `models/` | YAMNet model for sound classes |
| `systemd/` | Autostart |
| `install.sh` | Installation on the Pi |
| `install_extras.sh` | Optional: runtime for YAMNet and BirdNET |

## Installation (short version)

Run these commands in PowerShell on the Windows PC, then on the Pi:

```
scp -r software your-user@multitool.local:~/
ssh your-user@multitool.local
sudo bash ~/software/install.sh
```

Then open `http://multitool.local` in the browser.

## Try it on a PC (simulation)

Use Python 3.10 or newer:

```
pip install numpy scipy opencv-python-headless pillow pyyaml flask qrcode
python -m multitool --sim
```

Then open `http://localhost:8080`. The program simulates the microphones, the camera and the battery.

## Useful commands on the Pi

```
sudo systemctl status multitool       is it running?
sudo journalctl -u multitool -f       watch the messages live (Ctrl+C stops)
sudo systemctl restart multitool      restart
multitool-test                        list of tests
```

The settings are in `/opt/multitool/data/config.yaml`. The recordings are in `/opt/multitool/data/recordings/`.
