# Changelog

## v2026.11.1 - 2026-11-26

- Changed: pick the switch as a device instead of typing the Zigbee2MQTT base topic and friendly
  name. The blueprint uses the device triggers Zigbee2MQTT announces, so renaming the switch keeps
  working. **Breaking:** automations made from v2026.11.0 need the switch selected again.

## v2026.11.0 - 2026-11-26

First release.

- Two-rocker (top 1/3, bottom 2/4) tap on/off and hold-to-dim for a Friends of Hue switch
  (PTM 215Z) on Zigbee2MQTT, dimming through DeviceSide.
