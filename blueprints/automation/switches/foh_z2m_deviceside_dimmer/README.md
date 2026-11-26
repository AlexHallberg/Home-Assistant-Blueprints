# Friends of Hue Z2M dimmer (DeviceSide)

Turns a Friends of Hue switch (EnOcean PTM 215Z) paired to Zigbee2MQTT as a Green Power device
into a two-rocker controller. Each rocker can dim lights, switch on/off devices, or run your own
actions. The dimming runs on the bulb through [DeviceSide](https://github.com/DeviceSide/DeviceSide),
so it stays smooth and doesn't depend on Home Assistant sending repeated brightness steps.

For a Friends of Hue switch connected through the Hue bridge instead, see
[Friends of Hue pairs](../hue_foh_4button_pairs/) or
[Friends of Hue single + double click + hold](../hue_foh_4button_double_tap/).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.][import-badge]][import]

[import-badge]: https://my.home-assistant.io/badges/blueprint_import.svg
[import]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FAlexHallberg%2FHome-Assistant-Blueprints%2Fmain%2Fblueprints%2Fautomation%2Fswitches%2Ffoh_z2m_deviceside_dimmer%2Ffoh_z2m_deviceside_dimmer.yaml

## Setup

1. Pair the switch in Zigbee2MQTT, then press and release each of its four buttons once.
   Zigbee2MQTT announces a button action to Home Assistant the first time it sees it, so an
   action that has never happened has no trigger yet.
2. Create an automation from the blueprint and pick the switch.
3. Choose each rocker's function at the top. That rocker's section then shows only the inputs the
   function uses, and disappears when the rocker is not used.

## Buttons

The switch has two horizontal rockers, each with I on the left and O on the right.

| Button | Position |
| --- | --- |
| 1 | Top rocker, I (left) |
| 3 | Top rocker, O (right) |
| 2 | Bottom rocker, I (left) |
| 4 | Bottom rocker, O (right) |

A press released within the hold time (0.4 s by default) counts as a tap; a longer press is a hold.

## Functions

Each rocker has its own function:

| Function | Tap I / O | Hold I / O |
| --- | --- | --- |
| Lights (default) | Lights on / off | Dim up / down on the bulb; releasing stops the dim |
| Lights and on/off devices | Lights and devices on / off | Lights dim up / down; devices on / off |
| On/off devices | Devices on / off | Devices on / off |
| Custom actions | Your tap I / tap O action | Your hold I / hold O action, then your release action |
| Not used | Nothing | Nothing |

On/off devices can be switches, plugs, input booleans, fans, lights, covers, valves, media players,
climate, humidifiers and sirens. They are switched with `homeassistant.turn_on` / `turn_off`, so a
cover opens and closes.

## Lights that can't dim

A light counts as dimmable when it supports a color mode other than on/off. Anything that can't dim,
whether an on/off-only light or an on/off device, treats a hold like a tap: hold I turns it on and
hold O turns it off. Lights that can dim on the same rocker still dim. If a dim call fails (for
example, a light from an integration DeviceSide doesn't support), the run carries on, waits for the
release and still sends the stop.

## Requirements

- Home Assistant 2026.11 or newer, for inputs that show and hide with the chosen function.
- The DeviceSide integration, installed from HACS and added through its config flow.
- The switch paired in Zigbee2MQTT with the Home Assistant integration enabled. The blueprint uses
  the device triggers Zigbee2MQTT announces for it, so they must not be turned off for the switch
  (its `homeassistant: device_automation` option).
- Lights to dim from an integration DeviceSide supports. For a Hue room, use the native Hue group
  entity rather than a Home Assistant light group so the room dims as one.

## Notes

- The switch has no `hold` events, only `press_N` and `release_N`. The blueprint tells a tap from
  a hold by timing the release.
- Holding a button for more than 7 seconds makes the switch send a Green Power commissioning
  broadcast. To stop that, press A0, A1 and B1 (buttons 1, 2 and 4) together for at least
  7 seconds.
- The blueprint follows the device, so renaming the switch in Zigbee2MQTT keeps working.
- The switch needs a Green Power proxy in range, such as a Hue bulb on the Zigbee2MQTT network.
