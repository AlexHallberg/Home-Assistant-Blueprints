# Changelog

## v2026.11.3 - 2026-11-26

- Changed: each rocker's section shows only the inputs its function uses, and is hidden when the
  rocker is not used. Uses blueprint input visibility, so Home Assistant 2026.11 or newer is now
  required. Inputs and behaviour are unchanged.

## v2026.11.2 - 2026-11-26

- Added: a function for each rocker, chosen at the top: Lights (default, as before), Lights and
  on/off devices, On/off devices, Custom actions (tap I/O, hold I/O and release after a hold) or
  Not used. Existing automations keep working unchanged.
- Changed: anything that can't dim (an on/off-only light or an on/off device) treats a hold like a
  tap, so hold I turns it on and hold O turns it off. Only dimmable lights are sent to DeviceSide.
- Fixed: a failed dim call no longer ends the run before the stop is sent.

## v2026.11.1 - 2026-11-26

- Changed: pick the switch as a device instead of typing the Zigbee2MQTT base topic and friendly
  name. The blueprint uses the device triggers Zigbee2MQTT announces, so renaming the switch keeps
  working. **Breaking:** automations made from v2026.11.0 need the switch selected again.

## v2026.11.0 - 2026-11-26

First release.

- Two-rocker (top 1/3, bottom 2/4) tap on/off and hold-to-dim for a Friends of Hue switch
  (PTM 215Z) on Zigbee2MQTT, dimming through DeviceSide.
