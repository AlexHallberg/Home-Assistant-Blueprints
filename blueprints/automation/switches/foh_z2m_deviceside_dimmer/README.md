# Friends of Hue Z2M dimmer (DeviceSide)

Turns a Friends of Hue switch (EnOcean PTM 215Z) paired to Zigbee2MQTT as a Green Power device
into a two-rocker light dimmer. The dimming runs on the bulb through
[DeviceSide](https://github.com/DeviceSide/DeviceSide), so it stays smooth and doesn't depend on
Home Assistant sending repeated brightness steps.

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
2. Create an automation from the blueprint, pick the switch, and choose the lights for each rocker.

## Behaviour

The switch has two horizontal rockers, each with I on the left and O on the right.

| Button | Position | Tap | Hold |
| --- | --- | --- | --- |
| 1 | Top rocker, I (left) | Top lights on | Dim top lights up |
| 3 | Top rocker, O (right) | Top lights off | Dim top lights down |
| 2 | Bottom rocker, I (left) | Bottom lights on | Dim bottom lights up |
| 4 | Bottom rocker, O (right) | Bottom lights off | Dim bottom lights down |

A press released within the hold time (0.4 s by default) counts as a tap. A longer press starts
`deviceside.raise_brightness` or `deviceside.lower_brightness`, and the release calls
`deviceside.stop`. Leave a rocker's lights empty to ignore it.

## Requirements

- Home Assistant 2024.10 or newer.
- The DeviceSide integration, installed from HACS and added through its config flow.
- The switch paired in Zigbee2MQTT with the Home Assistant integration enabled. The blueprint uses
  the device triggers Zigbee2MQTT announces for it, so they must not be turned off for the switch
  (its `homeassistant: device_automation` option).
- Target lights from an integration DeviceSide supports. For a Hue room, use the native Hue group
  entity rather than a Home Assistant light group so the room dims as one.

## Notes

- The switch has no `hold` events, only `press_N` and `release_N`. The blueprint tells a tap from
  a hold by timing the release.
- Holding a button for more than 7 seconds makes the switch send a Green Power commissioning
  broadcast. To stop that, press A0, A1 and B1 (buttons 1, 2 and 4) together for at least
  7 seconds.
- The blueprint follows the device, so renaming the switch in Zigbee2MQTT keeps working.
- The switch needs a Green Power proxy in range, such as a Hue bulb on the Zigbee2MQTT network.
