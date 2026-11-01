# On-screen display (OSD)

OpenBezel draws its own on-screen menu with the RTD2556's OSD hardware: a graphical,
themed settings menu, slider and hotkey bars, and short popups for the input mode and
for "no signal". Everything here is rendered by the firmware's own menu code - the
pictures on these pages come from the OSD simulator (`tools/osdsim/`), which runs that
code on a PC.

![The menu on the panel](images/osd/panel_midnight.png)

* Four built-in **themes**, switchable at run time - see [OSD Themes](OSD-Themes).
* Five **languages**: English, German, French, Spanish, Italian.
* Two **sizes** (1x / 2x), any **position** on the screen, and an automatic close timer.
* Every setting is also reachable over **DDC/CI** (MCCS), so desktop tools see the same values.

## Keys

The intouch156b has four front-panel keys: **UP**, **DOWN**, **ENTER** and **POWER**.

| | menu closed | menu open | editing a value |
|---|---|---|---|
| **UP / DOWN** | volume bar (the first press already changes it) | move the selection | change the value |
| **ENTER** | open the menu | open a page / start editing | finish editing |
| **POWER** | input picker | close the menu | close the menu |

The footer of every menu page repeats the keys (`UP/DN move  ENTER ok  PWR exit`).
List values wrap around at their ends, so every setting can be reached with UP and DOWN
alone.

## Menu

The menu has two levels: a list of categories, and one page of settings per category.
The categories are shown as icons - in a sidebar (vertical layout) or in a row under the
header (horizontal layout), depending on the theme. While a category is highlighted its
page is shown as a dimmed preview; ENTER opens it.

![Top level](images/osd/midnight_menu.png) ![A page](images/osd/midnight_picture.png)

| category | settings |
|---|---|
| **Picture** | Picture mode (Standard, Movie, Game, Text, Custom), Brightness, Contrast, Color temp (Cool, Normal, Warm, User), Red / Green / Blue gain (User), Low blue (Off, Low, Medium, High), Saturation, Sharpness, Gamma (Off, 1.8, 2.0, 2.2, 2.4) |
| **Audio** | Volume, Mute |
| **Display** | Input (Auto, Prefer HDMI, Prefer USB-C, HDMI, USB-C), Input dither, Display dither, Scaling (Full, Fit), WD blank, Mode popup |
| **OSD** | Language, Menu time (Off, 10 s, 30 s, 60 s), Theme, Menu size (1x, 2x), Slider (In row, Popup), H position, V position, Reset all |
| **System** | Boot logo, Backlight, Backlight level, Dynamic contrast, Powersave (Off, 5 s, 30 s, 2 min), Key repeat (Off, Slow, Normal, Fast), DDC/CI |
| **Information** | what is on screen and running (below) |
| **Exit** | closes the menu |

Some items exist only when the matching feature is built in (picture modes, user gains,
low blue light, dynamic contrast - `menuconfig`). **Picture mode** follows the settings:
change any picture setting by hand and it reads **Custom**. **Reset all** asks for ENTER a
second time before it restores the defaults.

Settings are saved automatically 3 seconds after the last change.

### Editing a value

ENTER on a numeric setting starts editing; UP and DOWN move the slider; ENTER finishes.
The **Slider** setting (OSD page) chooses where the slider appears:

| In row | Popup |
|---|---|
| ![Slider in the row](images/osd/midnight_adjust_row.png) | ![Slider popup](images/osd/midnight_adjust_popup.png) |

*In row* keeps the slider in the item's own line with the menu open; *Popup* closes the menu
down to a single bar low on the screen, so the picture being adjusted stays visible.

### Information page

![Information](images/osd/midnight_info.png)

Input, mode (resolution and refresh), horizontal frequency, pixel clock, HDCP state,
firmware version, the current theme and the panel's usage time.

## Hotkey bars and popups

| | |
|---|---|
| **Volume** (UP / DOWN with the menu closed) | ![Volume](images/osd/midnight_volume.png) |
| **Input picker** (POWER with the menu closed) | ![Input](images/osd/midnight_input.png) |
| **Mode** - for 10 seconds when a picture appears or the mode changes (Display > Mode popup) | ![Mode](images/osd/midnight_mode.png) |
| **No signal** - when no input has a picture | ![No signal](images/osd/midnight_nosignal.png) |

The hotkey bars close 3 seconds after the last key; the menu closes after the
**Menu time** of inactivity (or never, when it is Off).

## Size and position

**Menu size** draws the menu at 1x or 2x (every pixel doubled). **H position** and
**V position** place it anywhere on the screen, in percent; popups and bars stay centered.

![2x](images/osd/midnight_menu_2x.png)

## Languages

The menu language is a setting (OSD > Language); the build picks which languages are
included (`menuconfig`). The Picture page in each:

| English | Deutsch | Français |
|---|---|---|
| ![en](images/osd/lang_en.png) | ![de](images/osd/lang_de.png) | ![fr](images/osd/lang_fr.png) |

| Español | Italiano |
|---|---|
| ![es](images/osd/lang_es.png) | ![it](images/osd/lang_it.png) |

## Previewing without hardware

The OSD simulator compiles the firmware's menu code for the PC and renders what the panel
would show:

```
python3 tools/osdsim/osdsim_cli.py list                                   # themes, languages, dialogs, settings
python3 tools/osdsim/osdsim_cli.py render --theme classic --dialog picture -o picture.png
python3 tools/osdsim/osdsim_cli.py render --dialog adjust --slider popup --scale 2 -o adjust.png
python3 tools/osdsim/osdsim_cli.py all --theme terminal --lang fr -o out/   # every dialog
python3 tools/osdsim/osdsim_gui.py                                        # interactive
```

`--keys up,down,enter,power` presses keys after a dialog is up, `--set NAME=VALUE`
changes any setting, and `--signal 1920x1080@60` (or `none`) sets the source.
