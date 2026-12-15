# zmk-config-cirqueCorne

ZMK config for a handmade Corne (6 columns, 42 keys) with a Cirque trackpad on the right half.

Based on [Daniis99/zmk-config-cirqueCorne](https://github.com/Daniis99/zmk-config-cirqueCorne).

## Hardware

| Part | Details |
|------|---------|
| Controllers | nice!nano v2 (right half is central) |
| Trackpad | Cirque Pinnacle on the right half ([petejohanson/cirque-input-module](https://github.com/petejohanson/cirque-input-module)) |
| Display | SSD1306 OLED 128x32 on the left half only (the trackpad sits in its place on the right) |
| Firmware | ZMK v0.3, ZMK Studio enabled on the right half |

## Layout

Blank cell = transparent (uses the key from the layer below).

```
BASE
| TAB |  Q  |  W  |  E  |  R  |  T  |   |  Y  |  U  |  I  |  O  |  P  | BSPC |
|C/ESC|  A  |  S  |  D  |  F  |  G  |   |  H  |  J  |  K  |  L  |  ;  |  '   |
| SHFT|  Z  |  X  |  C  |  V  |  B  |   |  N  |  M  |  ,  |  .  |  /  | SHFT |
                  | GUI | LWR | SPC |   | ENT | RSE | RALT|

LOWER (hold LWR)
| TAB |  1  |  2  |  3  |  4  |  5  |   |  6  |  7  |  8  |  9  |  0  | BSPC |
| CTRL|     |     |     |     |     |   |  ←  |  ↓  |  ↑  |  →  |     |      |
| SHFT|     |     |     |     |     |   |     |     |     |     |     |      |
                  | GUI |*LWR*| SPC |   | ENT | RSE | RALT|

RAISE (hold RSE)
| TAB |  !  |  @  |  #  |  $  |  %  |   |  ^  |  &  |  *  |  (  |  )  | BSPC |
| CTRL|     |     |     |     |     |   |  -  |  =  |  [  |  ]  |  \  |  `   |
| SHFT|     |     |     |     |     |   |  _  |  +  |  {  |  }  |  |  |  ~   |
                  | GUI | LWR | SPC |   | ENT |*RSE*| RALT|

BOTH (hold LWR + RSE)
| TAB |UNLCK|     |     |C+AG+ESC|F12|   | F12 |  7  |  8  |  9  |  0  | BSPC |
|BTCLR| BT0 | BT1 | BT2 | BT3 | BT4 |   |     |  4  |  5  |  6  | KP- | KP+  |
| SHFT|     |     |     |     |     |   | KP. |  1  |  2  |  3  | KP/ | KP*  |
                  | GUI |*LWR*| SPC |   | ENT |*RSE*| RALT|

MOUSE (auto-enabled when the trackpad is touched)
|     |     |     |     |     |     |   |     |     |     |     |     |      |
|     | SCRL| RCLK| MCLK| LCLK| PREC|   |     |     |     |     |     |      |
|     |     |     |     |     |     |   |     |     |     |     |     |      |
                  |     |     |     |   |     |     |     |

SCROLL (hold SCRL)     trackpad movement scrolls
PRECISION (hold PREC)  one third pointer speed (x1)
```

| Key | Action |
|-----|--------|
| C/ESC | Tap: Escape, hold: Left Control |
| UNLCK | Unlock ZMK Studio |
| C+AG+ESC | Ctrl + AltGr + Escape |
| BTCLR / BT0-BT4 | Clear current Bluetooth profile / select profile 0-4 |

## Trackpad

- Pointer speed x3 (`zip_xy_scaler 3 1`).
- Tap = left click, secondary tap (corner) = right click.
- The mouse layer turns on when the trackpad is touched and turns off 400 ms after the last movement or when another key is pressed.
- It only activates if no key was pressed in the last 300 ms, to avoid palm touches while typing.
- The left home row keys (A to G) do not turn the mouse layer off, so double click and drag work.

Tuning lives in `boards/shields/cornecirque/cornecirque_right.overlay`.

## Display

- Left: static 32x32 Cosmere symbol (`boards/shields/cornecirque/cosmere_screen.c`).
- Right: no display. `CONFIG_ZMK_DISPLAY` must stay off there: driving a missing OLED on the shared I2C bus breaks the trackpad.

## Build and flash

1. Push to `main`; GitHub Actions builds the firmware.
2. Download the `firmware` artifact from the latest run.
3. Put each half in bootloader mode (double tap reset) and copy its `.uf2`:
   right half first, then left.
4. If ZMK Studio has saved keymap changes, use "Restore Stock Settings" to load the new keymap.

Flash `settings_reset` only if the halves stop pairing; it clears all Bluetooth bonds.
