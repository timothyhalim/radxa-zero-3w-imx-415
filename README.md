# radxa-zero-3w-imx-415

Device-tree overlay for a **Sony IMX415** (4K, 4-lane MIPI) camera module on the **Radxa Zero 3W** (RK3566), using the Rockchip ISP.

Streaming, 3A and tuning software that uses this overlay: [zero-camera](https://github.com/timothyhalim/zero-camera) (includes this repo as a submodule).

## Tested with

| | |
|---|---|
| Board | Radxa Zero 3W (`Radxa ZERO 3`, RK3566) |
| OS | Armbian 26.11.3 stable, Ubuntu 26.04 "resolute", Minimal (CLI) |
| Kernel | `6.1.172-vendor-rk35xx` (Armbian **vendor** branch = Rockchip BSP kernel) |
| Packages | `linux-image-vendor-rk35xx` / `linux-dtb-vendor-rk35xx` 26.11.3 |
| Base DTB | `rockchip/rk3566-radxa-zero3.dtb` |
| Overlay tool | `armbian-add-overlay` (DTC 1.7.2) |
| Camera | IMX415 module with its own oscillator and an IR-cut filter (GPIO4_C0; the manual switch only works while the pin is not driven), on the 22-pin CSI connector; answers at I2C address **0x37** |

## Hardware

| | |
|---|---|
| Camera module used | [IMX415 camera (AliExpress)](https://www.aliexpress.com/item/1005008129613208.html) |
| Similar module, with docs | [Waveshare IMX415-98 IR-CUT Camera](https://www.waveshare.com/imx415-98-ir-cut-camera.htm) |
| Camera drawing and pinout | [images/camera-schematic.png](images/camera-schematic.png) (from a [Radxa forum upload](https://forum.radxa.com/uploads/default/original/2X/8/86f8e150a86ad1d3dbbd7b0509ada8ffdd5bbca3.png)) |
| Zero 3W CSI connector | [images/zero3w-csi-pinout.webp](images/zero3w-csi-pinout.webp) (from [Radxa docs](https://docs.radxa.com/en/assets/images/zero3w-csi1-d5883d3d98730b115b678c138dd59bfb.webp)) |
| Zero 3W CSI schematic | [images/zero3w-csi-schematic.webp](images/zero3w-csi-schematic.webp) (from [Radxa docs, camera page](https://docs.radxa.com/en/zero/zero3/accessories/camera)) |

Module per its drawing: **WX-8M415-4Lane (98° IRCUT)**, IMX415 (3864x2192), 3.95 mm lens, F2.0, 98° field of view, 1/2.8", focus 20 cm to infinity. 22-pin connector: power, I2C (SDA/SCL), **IR-CUT (pin 5)**, **GPIO-H (pin 6)**, 4 data lanes + clock lane. The module and the Zero 3W number the connector from opposite ends (module pin 1 = +3.3 V, board pin 1 = GND); the cable handles that.

![Camera module drawing and 22-pin connector](images/camera-schematic.png)

![Radxa Zero 3W CSI connector pin 1 / pin 22](images/zero3w-csi-pinout.webp)

Board side of the connector (Radxa schematic): pin 17 `GPIO0` = `CAMERAB_PDN_L` (camera power, `GPIO3_C6` in this overlay), pin 18 `GPIO1` = `CIF_CLKOUT` (`GPIO4_C0`), I2C on pins 20/21 (`I2C2_M1`). With the reversed numbering (board pin = 23 - module pin), the module's **IR-CUT** (pin 5) lands on board pin 18 `CIF_CLKOUT`, and its **GPIO-H** (pin 6) on board pin 17 `CAMERAB_PDN_L`.

**IR-cut control (tested):** drive `GPIO4_C0` as a plain GPIO: **high = filter in** (normal colour, day), **low = filter out** (IR passes, night). The filter clicks on each change. Once the pin is driven, the module's manual IR-cut switch no longer has any effect. The overlay leaves the pin alone (it is free at boot), so set it yourself:

```sh
sudo gpioset -c gpiochip4 16=1   # day: filter in   (the level stays after the command exits)
sudo gpioset -c gpiochip4 16=0   # night: filter out
```

[zero-camera](https://github.com/timothyhalim/zero-camera)'s `aiqd` holds this line, sets day at startup, and switches it with a Night mode toggle (which also makes the picture black and white).

| Day: pin high, filter in, colour | Night: pin low, filter out, black and white |
|---|---|
| ![Day mode](images/ircut-day.jpg) | ![Night mode](images/ircut-night.jpg) |

Same scene, seconds apart, indoors under warm room light. In night mode the room looks brighter because the sensor also picks up the light's infrared.

![Radxa Zero 3W CSI connector schematic](images/zero3w-csi-schematic.webp)

**Other OSes or kernels may differ.** In particular:

- **Mainline kernels do not work** (tested: Armbian `current` 6.18.65). They have none of the node labels this overlay targets (`csi2_dphy0`, `rkisp_vir0`, `rkcif`...) and no ISP or IMX415 driver for this SoC. Use a Rockchip BSP ("vendor", 5.10 or 6.1) kernel.
- **Radxa OS / other BSP images** should have the same labels, but install overlays differently (e.g. `rsetup` instead of `armbian-add-overlay`), and their base DTB name may differ. Check the labels below before using it.
- **Other IMX415 modules** may answer at `0x1a` (Sony's usual address) and may need the SoC to supply the clock. See [Adapting](#adapting).

## Install (Armbian)

```sh
sudo armbian-add-overlay imx_415.dts
sudo reboot
```

`armbian-add-overlay` compiles with `dtc` without the C preprocessor, which is why the file uses plain numbers instead of `#include` macros (`RK_PC6` = `22`, `GPIO_ACTIVE_HIGH` = `0`).

The base DTB must be the vendor one. `/boot/armbianEnv.txt` needs:

```
fdtfile=rockchip/rk3566-radxa-zero3.dtb
```

Armbian's vendor image sets this. If you switch an existing mainline install to the vendor kernel with `apt`, add it yourself: the mainline name (`rk3566-radxa-zero-3w.dtb`) does not exist in the vendor DTB folder and the board will not boot.

Other systems: compile with `dtc -@ -I dts -O dtb -o imx415.dtbo imx_415.dts` and load the `.dtbo` with your bootloader's overlay mechanism.

## Check it works

```sh
dmesg | grep -E "imx415|csi2-dphy0"
# imx415 2-0037: Detected imx415 id 0000e0
# rockchip-csi2-dphy csi2-dphy0: dphy0 matches m00_b_imx415 2-0037:bus type 5
# (and no "clear unready subdev num: 1" from rkisp)

v4l2-ctl --list-devices          # rkisp_mainpath, rkisp_selfpath, ... appear
```

The image will be green and dark until a 3A engine (Rockchip `rkaiq`) runs. See below.

## Use with rkaiq (3A: auto exposure, white balance)

The ISP needs Rockchip's 3A engine to set exposure, gain, white balance and colour. Without it you get the raw default: a dark, green image.

1. **Install rkaiq for the RK356x ISP (ISP21).** Radxa's prebuilt package, v6.9.0, works with the 6.1 vendor kernel above:

   ```sh
   wget https://dl.radxa.com/tools/windows/camera_engine_rkaiq_rk3568_rkaiq_v6.9.0_arm64.deb
   sudo apt install -y ./camera_engine_rkaiq_rk3568_rkaiq_v6.9.0_arm64.deb libdrm2
   ```

   It installs `/usr/bin/rkaiq_3A_server` and the `rkaiq_3A` service, which starts 3A automatically whenever an app streams from `rkisp_mainpath`.

2. **Add an IMX415 tuning (IQ) file.** Rockchip ships none for ISP21. Firefly's ISP21 IMX415 file works:

   ```sh
   IQ=/etc/iqfiles/imx415_CMK-OT2022-PX1_IR0147-50IRC-8M-F20.json
   sudo wget -O $IQ "https://gitlab.com/firefly-linux/external/camera_engine_rkaiq/-/raw/rk356x/firefly-5.10/rkaiq/iqfiles/isp21/imx415_CMK-OT2022-PX1_IR0147-50IRC-8M-F20.json"
   ```

3. **Name it the way rkaiq looks for it.** rkaiq loads `/etc/iqfiles/<sensor>_<module>_<lens>.json`, using the module and lens names from this overlay (`rockchip,camera-module-name`, `rockchip,camera-module-lens-name`). Case matters.

   ```sh
   sudo ln -sf $(basename $IQ) /etc/iqfiles/imx415_RADXA-CAMERA-4K_default.json
   ```

4. **Optional: fixed 30 fps.** By default auto exposure lowers the frame rate to 20 fps in dim light to gain exposure time. To keep 30 fps (it uses more gain instead):

   ```sh
   sudo python3 - $IQ <<'EOF'
   import json, sys
   d = json.load(open(sys.argv[1]))
   m = d["main_scene"][0]["sub_scene"][0]["scene_isp21"]["ae_calib"]["CommCtrl"]["AecFrameRateMode"]
   m["isFpsFix"], m["FpsValue"] = 1, 30
   json.dump(d, open(sys.argv[1], "w"), indent="\t")
   EOF
   ```

5. **Restart and check.**

   ```sh
   sudo systemctl restart rkaiq_3A
   journalctl -t rkaiq -b | grep "sysctl_init success"   # shows the IQ file it loaded
   v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
     --stream-mmap=3 --stream-skip=90 --stream-count=1 --stream-to=frame.nv12
   ```

   `Bad media topology for: /dev/mediaN` lines are normal: they are the other media devices (decoders etc.). `/dev/media0` is the camera.

The tuning file comes from a different IMX415 module, so colours are close but not exact. Tune `cproc` (brightness/contrast/saturation/hue) and `wb_v21` in the JSON, then restart `rkaiq_3A`. For live tuning from a web page, see [zero-camera](https://github.com/timothyhalim/zero-camera).

## Reference images

Frames straight from this setup, no editing: Armbian vendor 6.1, this overlay, rkaiq with the IQ file above, IR-cut filter in, indoors under warm room light. Each is 1920x1080 from the ISP main path (full 3864x2192 sensor readout, scaled by the ISP), saved via the hardware H.264 → JPEG path. The module is mounted upside down, so the sensor's mirror + flip readout is on to make it upright.

**Default tuning** (IQ file as downloaded: neutral colour, auto white balance):

![Frame with default tuning](images/sample-default-tuning.jpg)

**Hand-tuned** (brightness, contrast, saturation, hue and manual white balance adjusted with [zero-camera](https://github.com/timothyhalim/zero-camera)'s tuning page):

![Frame with hand tuning](images/sample-tuned.jpg)

## Reference videos and the 4K bottleneck

5-second clips recorded straight from the ISP main path with the hardware encoder (Rockchip MPP via `mpph264enc` / `mpph265enc`), hand-tuned, GOP 30, into MP4:

| Clip | Resolution | Codec, bitrate | Real frame rate | Size |
|---|---|---|---|---|
| [sample-1080p-h264.mp4](videos/sample-1080p-h264.mp4) | 1920x1080 | H.264, 6 Mbit/s | **30 fps** | 3.5 MB |
| [sample-4k-h265.mp4](videos/sample-4k-h265.mp4) | 3840x2160 | H.265, 16 Mbit/s | **~11 fps** | 9.6 MB |
| (not included) | 3840x2160 | H.264, 20 Mbit/s | ~10 fps | 12 MB |

**The bottleneck is the RK3566's hardware video encoder**, not the sensor, ISP or CPU:

- The sensor reads out 3864x2192 at 30 fps, and the ISP outputs 3840x2160 NV12 at 30 fps: 4K still frames come out at full speed (`mppjpegenc` handles them fine).
- The H.264/H.265 encoder is rated for 1080p60, i.e. about 124 Mpixel/s. 4K30 needs 249 Mpixel/s, so the encoder manages about 11 fps at 4K, and the camera waits for it.
- At 1080p30 the encoder has headroom; this is the practical maximum for smooth video on this SoC.

So: smooth video at 1080p30, 4K for stills, or 4K video at ~11 fps (time-lapse or low-motion scenes). H.265 is slightly faster than H.264 and makes ~20% smaller files.

## The setup

Radxa Zero 3W with the IMX415 module on the 22-pin CSI connector, showing the live camera picture on an 800x480 HDMI screen:

| Board, camera and screen | Camera pointed at the monitor |
|---|---|
| ![Board, camera module and HDMI screen](images/setup-board-closeup.jpg) | ![Desk view: camera, screen and monitor](images/setup-desk.jpg) |

## What the overlay does

| Part | Setting |
|---|---|
| Sensor | `sony,imx415` on `i2c2` (pins `i2c2m1_xfer`), `reg = <0x37>` |
| Lanes | 4 (`data-lanes = <1 2 3 4>`) |
| Clock | `fixed-clock` 37.125 MHz: describes the module's own oscillator (the 22-pin connector carries no clock). The Rockchip driver's modes assume 37.125 MHz. |
| Power | `GPIO3_C6` as an always-on `regulator-fixed`. The sensor node does not claim it again (that would fail with `-EBUSY`). |
| Pipeline | sensor -> `csi2_dphy0` -> `rkisp_vir0` (ISP). `csi2_dphy_hw`, `rkisp`, `rkisp_mmu`, `rkcif`, `rkcif_mmu` enabled. |
| IQ file name | Module name `RADXA-CAMERA-4K`, lens `default`. rkaiq loads `/etc/iqfiles/imx415_RADXA-CAMERA-4K_default.json`. |

Required labels in the base DTB: `csi2_dphy_hw`, `csi2_dphy0`, `rkisp_vir0`, `rkisp`, `rkisp_mmu`, `rkcif`, `rkcif_mmu`, `i2c2`, `i2c2m1_xfer`, `gpio3`. Check with:

```sh
ls /proc/device-tree/__symbols__/ | grep -E "csi2_dphy|rkisp|rkcif|i2c2"
```

## Adapting

- **Nothing on I2C:** run `sudo i2cdetect -y -r 2` with the overlay loaded (the bus must be enabled). Set `reg` to the address that shows up, and rename the node (`imx415@37`) to match. To confirm it is an IMX415, read the chip ID: `sudo i2ctransfer -f -y 2 w2@0x37 0x31 0x1a r1` returns `0xe0`.
- **`xvclk mismatched` in dmesg:** set `clock-frequency` to your module's oscillator.
- **Module without its own oscillator:** a fixed-clock won't help; it needs a clock from the SoC (`CLK_CIF_OUT`), which the Zero 3W's 22-pin connector does not carry.
- **2-lane module:** set `data-lanes = <1 2>` in both places, if the driver has a 2-lane mode.

## Raw capture warning

Do not stream from `rkisp_rawwr0`. On this ISP (RK3566, ISP21) in normal (non-HDR) mode it crashes the kernel driver (NULL dereference in `dmatx_is_stream_stopped`). Raw capture needs the VICAP (`rkcif_mipi_lvds`) path, which this overlay does not set up.

## Credits

Started from the attempt in the Radxa forum thread [IMX415 camera for Zero 3W](https://forum.radxa.com/t/imx415-camera-for-zero-3w/25893) and Radxa's `radxa-zero3-radxa-camera-8m` overlay (the IMX219 version for the same board).
