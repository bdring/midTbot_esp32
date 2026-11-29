# Hardware Upgrade: I2C OLED Display & FluidNC Configuration

![MidTBot ESP32 OLED Final Build](images/midtbot_oled_final_build.png)

This upgrade adds a lightweight **0.96" I2C OLED status screen** (`SSD1306` / `SH1106` 128×64) directly to the MidTBot ESP32 V2 top cover, along with a ready-to-use **FluidNC** configuration and optional physical control buttons and silent stepper driver notes.

## Included Upgrade Files

- **3D-Printable Cover:** [`STL/midt_esp32_cover_V2_oled.stl`](../STL/midt_esp32_cover_V2_oled.stl)
  - Derived from [`STL/midt_esp32_cover_V2.stl`](../STL/midt_esp32_cover_V2.stl) with a `25.0 × 15.0 mm` viewing window and four `2.5 mm` diameter M2 mounting holes (`23.0 × 23.0 mm` pitch) centered over the ESP32 clearance zone (`X = -6.0 mm, Y = -17.0 mm`).
  - Prints flat on the build plate (`Z = 0` down) with **no supports required**.
- **Firmware Configuration:** [`Firmware/midtbot_esp32_v2_oled.yaml`](../Firmware/midtbot_esp32_v2_oled.yaml)
  - Targets **FluidNC** using `kinematics: midtbot:`, the V2 PCB GPIO map from [`PCB/Schematic_V2.pdf`](../PCB/Schematic_V2.pdf), `i2c0` OLED output, MicroSD card support, and `rc_servo` pen lift.

---

## Upgrade Bill of Materials

| Part | Qty | Notes |
| --- | --- | --- |
| 0.96" I2C OLED Display (`SSD1306` 128×64, 4-pin) | 1 | `3.3V` compatible (`27 × 27 mm` PCB, ~`23 × 23 mm` hole pitch). Verify pin order (`GND/VCC/SCL/SDA` vs `VCC/GND/SCL/SDA`). |
| M2 × 6 mm or M2 × 8 mm Screws + Nuts/Nylon Spacers | 4 | Mounts the OLED behind the cover top plate. Use nylon washers if needed to avoid shorting PCB traces. |
| 4-pin Silicone Jumper Wire / JST-XH Harness (~8–10 cm) | 1 | Keep thin and flexible; route clear of the stepper pulleys and belt. |
| *(Optional)* Normally-Open Pushbuttons | 1–4 | For Cycle Start, Feed Hold, Reset, or Home (`$H`). |
| *(Optional)* `TMC2208` or `TMC2209` StepStick Drivers | 2 | Drop-in silent upgrade for `U1`/`U2` (see notes below). |

---

## Wiring Guide (`PCB/Schematic_V2.pdf`)

Because the V2 PCB leaves the ESP32's hardware I2C pins (`GPIO21`, `GPIO22`) unused—and includes the parallel `J7` header on the left side—you can solder thin wires directly to the underside of `U3` (or unused `J7` pads) on the V2 board:

| OLED Pin | ESP32 Pin (`U3`) | PCB Location | Notes |
| --- | --- | --- | --- |
| `GND` | `GND` | `U3` pin 32 or pin 38 | Adjacent to `GPIO21`/`GPIO22` |
| `VCC` | `3.3V` | `U3` pin 1 (or `J7` pin 1) | Uses onboard 3.3V regulator (~20 mA draw) |
| `SCL` | `GPIO22` | `U3` pin 36 | Default ESP32 `I2C0 SCL` |
| `SDA` | `GPIO21` | `U3` pin 33 | Default ESP32 `I2C0 SDA` |

> [!WARNING]
> Double-check the `VCC` and `GND` silkscreen order on your OLED module before powering on—different `SSD1306` breakouts swap pins 1 and 2 (`GND/VCC` vs `VCC/GND`).

### Optional Physical Control Buttons

Wire normally-open tactile switches between the free GPIO below and `GND`, then uncomment the corresponding lines in [`Firmware/midtbot_esp32_v2_oled.yaml`](../Firmware/midtbot_esp32_v2_oled.yaml):

| Function | Recommended GPIO | `U3` / `J7` Pin | Internal Pull-Up |
| --- | --- | --- | --- |
| Cycle Start / Resume | `GPIO32` | `U3` / `J7` pin 7 | Yes (`:pu`) |
| Feed Hold / Pause | `GPIO33` | `U3` / `J7` pin 8 | Yes (`:pu`) |
| Reset / Abort | `GPIO16` | `U3` pin 27 | Yes (`:pu`) |
| Home (`$H` Macro) | `GPIO15` | `U3` pin 23 | Yes (`:pu`, keep NO at boot) |

*(Note: `GPIO34`, `GPIO35`, `GPIO36`, and `GPIO39` are also free on `U3`/`J7`, but ESP32 input-only pins lack internal pull-ups and require external 10 kΩ resistors to `3.3V` if used.)*

---

## Optional Silent Driver Upgrade (`TMC2208` / `TMC2209`)

The stock BOM specifies A4988 StepSticks in `U1` and `U2`. You can swap in `TMC2208` or `TMC2209` StepSticks for much quieter motion:

1. **Microstepping:** `MS1`, `MS2`, and `MS3` on `U1`/`U2` are left unconnected in [`PCB/Schematic_V2.pdf`](../PCB/Schematic_V2.pdf). Check your specific TMC carrier's default microstepping when `MS1`/`MS2` float (many default to 8× or 16× with internal pull-downs/pull-ups), and adjust `steps_per_mm` in [`Firmware/midtbot_esp32_v2_oled.yaml`](../Firmware/midtbot_esp32_v2_oled.yaml) accordingly (`16T` GT2 pulley on `200`-step motor = `6.25 × microstepping` steps/mm, e.g., `100.0` at 16× or `50.0` at 8×—verify with a 100 mm calibration move).
2. **Motor Current (`Vref`):** Set `Vref` conservatively for the `0.4 A` NEMA 14 motors (`STEPPERONLINE` 35×35×20 mm) so they do not overheat and soften the 3D-printed carriage.
3. **Direction Polarity:** TMC drivers spin opposite to A4988s on some boards; append `:low` (or remove it) on `direction_pin` in the YAML if an axis moves backward.

---

## Assembly & Firmware Setup

1. **Print the Cover:** Slice [`STL/midt_esp32_cover_V2_oled.stl`](../STL/midt_esp32_cover_V2_oled.stl) flat on the top face (`0.2 mm` layer height, PLA/PETG, no supports).
2. **Mount the OLED:** Place the 0.96" OLED inside the cover window and secure with 4× M2 screws and nylon washers/spacers. Use right-angle or low-profile soldered leads so wires clear the ESP32 (`U3`) below.
3. **Solder I2C Leads:** Connect `SDA`, `SCL`, `VCC (3.3V)`, and `GND` to the V2 PCB.
4. **Flash FluidNC & Upload Config:**
   - Install **FluidNC** on the ESP32 DevKit (`wifi` or `bt` build).
   - Upload [`Firmware/midtbot_esp32_v2_oled.yaml`](../Firmware/midtbot_esp32_v2_oled.yaml) as `config.yaml` via the FluidNC WebUI or `fluidterm`, then reboot.
   - If the OLED remains blank, change `i2c_address: 60` (`0x3C`) to `61` (`0x3D`) in `config.yaml`.
   - Calibrate `axes.z.motor0.rc_servo.min_pulse_us` / `max_pulse_us` and `steps_per_mm` for your specific pen mount and drivers before running [`Docs/samples/midthead.gcode`](../Docs/samples/midthead.gcode).
