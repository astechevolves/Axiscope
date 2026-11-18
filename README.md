# Axiscope

Camera-assisted XY (and optional Z) tool alignment for multi-tool 3D printers running the [Klipper Tool Changer](https://github.com/viesturz/klipper-toolchanger) plugin. No manual math — align each tool over the crosshair and Axiscope calculates the offset for you.

> **About this fork.** This is [AsTechEvolves' fork](https://github.com/AsTechEvolves/Axiscope) of [nic335/Axiscope](https://github.com/nic335/Axiscope), kept up to date with upstream (including the PWM LED control). It uses the modern UI and OpenCV auto alignment built by [Hellsparks](https://github.com/Hellsparks/Axiscope), plus additions made while using it on a 5-tool StealthChanger: jog arrows around the camera, a saved camera position, workflow shortcuts and auto-focus. Those additions are proposed back to Hellsparks in [pull request #1](https://github.com/Hellsparks/Axiscope/pull/1). The installer below installs **this** fork.

<br/>
<img src="media/axiscope.png" alt="Axiscope UI" width="500"/><br/>

## Table of Contents

- [Overview](#overview)
- [Hardware](#hardware)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Basic Setup](#basic-setup)
  - [Finding the Endstop Position](#finding-the-endstop-position)
  - [Live Endstop Position Update](#live-endstop-position-update)
  - [LED Control](#led-control-ember-prototype-v2-camera)
  - [G-code Macro Options](#g-code-macro-options)
  - [Remote Access (Hostname/Moonraker)](#remote-access-hostnamemoonraker)
- [Usage Guide](#usage-guide)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Credits](#credits)
- [License](#license)

## Overview

Axiscope provides:

- **Manual XY calibration** using live camera feedback
- **Quick T0 → Tn alignment**, tool by tool
- **Automatic offset calculation** — just align and capture, no math required
- **Automatic nozzle alignment** (OpenCV) that finds the nozzle, centres it, and refocuses in Z when the image is soft
- **Jog arrows around the camera** and keyboard jogging (arrow keys or W/A/S/D for X/Y, Page Up / Page Down or R / F for Z)
- **A saved camera position**, so T0 can be driven back over a hand-placed camera each session
- **Workflow shortcuts**: the three steps at the top of the Calibration tab change tools and open the offsets review
- **Optional automatic Z calibration** via a fixed or portable endstop switch
- **Optional camera LED control** (Ember Prototype CXC V2 camera)

## Hardware

### Camera

| Option | Details |
|---|---|
| **DIY** | [XY Nozzle Alignment Camera](https://www.printables.com/model/1099576-xy-nozzle-alignment-camera) (3D printed parts) + OV9726 camera module + 4x 5V 3mm round white (6000-6500K) LEDs |
| **Pre-assembled** | [Ember Prototypes CXC](https://www.emberprototypes.com/products/cxc) — long USB cable, ready to mount, portable z endstop |

> The CXC V2 camera from Ember Prototypes has an onboard PWM-controlled LED that Axiscope can drive directly from a spare MCU PWM pin. See [LED Control](#led-control-ember-prototype-v2-camera).

### Z Calibration (Optional)

To use automatic Z calibration you need:

- An endstop switch mounted at a known (or portable) position
- The corresponding config added to `printer.cfg` — see [Configuration](#configuration)

## Installation

**Prerequisites:**

- Klipper installed and running
- [Klipper Tool Changer](https://github.com/viesturz/klipper-toolchanger)
- Moonraker configured
- Camera set up in Crowsnest & Mainsail
- SSH access to your printer

**Install:**

```bash
curl -sSL https://raw.githubusercontent.com/AsTechEvolves/Axiscope/refs/heads/main/install.sh | bash
```

The installer clones this fork, and Moonraker's update manager follows it, so updates come from here. To use the original instead, change `REPO_URL` at the top of `install.sh` to `https://github.com/nic335/Axiscope.git`. To switch an existing install to another branch, run the installer again with `--branch <name>`.

This script will:

- Create a Python virtual environment
- Install required dependencies
- Set up the systemd service
- Configure Moonraker integration

**Start the service:**

1. Open Mainsail
2. Go to **Klipper → Service → Host Control** and find `axiscope`
3. Use the Start/Stop button

<img style="padding-bottom: 10px;" src="media/ServiceControl.png" alt="Service control" width="250"/><br/>

## Configuration

### Basic Setup

Add an `[axiscope]` section to `printer.cfg`. Only `pin` and the three `zswitch_*_pos` values are required (and only if you want automatic Z calibration):

```ini
[axiscope]
pin: !PG15                # Endstop pin
zswitch_x_pos: 226.71     # REQUIRED - X position of the endstop switch
zswitch_y_pos: -18.46     # REQUIRED - Y position of the endstop switch
zswitch_z_pos: 7.8        # REQUIRED - Z position + some clearance of the endstop switch
lift_z: 1                 # OPTIONAL - Amount to lift Z before moving (default: 1)
move_speed: 60            # OPTIONAL - XY movement speed in mm/s (default: 60)
zswitch_approach: direct  # OPTIONAL - how tools travel to the Z switch: direct (one diagonal move, default), x_then_y or y_then_x (line up one axis, then move straight in; use this if a tool clips the camera or other hardware on the way)
config_file_path: ~/printer_data/config/axiscope.offsets  # OPTIONAL - file "Save to config file" writes tool offsets to (must be [include]d in printer.cfg, or point it at printer.cfg)
z_move_speed: 10          # OPTIONAL - Z movement speed in mm/s (default: 10)

led_pwm_pin: PB3               # OPTIONAL - PWM pin driving the camera LED
led_pwm_cycle_time: 0.010      # OPTIONAL - PWM cycle time, s (default: 0.010)
led_pwm_initial_value: 0       # OPTIONAL - Initial LED brightness 0.0-1.0 (default: 0)

start_gcode:
  {% set tools = printer.toolchanger.tool_numbers %}
  {% for tool in tools %}
      M104 T{tool} S150
  {% endfor %}
before_pickup_gcode: M118 pickup_gcode
after_pickup_gcode: M118 after_pickup_gcode
finish_gcode: M118 Calibration complete
  {% set tools = printer.toolchanger.tool_numbers %}
  {% for tool in tools %}
      M104 T{tool} S0
  {% endfor %}
  T0
```

| Option | Required | Default | Description |
|---|---|---|---|
| `pin` | Yes* | — | Endstop pin used for Z calibration |
| `zswitch_x_pos` | Yes* | — | X position of the endstop switch |
| `zswitch_y_pos` | Yes* | — | Y position of the endstop switch |
| `zswitch_z_pos` | Yes* | — | Z position + clearance of the endstop switch |
| `lift_z` | No | `1` | Z lift (mm) before XY moves |
| `move_speed` | No | `60` | XY move speed (mm/s) |
| `z_move_speed` | No | `10` | Z move speed (mm/s) |
| `zswitch_approach` | No | `direct` | How tools travel to the Z switch: `direct` (one diagonal move), `x_then_y` or `y_then_x` (line up one axis first, then move straight in). Use one of the last two if a long tool clips the camera or other hardware on the way |
| `config_file_path` | No | — | File that **Save to config file** writes tool offsets to. It must be `[include]`d in `printer.cfg`, or point it at `printer.cfg` itself |
| `led_pwm_pin` | No | — | MCU PWM pin driving the camera LED |
| `led_pwm_cycle_time` | No | `0.010` | LED PWM cycle time (s) |
| `led_pwm_initial_value` | No | `0` | Initial LED brightness (`0.0`-`1.0`) |

*Only required if using automatic Z calibration.

### Finding the Endstop Position

1. Home the printer with `T0` selected
2. Jog the nozzle so it's centered directly over the endstop pin
3. Note the current X, Y, Z position from your interface
4. Use X and Y directly for `zswitch_x_pos` / `zswitch_y_pos`
5. Add ~3mm clearance to Z for `zswitch_z_pos` (more if hotends vary in length)

**Example:** readings of `X:226.71 Y:-18.46 Z:4.8` become:

```ini
zswitch_x_pos: 226.71
zswitch_y_pos: -18.46
zswitch_z_pos: 7.8  # 4.8 + 3mm clearance
```

### Live Endstop Position Update

If you use a portable endstop (e.g. the CXC V2 camera), you don't need to manually edit `zswitch_*_pos` and restart Klipper every time you reposition it — update it live instead:

1. Home the printer and jog the nozzle 1-2mm above the endstop switch
2. In the Axiscope UI, click **Set Endstop Position** in the positioning panel
3. Axiscope immediately updates its in-memory X/Y/Z endstop position to the toolhead's current position

Equivalent G-code:

```gcode
AXISCOPE_SET_ENDSTOP_POSITION CURRENT=1                  # X, Y, Z = current toolhead position
AXISCOPE_SET_ENDSTOP_POSITION X=150.0                    # Only X
AXISCOPE_SET_ENDSTOP_POSITION X=150.0 Y=200.0 CURRENT=1  # X, Y explicit; Z from current position
```

> **Note:** This updates the in-memory position for the current session only. To persist it across restarts, copy the reported values into `zswitch_x_pos`, `zswitch_y_pos`, and `zswitch_z_pos` in the `[axiscope]` section of `printer.cfg`.

### LED Control (Ember Prototype V2 Camera)

If your camera has an onboard LED (e.g. Ember Prototype V2 / CXC), Axiscope can drive it via PWM directly from the printer's MCU:

1. Wire the LED PWM input to a spare PWM-capable MCU pin
2. Set `led_pwm_pin` in `[axiscope]` (see [Basic Setup](#basic-setup))
3. Restart Klipper

Once configured, a brightness slider (light bulb icon) automatically appears in the Axiscope camera panel — drag it to set brightness 0-100%. It stays hidden if `led_pwm_pin` isn't set.

Control it directly from the console or a macro:

```gcode
AXISCOPE_SET_LED VALUE=0.5   # 0.0 (off) to 1.0 (full brightness)
```

### G-code Macro Options

Axiscope supports templated G-code macros with full Jinja support:

| Macro | Runs |
|---|---|
| `start_gcode` | At the start of calibration |
| `before_pickup_gcode` | Before each tool change |
| `after_pickup_gcode` | After each tool change |
| `finish_gcode` | After calibration completes |

### Remote Access (Hostname/Moonraker)

If you connect using a hostname (e.g. `voron.local:3000`), add `*.local:*` to `moonraker.conf`:

```ini
[authorization]
trusted_clients:
    192.168.0.0/16
    10.0.0.0/8
    127.0.0.0/8
    169.254.0.0/16
    172.16.0.0/12
    FE80::/10
    ::1/128
cors_domains:
    *.lan
    *.local
    *.local:*
    *://localhost
    *://localhost:*
    *://my.mainsail.xyz
    *://app.fluidd.xyz
```

## Usage Guide

### Initial Setup

1. Open `http://your-printer-ip:3000`. Axiscope looks for Moonraker on the same host (port 80 or 7125) and connects on its own. If it can't find it, enter the address under **Setup**.
2. If the printer has more than one camera, select the nozzle camera under **Setup**.

### Calibrating XY offsets

1. On **Calibration**, home the printer and pick up `T0` with the tool buttons.
2. Centre the `T0` nozzle on the crosshair, with **Auto align** or by jogging, then press **Capture reference** (or Enter). To jog, click the arrows around the camera (or use the arrow keys or W/A/S/D) to move the nozzle that way on screen; Page Up / Page Down or R / F move Z. The arrows can be hidden under **Setup → Appearance**.
3. Select `Tn`. Axiscope changes tools and moves the new tool to the captured position.
4. Centre `Tn` on the crosshair and press **Capture Tn position**. The new offset appears in **Tool offsets**.
5. Repeat for every tool, then open **Offsets** to review the generated config. Use **Copy config**, or **Save to config file** (this needs `config_file_path`, see below), then run `FIRMWARE_RESTART`.

### Saved camera position and workflow shortcuts

A nozzle camera that is put back by hand lands in roughly the same spot each session, so Axiscope can remember where it was. On the **Calibration** tab, under **Saved camera position**:

- **Save current** stores T0's X, Y and Z over the camera. Capturing the T0 reference updates it too. The position is kept in Moonraker's database (namespace `axiscope`), so every browser sees it, with a copy in the browser as a fallback if the printer refuses the write.
- **Move T0 to camera** brings T0 back to it, ready for jogging or Auto align. The printer must be homed and T0 active. The move is deliberately cautious, with no diagonal sweeps past the camera: Z first rises to 5 mm above the saved height if it is lower, T0 moves to the camera's X at the bed-centre Y (clear of the tool docks), comes forward in Y, then descends the last 5 mm slowly (2 mm/s) onto the saved Z.
- Once the T0 reference is captured, every tool change ends the same way: the new tool is moved to the camera along that path, to its own captured spot if it has one.

The three workflow steps at the top of the Calibration tab are shortcuts:

1. **Set reference** changes to T0 and brings it to the camera.
2. **Align tools** changes to the next tool that still needs aligning. When every tool has an offset, it goes round to the next one so you can redo it.
3. **Review offsets** opens the **Offsets** tab.

Tools other than T0 can only be selected this way after the T0 reference is captured. Wait for the current move to finish before pressing another step.

### Cameras and minicam

**Setup** lists cameras from two sources, so cameras that were never added to Mainsail or Fluidd still appear:

- **Moonraker**: the webcams configured in Mainsail, Fluidd or `moonraker.conf`.
- **crowsnest**: every `[cam ...]` section in `crowsnest.conf`, read through Moonraker. Axiscope first tries the standard nginx path for the camera's port (8080 → `/webcam/`, 8081 → `/webcam2/`, up to 8083), then the streamer port directly (with `no_proxy: true`). Cameras already in Moonraker's list aren't repeated; unreachable ones are dimmed.

WebRTC cameras are shown through their MJPEG endpoints, because the camera view and detection need individual frames:

- **go2rtc** (Mainsail's *WebRTC (go2rtc)* service, usually port 1984): `…/stream.html?src=cam` becomes `…/api/stream.mjpeg?src=cam`, with snapshots from `…/api/frame.jpeg?src=cam`. go2rtc needs ffmpeg for these if the source isn't already MJPEG.
- **camera-streamer** in WebRTC mode: `…/webrtc` becomes `…/stream` and `…/snapshot`.

Press **Rescan** after adding or plugging in a camera; the list also refreshes every 15 seconds while Setup is open.

To use a stream from anywhere else, enter it under **Setup → Add a camera by stream URL**. Both full URLs (`http://192.168.1.50:8081/?action=stream`) and paths on the printer (`/webcam3/?action=stream`) work. The stream must be MJPEG with a matching snapshot URL (`?action=snapshot` or `/snapshot`), because detection works on single frames. Added cameras are remembered per printer and can be removed again.

**Minicam** in the top bar opens a second camera, such as a chamber cam, in a floating window over the page:

- Pick its camera from the dropdown in its header.
- Drag it by the header strip or the video; it snaps to the nearest corner.
- Resize it from the grip on its inner corner, or focus the grip and use the arrow keys (Shift for bigger steps).
- Its camera, corner and size are remembered in the browser. Closing it also stops its stream.
- Under **Vision pipeline** the dropdown also offers what OpenCV sees on the alignment camera, using your current detection settings: *Grayscale*, *Contrast boost (CLAHE)*, *Blurred* (the input to edge detection), *Edges (Canny)* and *Detection* (the frame with the found rings drawn). Keep one of these open while moving the sliders to see what each setting does. These are processed frames from the Axiscope host, about 3–4 per second.

The animations below show the previous interface, but the steps are the same.

<img style="padding-bottom: 10px;" src="media/T0-Aligment.gif" alt="T0 alignment" width="500"/><br/>
<img style="padding-bottom: 10px;" src="media/CapturePosChangeT1.gif" alt="Capture and switch tool" width="500"/><br/>
<img style="padding-bottom: 10px;" src="media/GrabOffset.gif" alt="Grab offset" width="500"/><br/>

### Auto alignment (OpenCV)

Axiscope can find and centre the nozzle for you. Detection and motion run on the Axiscope host (OpenCV, installed by `install.sh`); the browser only shows the result.

1. Home the printer, pick up a tool and move it roughly over the camera (within about a third of the view).
2. In **Circle detection**, switch detection on. Tune *Min / Max radius* until the overlay draws dashed rings on the nozzle (orifice and tip face). *Show edge map* under *Advanced tuning* helps with the Canny and blur settings.
3. Press **Auto align** (or the crosshair button in the middle of the jog pad). Axiscope then:
   - **Scan**: Canny edge detection, then a search for concentric circles; the centre comes from a joint fit of all rings.
   - **Probe**: moves 0.5 mm in X and then in Y and compares the images to learn the camera scale, rotation and mirroring. No camera orientation setup is needed.
   - **Correct and repeat**: moves the nozzle onto the crosshair, re-scans and corrects again until it is within tolerance, at most *N* times.
4. Check the camera view and confirm with **Accept & capture**, or use **Revert move** or **Run again**. Nothing is captured without your confirmation.

**Picking the right circle.** Live detection locks onto the nozzle and follows it, instead of jumping to whichever circle looks strongest in each frame. If it picks something else (a screw head, a reflection), click the nozzle in the camera image to lock onto it; **Release lock** undoes that. Auto align starts from the locked target and, after every move, only looks where the nozzle should now be.

**Auto-tune.** Press **Auto-tune** to find the detection settings for you. It first identifies the nozzle: your clicked lock if there is one, otherwise it moves X by 0.3 mm and back and keeps the circle whose part of the image changed (screws, reflections and other static circles don't). Then it sets the radius range from the nozzle's rings and tries blur and edge settings on several frames, keeping the one that finds the nozzle most reliably with the steadiest centre and the cleanest edge map. The result is applied and summarised; **Undo auto-tune** restores your previous settings.

**Search only the zoomed-in area** (on by default, under *Advanced tuning*). Zoom in on the nozzle and detection, auto-tune and auto align only look at the visible part of the image. It is faster, nothing outside can be mistaken for the nozzle, and with less to process the detector can work at full camera resolution. Keep enough of the image visible for the probe moves (0.5 mm) to stay in view.

**Auto focus.** A nozzle face that is slightly out of focus has ring edges that wobble from frame to frame. When the frames of one scan disagree by more than the allowed spread, Auto align searches Z for the sharpest image instead of giving up: a coarse pass (5 × the *Focus step*) and then a fine pass, keeping a height only if it is at least 3% sharper. The search stays within *Focus search* (default ±0.5 mm) of where the first search started, runs at most twice per run, parks Z at the sharpest height, and then measures again. The step log shows what it found. Set *Focus search* to 0 to turn it off. Both settings are under **Setup → Auto alignment**.

**Camera mapping.** Axiscope needs to know how machine moves look in the camera image (scale, rotation, mirroring). Press **Map camera** once: it moves 0.5 mm in X and in Y, watches where the nozzle goes, moves back, and checks it returns to the same pixel. The result is reported in plain terms ("+X moves the image down, +Y moves it right") and **saved per camera** on the Axiscope host (`~/.config/axiscope/mappings.json`, or `$AXISCOPE_DATA`), so later runs skip the probe moves. If you skip this step, the first Auto align measures and saves the mapping itself.

With a saved mapping, Auto align makes a short first move (at most the probe distance) and compares where the image went with what the mapping predicts. If the camera was bumped, turned or changed resolution, it measures the mapping again automatically. **Redo mapping** forces a fresh measurement, **Forget** deletes it, and *Setup → Use the saved camera mapping* turns the reuse off.

Mapping also turns the camera *view* so +X points right and +Y up on screen, which makes the jog arrows match the picture; the view orientation is remembered per camera. This only changes the display: detection and alignment always use the raw frame. **Rotate** and **Flip H/V** under the camera adjust the view by hand.

If a run behaves oddly, press **Copy log** in the result panel and include it in a bug report; it lists every measurement, the learned mapping and the settings.

Iterations, tolerance, probe distance, safety limit, settle time, speed, backlash approach and the focus settings are under **Setup → Auto alignment**. The learned camera mapping is saved, so only the first run (or **Map camera**) makes the probe moves.

Existing installs: the update manager installs OpenCV automatically if your `[update_manager axiscope]` section has these lines (new installs get them):

```ini
virtualenv: ~/axiscope/axiscope-env
requirements: requirements.txt
```

Otherwise, run `~/axiscope/axiscope-env/bin/pip install numpy opencv-python-headless` once and restart the axiscope service.

### Development without a printer

Install the dependencies once (`pip install -r requirements.txt pytest`), then:

```bash
python tests/mock_moonraker.py   # simulated toolchanger: Moonraker on 7125, cameras on 18080/18081
python app.py                    # Axiscope on http://localhost:3000
```

Opening `http://localhost:3000` connects to the mock by itself. The mock offers three cameras: one listed by Moonraker, one only in its `crowsnest.conf`, and one offline. Its tools have known "true" offsets, and a correct calibration recovers them exactly. Set `CAM_PORT` to move the camera ports if 18080/18081 are taken.

Run the tests with `python -m pytest tests`.

## Troubleshooting & FAQ
### "Method not allowed" / a red banner says the service is older than the page
The page and the Axiscope service update separately: the browser loads the new page right away, but the Python service keeps running its old code until it restarts. Restart it from Mainsail (**Services → axiscope → Restart**) or with `sudo systemctl restart axiscope`, then reload the page. Updates through Moonraker's update manager restart it for you.

### Camera is not shown in Axiscope
Press **Rescan** under **Setup**. Axiscope reads both Moonraker's webcam list and `crowsnest.conf`. If a crowsnest camera shows as *not reachable*, its port has no nginx path and the streamer only listens locally: set `no_proxy: true` for that camera in `crowsnest.conf`, or add its stream with **Add a camera by stream URL**.

The camera needs to be configured and also configured in mainsail
This following links will guide you thru installing and configuring the camera in crowsness and fluid and mainsail

### Camera doesn't show up in Axiscope

Make sure the camera is configured in both Crowsnest and Mainsail:

- [Configuring a camera in Crowsnest](https://mellow.klipper.cn/en/docs/DebugDoc/BasicTutorial/camera/)
- [Configuring the camera in Mainsail](https://docs.mainsail.xyz/settings/webcams)

### Camera only loads if plugged in before boot

Some cameras aren't auto-detected by Crowsnest if plugged in after boot. Restart the Crowsnest service instead of rebooting the whole printer.

### Error: `Duplicate chip name 'probe_multi_axis'`

<img src="media/duplicate_chip_error.png" alt="Duplicate chip name error" width="600"/><br/>

**Cause:** Both the toolchanger's `calibrate_offsets.cfg` and Axiscope are configured, and both use the `probe_multi_axis` chip name.

**Fix:**

1. Remove/comment out the `calibrate_offsets.cfg` include in `printer.cfg`, **or**
2. Only use one of the two calibration methods, not both

Only Axiscope should own the `probe_multi_axis` module.

### `PROBE_ZSWITCH`: "no active tool" or "no Z switch pin configured"

`PROBE_ZSWITCH` now stops with a G-code error instead of an internal error that would shut Klipper down.

- **No active tool:** the toolchanger hasn't picked a tool yet. Run `INITIALIZE_TOOLCHANGER`, then try again.
- **No Z switch pin:** add `pin` (and the `zswitch_*_pos` values) to `[axiscope]`. See [Basic Setup](#basic-setup).

## Credits

[Nic335](https://github.com/nic335) and [N3MI-DG](https://github.com/N3MI-DG), the original Axiscope.

[Hellsparks](https://github.com/Hellsparks/Axiscope), the modern UI and the OpenCV auto alignment this fork is built on.

[AsTechEvolves](https://github.com/AsTechEvolves), jog arrows, the saved camera position, workflow shortcuts, auto focus and the tool-change approach path, tested on a 5-tool StealthChanger.

## License

MIT License — see [LICENSE](LICENSE) or the full text below.

<details>
<summary>MIT License text</summary>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>
