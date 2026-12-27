# Klipper Setup — ZeroG Mercury One.1 (Ender 5 CoreXY)

**Build:** Mercury One.1 CoreXY conversion on an Ender 5 frame · BTT Octopus Pro **v1.0** · triple independent Z · Sherpa Mini · Cartographer V4 · sensorless XY homing on TMC2209 · TMC2208 on Z · Raspberry Pi host with Klipper \+ web UI already running.

The config is now set for a **Pro v1.0**: HE0 is `PA2` and Driver 3's enable is `!PA0` (both swapped relative to v1.1). Don't run this file on a v1.1 board.

One thing still to check: **a Pro v1.0 can carry three different MCUs** — STM32F446, STM32F429, or STM32H723. The board revision doesn't tell you which. Read the chip itself before Stage 1\.

Everything marked `### VERIFY` in the config (32 of them) is a starting point, not a measurement.

---

## What the Mercury One.1 changes vs. a generic CoreXY

The Mercury homes **X and Y to maximum — the rear-right corner.** Both published Mercury One.1 Klipper configs I checked do this (`position_endstop == position_max` on both axes), so `homing_positive_dir: true` is set on both. If you home to the front-left instead, your machine will drive the toolhead into the wrong corner on the first `G28`.

Travel is set to **235 × 235 × 300**, matching a documented Mercury One.1 Ender 5 conversion. The CoreXY gantry buys you a little over the stock 220 × 220\. Measure yours — it depends on your toolhead.

Bed centre is therefore **117.5, 117.5**, which is what `zero_reference_position`, `safe_z_home`'s replacement, and all the macros use.

The `z_tilt` layout follows the Mercury reference: **two screws at the front, one at rear centre.** That's the opposite of the more common rear-two arrangement, so check yours before you run `Z_TILT_ADJUST`.

---

## Working out your leadscrew lead

> **Resolved for this build: TR8x8 on all three screws.** `rotation_distance: 8` and `max_z_velocity: 15` are now locked in rather than marked for verification. The method below is kept as reference — it's the kind of thing worth having in your project documentation.

You need `rotation_distance` for the three Z steppers, and it equals the screw's **lead** — how far the nut travels in one full turn. Not the pitch. On a multi-start screw those are different numbers, and that difference is the whole problem.

- **Pitch** \= distance between adjacent thread crests  
- **Starts** \= how many independent helical grooves are cut into the screw  
- **Lead \= pitch × starts** ← this is your `rotation_distance`

Nearly every T8 screw sold for 3D printers has a **2 mm pitch**. What varies is the number of starts, which gives you only three realistic answers: lead 2 (1 start), lead 4 (2 starts), or lead 8 (4 starts, sold as TR8x8). So you're not measuring a continuous quantity — you're picking one of three.

### Method 1 — count the starts (30 seconds, no power)

Look straight at the **cut end face** of the screw. Count how many separate thread grooves begin at that face and spiral away. One groove \= lead 2\. Two grooves entering opposite each other \= lead 4\. Four grooves at 90° \= lead 8\.

If the end is chamfered or burred and you can't tell, run a fingernail along one groove for a few centimetres and see whether it wraps back to where a neighbouring groove started.

### Method 2 — mark and turn one revolution

Decoupled from the motor, or with the motors disabled (`M84`):

1. Put a strip of tape on the coupler as a rotation index.  
2. Rest a caliper depth rod or dial indicator on the bed against a fixed frame reference; zero it.  
3. Turn the screw **exactly one full revolution** by hand.  
4. Read the displacement. That number *is* the lead.

You should land within a few tenths of 2, 4, or 8\. Round to the nearest one.

### Method 3 — measure it in Klipper (most reliable, do this anyway)

Method 2 over a single revolution has maybe 5% measurement error. Measuring over 50 mm cuts that by a factor of 25, and it verifies your whole Z chain — microsteps, gear ratio, wiring — not just the screw.

Leave `rotation_distance: 8` as-is for now. Get the bed to roughly mid-travel, then:

