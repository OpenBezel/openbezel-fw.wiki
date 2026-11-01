# OSD themes

The menu is drawn in one of the themes built into the firmware, and the theme can be
changed at any time from the menu itself (**OSD > Theme**; the choice is saved). A theme
combines an icon set, a color scheme, a layout (icon sidebar or icon row), a frame style
and a font. Four named themes come with OpenBezel; a build can include any of them, plus a
**custom** theme assembled from the parts (`menuconfig` > Menu themes, which also sets the
default a factory reset selects).

| theme | look | icons | layout | frame | font |
|---|---|---|---|---|---|
| [Midnight](#midnight) (default) | dark, rounded corners, translucent | multi-color | sidebar | rounded, drop shadow, pill selection | DejaVu Sans Bold |
| [Classic](#classic) | blue header, light body | multi-color | row | 3D bevel | DejaVu Sans Bold |
| [Minimal](#minimal) | light gray, thin lines | outline | row | outline | DejaVu Sans Bold |
| [Terminal](#terminal) | green on black | outline | sidebar | double line | DejaVu Sans Mono Bold |

All screenshots are rendered by the OSD simulator from the firmware's own menu code, on a
gray background (Midnight's panel is slightly translucent over the picture).

## Midnight

The default: a dark, slightly translucent panel with rounded corners and a drop shadow, multi-color icons in a sidebar, and an orange pill for the selection.

![Midnight menu](images/osd/midnight_menu.png) ![Midnight picture](images/osd/midnight_picture.png)

| Audio | Display |
|---|---|
| ![Midnight audio](images/osd/midnight_audio.png) | ![Midnight display](images/osd/midnight_display.png) |

| OSD | System |
|---|---|
| ![Midnight osd](images/osd/midnight_osd.png) | ![Midnight system](images/osd/midnight_system.png) |

| Information | Slider in the row |
|---|---|
| ![Midnight info](images/osd/midnight_info.png) | ![Midnight adjust_row](images/osd/midnight_adjust_row.png) |

Slider popup, volume and input bars, mode and no-signal popups:

![Midnight adjust_popup](images/osd/midnight_adjust_popup.png)

![Midnight volume](images/osd/midnight_volume.png)

![Midnight input](images/osd/midnight_input.png)

![Midnight mode](images/osd/midnight_mode.png)

![Midnight nosignal](images/osd/midnight_nosignal.png)

## Classic

A familiar monitor-menu look: a blue header with a row of multi-color icons, a light body and 3D beveled edges.

![Classic menu](images/osd/classic_menu.png) ![Classic picture](images/osd/classic_picture.png)

| Audio | Display |
|---|---|
| ![Classic audio](images/osd/classic_audio.png) | ![Classic display](images/osd/classic_display.png) |

| OSD | System |
|---|---|
| ![Classic osd](images/osd/classic_osd.png) | ![Classic system](images/osd/classic_system.png) |

| Information | Slider in the row |
|---|---|
| ![Classic info](images/osd/classic_info.png) | ![Classic adjust_row](images/osd/classic_adjust_row.png) |

Slider popup, volume and input bars, mode and no-signal popups:

![Classic adjust_popup](images/osd/classic_adjust_popup.png)

![Classic volume](images/osd/classic_volume.png)

![Classic input](images/osd/classic_input.png)

![Classic mode](images/osd/classic_mode.png)

![Classic nosignal](images/osd/classic_nosignal.png)

## Minimal

Light gray with dark text, single-color outline icons in a row, thin outlines and a teal accent.

![Minimal menu](images/osd/minimal_menu.png) ![Minimal picture](images/osd/minimal_picture.png)

| Audio | Display |
|---|---|
| ![Minimal audio](images/osd/minimal_audio.png) | ![Minimal display](images/osd/minimal_display.png) |

| OSD | System |
|---|---|
| ![Minimal osd](images/osd/minimal_osd.png) | ![Minimal system](images/osd/minimal_system.png) |

| Information | Slider in the row |
|---|---|
| ![Minimal info](images/osd/minimal_info.png) | ![Minimal adjust_row](images/osd/minimal_adjust_row.png) |

Slider popup, volume and input bars, mode and no-signal popups:

![Minimal adjust_popup](images/osd/minimal_adjust_popup.png)

![Minimal volume](images/osd/minimal_volume.png)

![Minimal input](images/osd/minimal_input.png)

![Minimal mode](images/osd/minimal_mode.png)

![Minimal nosignal](images/osd/minimal_nosignal.png)

## Terminal

Green on black in a monospace font, outline icons in a sidebar, double-line borders.

![Terminal menu](images/osd/terminal_menu.png) ![Terminal picture](images/osd/terminal_picture.png)

| Audio | Display |
|---|---|
| ![Terminal audio](images/osd/terminal_audio.png) | ![Terminal display](images/osd/terminal_display.png) |

| OSD | System |
|---|---|
| ![Terminal osd](images/osd/terminal_osd.png) | ![Terminal system](images/osd/terminal_system.png) |

| Information | Slider in the row |
|---|---|
| ![Terminal info](images/osd/terminal_info.png) | ![Terminal adjust_row](images/osd/terminal_adjust_row.png) |

Slider popup, volume and input bars, mode and no-signal popups:

![Terminal adjust_popup](images/osd/terminal_adjust_popup.png)

![Terminal volume](images/osd/terminal_volume.png)

![Terminal input](images/osd/terminal_input.png)

![Terminal mode](images/osd/terminal_mode.png)

![Terminal nosignal](images/osd/terminal_nosignal.png)
