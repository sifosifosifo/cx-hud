# cx-hud — SIFO Edition

A modern, customizable and lightweight FiveM HUD for **Qbox** and **QBCore** servers.

This repository is a fork of [JustCxsper/cx-hud](https://github.com/JustCxsper/cx-hud), extended with additional HUD features, integrations and quality-of-life improvements by **SIFO**.

## Preview

### HUD
![HUD Preview](https://forum-cfx-re.akamaized.net/optimized/5X/1/9/9/b/199b67caa16ecc889a8542fa48526c5422b38a5b_2_690x387.jpeg)

### UI Editor
![Editor Preview](https://forum-cfx-re.akamaized.net/optimized/5X/3/6/a/a/36aa6d34a21b2d95ec3aca1cd18ec6449565ff80_2_690x387.jpeg)

### Vehicle HUD
![Vehicle HUD Preview](https://forum-cfx-re.akamaized.net/optimized/5X/1/8/5/0/1850db88e7eb0d015f08363913dd5934c827036b_2_690x387.jpeg)

### Notifications and Radio List 
![preview](https://res.cloudinary.com/mnopqwei/image/upload/v1797427237/Screenshot_2026-12-15_183511.png)

## Features

### Core HUD
- Customizable player HUD for Qbox and QBCore.
- In-game settings menu opened with `/hud`.
- In-game layout editor for moving and arranging HUD elements.
- Responsive interface designed to support resolutions up to 4K.
- Vehicle HUD with speed, RPM, gear, fuel and engine information.
- Dynamic minimap with street name, compass, current time and waypoint distance.
- Improved waypoint route display on the minimap.
- Configurable HUD elements, colors and warning thresholds.
- Personal layout settings are saved locally for each player.

### SIFO Additions

- **Integrated Notification System:** Displays success, error, warning and information notifications directly through the HUD.
- **Notification Customization:** Set notification volume and choose from nine screen positions in the `/hud` settings. Notification sounds are included, and notifications are layered above HUD elements.
- **Radio Player List:** Displays players connected to the current radio channel, highlights the local player and indicates who is currently talking. Uses pma-voice events.
- **Zone Status Indicator:** Adds a visual green/red zone status indicator, with support for the RedZone resource's `IsInGreenZone` export and the `hud:zoneStatus` event.
- **Custom Server Logo:** Supports a local logo image with configurable visibility, dimensions, scale, screen position and stacking order. An animated transparent logo asset is included.
- **Compass Direction Fix:** Corrected compass direction labels.
- **JG Vehicle Mileage:** JG vehicle mileage integration is enabled by default in this fork.

## Dependencies

Required:
- **Framework:** [Qbox](https://github.com/Qbox-project/qbx_core) or [QBCore](https://github.com/qbcore-framework/qb-core)
- **Voice:** [pma-voice](https://github.com/AvarianKnight/pma-voice)
- **Library:** [ox_lib](https://github.com/overextended/ox_lib)

Optional integrations:
- **Stress:** [jg-stress-addon](https://github.com/jgscripts/jg-stress-addon)
- **Vehicle mileage:** [jg-vehiclemileage](https://github.com/jgscripts/jg-vehiclemileage)
- **Zone status:** RedZone resource exposing `IsInGreenZone`

## Installation

1. Download or clone this repository.
2. Place the `cx-hud` folder inside your FiveM server's `resources` directory.
3. Make sure the resource folder is named `cx-hud`.
4. Ensure the dependencies are started before the HUD.
5. Add the following to your `server.cfg` (use the framework your server runs):

```cfg
ensure ox_lib
ensure pma-voice
ensure qbx_core
ensure cx-hud
```

For a QBCore server, use `ensure qb-core` instead of `ensure qbx_core`.

If you use Qbox, you may also want to configure `qbx_smallresources/qbx_hudcomponents/config.lua` and set:

```lua
hudComponents = {1, 2, 3, 4, 6, 7, 9, 13, 14, 19, 20, 21, 22}
```

## Usage

In-game, use:

```
/hud
```

The settings menu allows players to:
- Show or hide supported HUD elements.
- Change their character portrait.
- Switch speed units between MPH and KM/H.
- Toggle cinematic bars.
- Configure notification sound volume and notification position.
- Open the layout editor and customize the HUD arrangement.

## Configuration

Most server-side defaults can be changed in `config.lua`.

Some useful settings include:

| Setting | Purpose |
| --- | --- |
| `Config.Version` | Resource version used by the update system. |
| `Config.JGMileage` | Enables or disables JG vehicle mileage integration. Enabled by default in this fork. |
| `Config.Logo` | Controls the server logo, including image, dimensions, scale and position. |
| `Config.DefaultVisible` | Sets which HUD elements are visible by default. |
| `Config.MenuOptions` | Controls which HUD elements players can toggle in the settings menu. |
| `Config.Colors` | Defines the HUD color palette. |
| `Config.WarnHealth`, `Config.WarnHunger`, `Config.WarnThirst` | Sets status warning thresholds. |

To change UI colors, edit the values in `Config.Colors` in `config.lua`. Notification volume and position are saved locally through the HUD settings.

## Server Default Layout

Server owners can define a default HUD layout for players who have not saved a personal layout.

### Enable permission

Add an ACE permission to your `server.cfg`, changing `group.admin` if your server uses a different permission group:

```cfg
add_ace group.admin cx-hud.setdefaultlayout allow
```

### Save a default layout

1. Join the server with a player who has the permission.
2. Open `/hud` and select **Edit Layout**.
3. Arrange the HUD elements.
4. Select **Set Server Default** in the editor toolbar.
5. Enter a layout name and save it as the server default.

The layout is stored using FiveM's KVP system and persists across resource restarts. New players, and players who reset their personal layout, receive the server default. Existing personal layouts take priority.

### Reset the server default

Run this command in the server console or txAdmin console:

```
cx_resetdefault
```

Players can reset their own layout using the **Reset** button in the layout editor.

## JG Vehicle Mileage Integration

JG mileage support is enabled by default in this fork.

1. Install and start `jg-vehiclemileage`.
2. In `cx-hud/config.lua`, make sure this is enabled:

```lua
Config.JGMileage = true
```

3. To avoid displaying mileage twice, disable the mileage UI in the JG resource using its own configuration:

```lua
Config.ShowMileage = false
```

4. Restart the server.

The HUD reads the mileage value through the integration and displays it in the vehicle HUD. The displayed unit follows the HUD speed-unit setting.

To disable the integration, set `Config.JGMileage = false`.

## Exports

Other resources can hide, show or toggle the HUD. Start `cx-hud` before any resource that calls its exports.

```lua
exports['cx-hud']:hideHud()
exports['cx-hud']:showHud()
exports['cx-hud']:toggleHud()
```

## Notification Events

The notification client listens for these events:

```lua
-- Trigger a notification for a player
TriggerClientEvent('notifications:sendNotification', source, 'success', 'Your message', 5000)

-- Clear the notification display
TriggerClientEvent('notifications:closeUI', source)
```

Supported notification types are `success`, `error`, `warning` and `info`. The duration is in milliseconds.

## Credits

This project is based on [JustCxsper/cx-hud](https://github.com/JustCxsper/cx-hud).

Thanks to the original author and contributors for the original HUD, layout editor, integrations and community contributions:
- **JustCxsper** — Original cx-hud project.
- **Scorpion7162** — Major contribution to the original project.
- **Solaire** — Inventory image support logic.
- **ThatMadCap** — Minimap functionality reference.
- **Blaez** — Compass direction fix merged into the upstream project.

SIFO-specific additions and changes are maintained in this fork.

## License

This project retains the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
