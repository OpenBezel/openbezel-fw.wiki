<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenBezel/openbezel-fw/refs/heads/main/images/openbezel_wordmark.svg">
  <img src="https://raw.githubusercontent.com/OpenBezel/openbezel-fw/refs/heads/main/images/openbezel_wordmark_light.svg" alt="OpenBezel" width="360">
</picture>

OpenBezel is open-source firmware for monitor scaler chips. It provides a complete replacement for the
firmware that runs a monitor's controller handling video pipeline setup and draws the on-screen menu.

It currently runs on the Realtek **RTD2556** in the **inTouch 15.6"** monitor - see
[Supported Hardware](Supported-Hardware).

## Features

* **Video** - HDMI and USB-C (DisplayPort Alt Mode) inputs, automatic or fixed input
  selection, any resolution the inputs accept, Full / Fit scaling, clean mode changes.
* **HDCP 1.4** on both inputs, using the monitor's own keys.
* **Audio** from both inputs, with volume and mute.
* **Picture** - brightness, contrast, saturation, sharpness, gamma, color temperature with
  user R/G/B gains, low blue light, dynamic contrast and picture modes.
* **On-screen menu** - graphical and themed, in five languages, with popups and hotkeys -
  see [OSD](OSD) and [OSD Themes](OSD-Themes).
* **DDC/CI** (MCCS 2.2) - the settings can be changed from the computer.
* **Persistent settings** - settings saved in flash after three seconds of inactivity.
* **Standby and Powersave** - monitor goes to sleep (display/backlight turned off) when no input is active.

## Getting started

> **Before flashing anything, save the monitor's original firmware.** It is the only way back
> if something goes wrong. See [Supported Hardware](Supported-Hardware#what-flashing-needs).

OpenBezel is built with SDCC, Meson and Ninja. A Docker image provides all of the reqired tools if
you don't want to install them on the host. Flashing goes over the HDMI cable's DDC lines - no extra hardware.
The repository's README has the build and flash commands.

## Pages

* [Supported Hardware](Supported-Hardware) - the boards OpenBezel runs on, and what flashing needs
* [OSD](OSD) - the on-screen menu: keys, settings, popups, languages
* [OSD Themes](OSD-Themes) - the built-in menu themes, with screenshots
