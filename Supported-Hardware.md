# Supported hardware

OpenBezel is built for one board at a time: each board has a directory under `boards/`
on top of a chip's HAL under `hal/`.

## inTouch 15.6" monitor (`intouch156b`)

The first, and so far only, supported board: a 15.6-inch 1920x1080 monitor with HDMI and
USB-C inputs, built around a Realtek RTD2556 scaler.

| | |
|---|---|
| **Scaler** | Realtek **RTD2556T-EDP-CG** (LQFP156): 8051 MCU, HDMI and DisplayPort receivers, eDP transmitter, OSD |
| **Firmware flash** | GigaDevice **GD25Q16**, 2 MB SPI |
| **Crystal** | 14.318 MHz |
| **Panel** | 15.6" 1920x1080, eDP, 2 lanes at HBR (2.7 Gbit/s), 6 bits per color |
| **HDMI input** | TMDS clocks up to 200 MHz (up to 1080p60), HDCP 1.4, audio |
| **USB-C input** | DisplayPort Alt Mode: DisplayPort 1.1, up to 4 lanes at HBR, HDCP 1.4, audio |
| **Audio** | 3.5 mm headphone jack |
| **Controls** | four pinhole keys (UP, DOWN, ENTER, POWER) on a resistor ladder |
| **Indicator** | one bi-color (red / green) status LED |

### Identifying the board

* The stock firmware's EDID reports manufacturer **TCH**, product **0x0056**.
* The serial number on the sticker contains `INT156TKX`.
* With a host connected to the HDMI input's DDC lines, the scaler answers at I2C address
  **0x4A** (in ISP mode) and `tools/rtdflash.py --bus N id` reports a **GD25Q16**.

### What flashing needs

Nothing beyond a computer with an I2C connection to the monitor's **HDMI DDC lines** - on
Linux, a GPU's DDC bus shows up as `/dev/i2c-N`. The RTD2556 exposes its SPI-flash
controller on that bus, so the firmware is written over the HDMI cable, with the monitor
in place.

**Save the original firmware first** (`rtdflash.py dump`, see the README): it is the only way
back, and it contains the monitor's own HDCP keys, which must stay private.

If a flash goes badly wrong and the chip no longer answers on DDC, recovery means reading and
writing the SPI flash chip directly (an SPI programmer, with the chip removed from the board).

### What OpenBezel uses on this board

| function | |
|---|---|
| backlight | enable on GPIO P6.4, dimming on PWM5 (360 Hz) |
| panel power | GPIO P6.2 |
| status LED | green P7.7, red P9.2 (both active low; both = amber) |
| keys | LSADC channels A0 (POWER, ENTER) and A1 (UP, DOWN) |
| audio mute | GPIO P9.1 |
| flash write protect | GPIO P7.1 (held low: the flash status register stays locked) |

The full pin map is in the firmware repository (`boards/intouch156b/`).

## Other monitors

Other RTD2556 boards should need mainly a new `boards/<name>/` directory: the pin functions
(pinshare), GPIOs for the backlight, panel power and LED, the panel's timing and eDP link,
the key ladder levels, and an EDID. Monitors with other Realtek scalers need a new HAL as well.