```
SET_KINEMATIC_POSITION Z=50 SET_HOMED=Z
G90
G0 Z100 F300
```

&nbsp;

That commands a 50 mm move with all three screws turning together (don't use `FORCE_MOVE` here — moving one screw alone racks the bed). Measure the **actual** bed displacement against a fixed reference with calipers or a dial indicator.

```
correct rotation_distance = 8 × (actual mm ÷ 50)
```

&nbsp;

| You measured | rotation\_distance | Screw |
| :---- | :---- | :---- |
| \~50 mm | 8 | TR8x8, 4 starts |
| \~25 mm | 4 | TR8x4, 2 starts |
| \~12.5 mm | 2 | TR8x2, 1 start |

&nbsp;

If your result isn't close to one of those three, don't just write the odd number in — something else is wrong (a wrong `microsteps`, a driver in the wrong mode, or a screw that isn't a T8 at all).

### Two follow-ups once you know

**Check all three screws match.** Repeat Method 1 on each. A mismatched screw in a triple-Z setup will make `Z_TILT_ADJUST` fight itself forever, and it looks exactly like a `z_positions` ordering error.

**Adjust `max_z_velocity` if it isn't 8\.** The config sets 15 mm/s, which suits a TR8x8. On a TR8x2 that's 450 rpm at the motor — far too fast, and you'll lose steps. Rough guide: 15 for lead 8, 8 for lead 4, 4 for lead 2\.

---

## Stage 1 — Flash the Octopus Pro

```sh
cd ~/klipper
make clean
make menuconfig
```

&nbsp;

First read the largest chip on the board — the square one near the middle. It will say `STM32F446`, `STM32F429`, or `STM32H723`. Then pick the matching row:

| Your chip | Bootloader offset | Clock reference |
| :---- | :---- | :---- |
| **STM32F446** (most common on Pro v1.0) | 32KiB bootloader | 12 MHz crystal |
| **STM32F429** | 32KiB bootloader | 8 MHz crystal |
| **STM32H723** | 128KiB bootloader | 25 MHz crystal |

&nbsp;

Common to all three:

| Setting | Value |
| :---- | :---- |
| Enable extra low-level configuration options | **Yes** (check first — it reveals the rest) |
| Micro-controller Architecture | STMicroelectronics STM32 |
| Processor model | *from the table above* |
| Communication interface | USB (on PA11/PA12) |

&nbsp;

Guessing here doesn't produce an error — it produces a board that flashes and then never enumerates.

```sh
make
```

&nbsp;

Copy `~/klipper/out/klipper.bin` to a FAT32 SD card **renamed `firmware.bin`**, insert, power cycle, wait 15 s. Success \= the card now shows `FIRMWARE.CUR`. Still `firmware.bin` means the flash didn't take (wrong bootloader offset, not FAT32, or card \> 32 GB).

```sh
ls /dev/serial/by-id/
```

&nbsp;

Paste that path into `[mcu] serial:`.

---

## Stage 2 — Sensorless wiring, before you power anything

Three physical prerequisites. Skip any one and homing silently misbehaves rather than erroring cleanly.

1. **Fit the DIAG jumper on the Driver 0 and Driver 1 sockets.** Without it the DIAG pin never reaches the MCU, and homing will run the carriage into the frame until you hit `M112`.  
2. **Unplug the physical X and Y endstop switches.** They share PG6/PG9 with the DIAG lines. Leave one plugged in and the pin reads permanently triggered — `G28` will complete instantly without moving.  
3. **Confirm your TMC2209s are in UART mode** on all six slots, not standalone. StallGuard doesn't exist in standalone mode.

Note that `hold_current` is deliberately absent from `[tmc2209 stepper_x]` and `[tmc2209 stepper_y]`. Klipper's docs are explicit: with a hold current set, the motor's current drops the moment contact is made, the carriage shifts while pressed against the rail, and the tuning process becomes unrepeatable. Don't add it back.

---

## Stage 3 — Install the Cartographer plugin

Do this before your first restart with the new config, or Klipper rejects the `[cartographer]` section.

```sh
curl -s -L https://raw.githubusercontent.com/Cartographer3D/cartographer3d-plugin/refs/heads/main/scripts/install.sh \
  | bash -s -- --klipper ~/klipper --klippy-env ~/klippy-env

cd ~
git clone https://github.com/Cartographer3D/cartographer_firmware.git
```

&nbsp;

Add to `moonraker.conf`:

```ini
[update_manager cartographer_plugin]
type: python
channel: stable
virtualenv: ~/klippy-env
project_name: cartographer3d-plugin
is_system_service: False
managed_services: klipper
info_tags: desc=Cartographer Plugin

[update_manager Cartographer Firmware]
type: git_repo
path: ~/cartographer_firmware
is_system_service: False
origin: https://github.com/Cartographer3D/cartographer_firmware.git
primary_branch: main
```

&nbsp;

Find the probe. USB: `ls /dev/serial/by-id/`. CAN: `~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`. Put whichever into `[mcu cartographer]`, delete the other line.

Upgrading from the old plugin? Remove any `[scanner]` sections — V4 uses `[cartographer]` and the two conflict.

---

## Stage 4 — Install the config and check directions

Drop `printer.cfg` into `~/printer_data/config/` and work through the `### VERIFY` markers. Then, printer powered, hand on the switch:

**1\. Both MCUs alive.** `STATUS` in the console. Then confirm both temperatures read room temperature — a thermistor reading −50 or 300 is a wiring or `sensor_type` problem, and Klipper will shut down mid-heat if you skip this.

**2\. Stall detection is wired.** Don't home yet. Just confirm the drivers are talking:

```
DUMP_TMC STEPPER=stepper_x
```

&nbsp;

If you get `Unable to read tmc uart 'stepper_x' register IFCNT`, the UART wiring or driver mode is wrong — fix that before anything moves. Repeat for each of the six drivers. The TMC2208s on Z are the likely offenders: BTT TMC2208 v3.0 boards ship set for standalone, and some revisions need a solder bridge for UART.

**3\. Motor directions.** Move each motor individually first:

```
FORCE_MOVE STEPPER=stepper_x DISTANCE=10 VELOCITY=20
```

&nbsp;

The toolhead moves diagonally — that's correct on CoreXY. Then check the combined axes:

```
SET_KINEMATIC_POSITION X=117.5 Y=117.5 Z=10
G0 X140 F1200
```

&nbsp;

Must move toward **\+X (right)**. Then `G0 Y140` must move toward **\+Y (rear)**. If X and Y are swapped, swap the `[stepper_x]` and `[stepper_y]` pin blocks. If one is mirrored, invert that stepper's `dir_pin`. A straight command producing diagonal motion is one inverted motor — same fix.

Getting this right matters more than usual here: the machine homes to the **rear-right maximum**, so an inverted axis means the first `G28` drives at the front-left hard stop with stall detection watching the wrong end.

**4\. Z direction.** One at a time:

```
FORCE_MOVE STEPPER=stepper_z DISTANCE=5 VELOCITY=5
```

&nbsp;

\+Z must **increase nozzle-to-bed distance**. The Ender 5 bed moves, so \+Z means the bed goes *down*. Repeat for `stepper_z1` and `stepper_z2`. All three the same way.

---

## Stage 5 — Tune sensorless homing

This is the part that takes real time. Do **one axis at a time**, and keep a finger over `M112`.

`driver_SGTHRS: 100` in the config is a placeholder. On a TMC2209, **255 is most sensitive, 0 is least.**

### Find maximum sensitivity

Put both carriages near the **centre** of their rails — on CoreXY this matters for both axes, every attempt.

```
SET_TMC_FIELD STEPPER=stepper_x FIELD=SGTHRS VALUE=255
G28 X0
```

&nbsp;

At 255 the axis should barely move or stop immediately. **If it doesn't stop, hit `M112`** — your DIAG jumper or pin config is wrong, and no amount of tuning fixes that.

Now walk SGTHRS *down* (less sensitive), re-centring the carriage and waiting \~2 seconds between attempts:

```
SET_TMC_FIELD STEPPER=stepper_x FIELD=SGTHRS VALUE=200
G28 X0
```

&nbsp;

The highest sensitivity (largest SGTHRS) that reliably drives all the way to the rail and stops is your **maximum\_sensitivity**. If you reach 0 with no movement at all, the wiring is wrong.

### Find minimum sensitivity

Keep decreasing. You're looking for the *lowest* sensitivity that still homes in a **single touch** — no clicking, no banging. That's **minimum\_sensitivity**.

### Compute the value you'll actually use

```
SGTHRS = minimum_sensitivity + (maximum_sensitivity − minimum_sensitivity) / 3
```

&nbsp;

Round to an integer, put it in `driver_SGTHRS`. Then repeat the whole procedure for `stepper_y`.

If the gap between min and max is under \~5, homing will be flaky — raise `homing_speed` a little and re-tune. Re-tune also after any change to run current, homing speed, or toolhead mass.

### Why the homing macros look the way they do

`[homing_override]` replaces `G28` entirely (there's no `[safe_z_home]` — the two can't coexist). The sequence is Y, then X, then Z at bed centre, and each XY home:

- **drops both motor currents to 0.5 A** — both CoreXY motors turn during either axis's home  
- **waits 2 seconds** before homing, so the driver's internal stall flag from the previous move has cleared  
- **moves 10 mm off the limit** afterward, so the next axis isn't homed while the other is jammed against its rail

Those three steps are the difference between sensorless CoreXY that works and one that randomly false-triggers. Homing speed is 20 mm/s \= `rotation_distance / 2`, Klipper's recommended starting point: too slow and there's no back-EMF for the driver to detect.

First real home, with your tuned values:

```
G28
```

&nbsp;

---

## Stage 6 — Cartographer calibration

Scan first — touch depends on it.

```
G28 X Y
CARTOGRAPHER_SCAN_CALIBRATE
```

&nbsp;

Step down with `TESTZ Z=-0.01` until the nozzle is \~0.1 mm off the bed (paper drags but slides), then:

```
ACCEPT
SAVE_CONFIG
```

&nbsp;

Then touch calibration. Confirm the reference position first:

```
G0 X117.5 Y117.5 F3000
G28 X Y
CARTOGRAPHER_TOUCH_CALIBRATE
SAVE_CONFIG
```

&nbsp;

Never finds a touch point → re-run with `MAX=` raised. Stops too early → `START=` above where it stopped.

---

## Stage 7 — Triple Z

```
G28
Z_TILT_ADJUST
```

&nbsp;

Each iteration should report a **smaller** range, converging under 0.0075 mm within 8 retries.

**If the range grows instead, stop immediately.** Your `z_positions` order doesn't match your stepper order. The config assumes Driver 2 \= front left, Driver 3 \= front right, Driver 5 \= rear centre. Swap entries until it converges — this is the most common triple-Z mistake and it will crank your bed into a wedge while looking like it's working.

Then `G32` is your homing-plus-levelling routine, and:

```
BED_MESH_CALIBRATE
SAVE_CONFIG
```

&nbsp;

---

## Stage 8 — Calibration order

**1\. PID.**

```
PID_CALIBRATE HEATER=extruder TARGET=245
SAVE_CONFIG
PID_CALIBRATE HEATER=heater_bed TARGET=100
SAVE_CONFIG
```

&nbsp;

**2\. Extruder rotation distance.** `22.6789511` with `gear_ratio: 50:10` is the Sherpa Mini nominal — a starting point, not a result. Mark 120 mm of filament, heat, then `G91` and `G1 E100 F60`. If 25 mm remains it pushed 95, so `new = 22.6789511 × (100/95)`. Repeat to within 1%.

**3\. Pressure advance.** Direct drive with a Sherpa Mini usually lands 0.02–0.06. `SET_PRESSURE_ADVANCE ADVANCE=0.04` to bracket by hand.

**4\. Input shaping.** The Cartographer's onboard ADXL345 means nothing to mount. Verify it first with `ACCELEROMETER_QUERY` — if the `cs_pin` is wrong for your revision, this is where you find out.

```
SHAPER_CALIBRATE
SAVE_CONFIG
```

&nbsp;

**5\. Raise acceleration.** `max_accel: 3000` is deliberately conservative for commissioning. Published Mercury One.1 builds run 10,000–30,000 with `max_velocity` 360–500. Walk up after input shaping, watching for ringing and skipped steps.

**6\. Flow.** Single-wall cube, measure, adjust in the slicer.

---

## Failure modes specific to this build

**`G28` completes instantly without moving.** A physical endstop is still plugged into PG6 or PG9. Unplug it.

**Homing drives into the frame and keeps going.** DIAG jumper not fitted, or `diag_pin` wrong. `M112`, then check the jumper.

**Homing works once, then false-triggers immediately.** The 2-second stall-flag delay got removed or shortened, or something is calling `G28 X` directly rather than through the override.

**X homes fine alone but not after Y.** The carriage isn't moving off the Y limit before X homes — that's what the `G0 Y{max-10}` in `_SENSORLESS_HOME_Y` is for.

**Homing behaviour drifts as the machine warms up.** Expected. StallGuard depends on coil resistance, which changes with motor temperature. If it's bad, tune warm rather than cold.

**`Unable to read tmc uart 'stepper_z' register IFCNT`.** TMC2208 not in UART mode. Jumpers under the driver, possibly a solder bridge.

**Z\_TILT\_ADJUST diverges.** `z_positions` order. Covered above.

**Homing Z errors immediately.** `homing_retract_dist: 0` must be in `[stepper_z]` — the Cartographer can't do a second approach.

**Bed mesh offset from reality.** Probe `x_offset`/`y_offset` wrong, or `mesh_min`/`mesh_max` unreachable given those offsets.

**One Z motor stalls under load.** 0.6 A on TMC2208s driving leadscrews is modest. Raise toward 0.8 and check the controller fan is actually spinning — 2208s throttle when hot.

---

## Sequencing note

Get through Stage 4 before anything cosmetic. On a Mercury conversion homing to the far corner with no physical endstops, a wrong motor direction and an untuned SGTHRS combine badly — the machine has no switch to save it. Stage 5 is the one to be patient with; everything after it is ordinary tuning.

If you hit a specific error, paste the console output and the relevant config block.

---

**Sources**

- [Klipper `generic-bigtreetech-octopus-pro-v1.1.cfg`](https://github.com/Klipper3d/klipper/blob/master/config/generic-bigtreetech-octopus-pro-v1.1.cfg) — board pin assignments  
- [Klipper TMC Drivers / Sensorless Homing](https://www.klipper3d.org/TMC_Drivers.html#sensorless-homing) — tuning procedure, CoreXY restrictions, macro pattern  
- [Klipper Config Reference](https://www.klipper3d.org/Config_Reference.html) — `z_tilt`, `homing_override`, `tmc2208`, `tmc2209`  
- [ZeroG Mercury One.1 documentation](http://docs.zerog.one/manual/build/mercury_eva) — Ender 5 / 5 Pro / 5 Plus CoreXY conversion  
- [seanhinkley81/Mercury-One `printer.cfg`](https://github.com/seanhinkley81/Mercury-One/blob/main/printer.cfg) — reference Mercury build: homes X/Y to max, triple-Z `z_positions` layout  
- [Klicky Probe — ZeroG Mercury One](https://jlas1.github.io/Klicky-Probe/Printers/ZeroG/Mercury_One/) — Ender 5 vs 5 Plus mesh bounds  
- [3docity — Mercury ZeroG (Ender 5\) build info](https://www.3docity.com.au/blogs/3dprinting/mercury-zerog-ender-5-mod-build-info-klipper-slicer-profiles) — 235 × 235 × 300 travel, X/Y endstops at max  
- [Cartographer 3D — Klipper Setup](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/klipper-setup), [Scan Calibration](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/scan-calibration), [Touch Calibration](https://docs.cartographer3d.com/cartographer-probe/installation-and-setup/software-configuration/touch-calibration)