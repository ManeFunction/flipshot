# flipshot

A small CLI that grabs one frame from a [Flipper Zero](https://flipperzero.one/)'s screen over USB serial and saves it as a
native-resolution (128x64) black and white PNG, optionally scaled up and painted in the Flipper's orange. You need no
qFlipper and no companion app: just a USB cable and flipshot.

```
brew install manefunction/tap/flipshot
```
```
pip install flipshot
```

Use it to prototype UI by hand and paint over screenshots in apps like [Aseprite](https://store.steampowered.com/app/431730/Aseprite/), or as instant visual feedback, so your AI can see your Flipper Zero's screen.

Some examples:

![](https://raw.githubusercontent.com/wiki/ManeFunction/flipshot/flipshot-1.png)&nbsp;&nbsp;![](https://raw.githubusercontent.com/wiki/ManeFunction/flipshot/flipshot-2.png)&nbsp;&nbsp;![](https://raw.githubusercontent.com/wiki/ManeFunction/flipshot/flipshot-3.png)&nbsp;&nbsp;![](https://raw.githubusercontent.com/wiki/ManeFunction/flipshot/flipshot-4.png)

<a href="https://github.com/ManeFunction/clock-o-dial--fz"><img src="https://raw.githubusercontent.com/wiki/ManeFunction/flipshot/flipshot-big.png" alt="clock-o-dial"></a>

## Installation

Install **flipshot** with `brew` or `pip` if you can: they also keep it up to date.

1) **brew (Recommended for Mac and Linux users)**
    - Run `brew tap manefunction/tap && brew trust manefunction/tap` in your terminal to add my tap (app source), if you haven't already.
    - Run `brew install flipshot` to install the app.
    - Verify the installation with `flipshot --version`.
    - That's it: run `flipshot` from any folder.
2) **pip (Recommended for everyone with a Python environment)**
    - Check that you have Python 3.10 or newer: run `python --version` in your terminal. Mac and Linux usually have it
      already; on Windows, get it from the [official website](https://www.python.org/downloads/).
    - Run `pip install flipshot` to install the app from [PyPI](https://pypi.org/project/flipshot). On a Mac you may
      need `pip3` instead of `pip`.
    - Verify the installation with `flipshot --version`.
    - That's it: run `flipshot` from any folder.
3) **Ready-to-use Windows binary (for Windows users without Python)**
    - Download `flipshot.exe` from the [GitHub Releases](https://github.com/ManeFunction/flipshot/releases) page.
    - It isn't code-signed, so the first time you run it, Windows SmartScreen may warn about an unrecognized
      publisher. Click "More info" → "Run anyway".
    - In Command Prompt or PowerShell, `cd` to the folder with `flipshot.exe` and run `.\flipshot.exe --version`.
    - That's it: run `.\flipshot.exe` from that folder.
4) **From source (for advanced users)**
    - Clone the repository or download the source code from GitHub.
    - Go to the folder with the code in your terminal and run `pip install .`
    - Verify the installation with `flipshot --version`.
    - Or run the script directly: `pip install pyserial`, then `python src/flipshot.py`. Change it as you like.


## Usage

```
flipshot [-h] [-v] [-b [N] [M]] [-s X] [-p] [-o OUTPUT] [serial_port]
```

- `-h`, `--help` — show the help text and exit.
- `-v`, `--version` — print the version and exit.
- `serial_port` is optional — flipshot auto-detects a connected Flipper Zero over USB.
  Pass it explicitly if auto-detection fails, e.g. `flipshot /dev/cu.usbmodemflip_XXXX1`.
- `-o`, `--output` is optional — defaults to `flipshot-<device-name>-<YYYY-MM-DD--HH-MM-SS-MSS>.png`
  in the current folder. A file name without an extension gets `.png` added (`-o shot` saves `shot.png`).
  If it points to a folder (an existing one, or a path ending with a slash, which
  is created), the screenshot is saved there under the default name: `flipshot -o ~/Pictures/flipper/`.
  With `--burst` and an explicit file path, files are numbered: `shot.png` becomes `shot-1.png`,
  `shot-2.png`, and so on; with a folder, every file gets its own timestamped default name.
- `-b [N] [M]`, `--burst [N] [M]` — take N screenshots, pausing M milliseconds between them.
  N defaults to 10. `-1` keeps capturing until you stop the script (Ctrl+C).
  M defaults to 1000 and must be between 100 and 5000.
- `-s X`, `--scale X` — enlarge the image X times (X from 1 to 10), so every Flipper pixel becomes
  an XxX block: `-s 3` gives a 384x192 image. Defaults to `1` (native 128x64).
- `-p`, `--paint` — use the Flipper's own colors: the white background becomes orange (`#fe8a2c`).
  The image is saved as a 2-color indexed PNG instead of grayscale.

Screenshots are always saved upright: a Flipper in left-handed mode (180°) is rotated back, and a
vertical screen gives a 64x128 image.

```
flipshot -b
flipshot -b 20 250
flipshot --burst -1 100
flipshot -s 4 -p    # looks the same as a qFlipper screenshot
```

Close qFlipper or any other serial terminal connected to the Flipper before you run flipshot: only one process can
hold the serial port at a time.


## PNG format

The Flipper's display has only two states per pixel (ink and background), so flipshot stores one bit per
pixel, and the PNG type depends on the options:

| Options | PNG type | Colors | Notes |
|---|---|---|---|
| *(default)* | 1-bit grayscale | black and white | No palette; the single bit is the shade itself (0 = black, 1 = white). |
| `-p` | 1-bit indexed (2-color palette) | black and orange `#fe8a2c` | Still 1 bit per pixel; a tiny `PLTE` chunk maps bit 0 to black and bit 1 to orange. |

- **Compared to qFlipper:** qFlipper saves screenshots in the RGB color space, which spends 24 bits on every
  pixel. flipshot's files use 1 bit per pixel, so they are much lighter.
- **Compatibility:** both variants are standard PNGs and open in any viewer or editor. Programs that don't
  like 1-bit images can convert them to RGB in one step.


## How it works

flipshot switches the Flipper's CLI into its length-prefixed protobuf RPC mode over the same
USB-serial connection qFlipper uses, requests a screen-stream frame and the device's hardware
name, and encodes the resulting 1-bit framebuffer as a PNG — all with the Python standard
library plus [pyserial](https://pypi.org/project/pyserial/); no image library required.

## Author

flipshot is made by Ilia Petrov-Komotskii ([Mane Function](https://github.com/ManeFunction)). If it saves you time, you can [support it on GitHub Sponsors](https://github.com/sponsors/ManeFunction).

## Repository info

This repo follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/ManeFunction/flipshot)](https://github.com/ManeFunction/flipshot/releases/latest)
[![GitHub All Releases](https://img.shields.io/github/downloads/ManeFunction/flipshot/total)](https://github.com/ManeFunction/flipshot/releases)
[![PyPI version](https://img.shields.io/pypi/v/flipshot)](https://pypi.org/project/flipshot/)
[![PyPI downloads](https://img.shields.io/pypi/dm/flipshot)](https://pypi.org/project/flipshot/)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/ManeFunction?label=Sponsor&logo=GitHubSponsors&style=flat)](https://github.com/sponsors/ManeFunction)
