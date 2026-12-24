# Home Alerts blueprints

Four small Home Assistant automation blueprints that tell you when something at home needs attention.

| Blueprint | What it does | Add it |
|---|---|---|
| [Lock left unlocked](blueprints/automation/home_alerts/lock_left_unlocked.yaml) | Warns when a lock stays unlocked, open or jammed at night | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fizakbo%2Fhome-alerts-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhome_alerts%2Flock_left_unlocked.yaml) |
| [Low batteries](blueprints/automation/home_alerts/low_batteries.yaml) | One summary of all low batteries, on chosen days | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fizakbo%2Fhome-alerts-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhome_alerts%2Flow_batteries.yaml) |
| [Camera offline](blueprints/automation/home_alerts/camera_offline.yaml) | Warns when Home Assistant marks a camera as unavailable | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fizakbo%2Fhome-alerts-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhome_alerts%2Fcamera_offline.yaml) |
| [Offline report](blueprints/automation/home_alerts/offline_report.yaml) | Daily list of offline devices, without false alarms after a restart | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fizakbo%2Fhome-alerts-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhome_alerts%2Foffline_report.yaml) |

## Install
Click **Import** in the table, or copy the address of a blueprint file and paste it in **Settings > Automations & scenes > Blueprints > Import blueprint**.

Then create an automation from the blueprint and choose your own notification action. Requires Home Assistant 2024.10 or newer.

## Message examples
Put one of these in the message of your notification action:

| Blueprint | Message |
|---|---|
| Lock left unlocked | `The door is still unlocked` |
| Low batteries | `Low batteries: {{ low \| join(', ') }}` |
| Camera offline | `Camera offline: {{ offline \| join(', ') }}` |
| Offline report | `Offline: {{ offline \| join(', ') }}` |

## Good to know
- **Low batteries** covers every battery sensor. Use *Entities to ignore* for phones and laptops. A device that is offline because its battery is empty gives no level: the offline report is there for that.
- **Camera offline** depends on the camera integration. Generic, FFmpeg and MJPEG cameras are not marked unavailable when the picture stops, so they give no alert.
- **Offline report** starts counting again when Home Assistant restarts, so a device must stay offline for the chosen time after a restart before it is listed.
- **Lock left unlocked** only sends a message. It never locks or unlocks anything. No message does not prove that the door is locked: a lock that is offline is not reported, and a restart of Home Assistant during the waiting time can cancel the warning for that night.

## Status
Adapted from automations used every day in a real home. The triggers, conditions and messages of all four were tested on Home Assistant 2026.12 with a fake device. Only the "Home Assistant start" trigger of *Camera offline* was checked for syntax without a real restart. Problems and ideas are welcome in the issues.

## License
MIT. Built with the help of Claude Code.
