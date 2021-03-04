### ValheimPlus is a feature-packed mod for Valheim. Use this documentation to learn how to fine tune the configurations for your game.

*For installation guidance, please see the installation documentation.*

## Configuration

Valheim Plus makes use of a `.cfg` file for configuring mod settings which are in [TOML](https://en.wikipedia.org/wiki/TOML") format. The `.cfg` file included with the mod installation, `valheim_plus.cfg` allows for fine-tuning different features and hotkeys.

The configuration settings are separated into sections by what the change is affecting. In order to use a feature in a section, you have set `enabled=true` under the section's heading. See the example Map section below.
            
**Example of configuration - Map:**
```
[Map]
enabled=false
; enable/disable Map changes

exploreRadius=100
; default 100 (float), the radius around each player that get explored

shareMapProgression=false
; default false (boolean), shares the map progress (reveal) across all players
; players need to be online to receive map progression
; only shares the map progression of people that have selected to be visible on the map

playerPositionPublicOnJoin=false
; default false (boolean), makes player position public on server map on server login.

preventPlayerFromTurningOffPublicPosition=false
; default false (boolean), prevents player from toggling visibility on server map.
```

The configurations above are the default configurations. If you set `enabled=true`, the settings will remain at their base-game defaults until you also modify the individual setting.