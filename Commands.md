# Commands
| command | item held | description |
| ---- | ---- | ---- |
| `/blu3print.help` | | for help with the plugin |
| `/blu3print.give` | | to give a Blu3print to you |
| `/blu3print.give <player>` |  | to give a Blu3print to specified player |
| `/blu3print.import <name> <encoding>` | Blu3print Writer | to import a blu3print from text |
| `/blu3print` | Blu3print | open the Blu3print Menu |
| `/blu3print.name` | Blu3print | to name the held blu3print |
| `/blu3print.export` | Blu3print | to export the blu3print to chat |
| `/blu3print.rotate` | Blu3print | to rotate the blu3print once clockwise from direction the blu3print is facing |
| `/blu3print.rotate <rotation>` | Blu3print | to rotate the blu3print around direction the blu3print is facing |
| `/blu3print.face` | Blu3print | to change the direction the blu3print is facing to the next direction |
| `/blu3print.face <side>` | Blu3print | to change the direction the blu3print is facing to the specified direction |
| `/blu3print.turn <turn>` | Blu3print | to turn the blu3print from the direction the blu3print is facing |
| `/blu3print.duplicate` | Blu3print | to duplicate the blu3print |
| `/blu3print.scale` | Blu3print | to double the scale of the blu3print |
| `/blu3print.scale <scale>` | Blu3print | to set the scale of the blu3print |
| `/blu3print.config <config keys>` | Blu3print | [See section below](#Config-command) |
| `/blu3print.global <config keys>` | | [See config page](https://github.com/bl3rune/Blu3Prints-Plugin/wiki/Configuration) |

# Config command
Set / clear config using `/blu3print.config <key> <args[]>` while holding a blu3print

| key | UUID* | args[] | description |
| ---- | ---- | ---- | ---- |
| `CLEAR` | false | | Clear the player config |
| `HOLOGRAM_VIEW_X <layers>` | true | 0-2,4 | Only show X layers for hologram e.g. (0,1,2,4) |
| `HOLOGRAM_VIEW_Y <layers>` | true | 0-2,4 | Only show Y layers for hologram e.g. (0,1,2,4) |
| `HOLOGRAM_VIEW_Z <layers>` | true | 0-2,4 | Only show Z layers for hologram e.g. (0,1,2,4) |
| `HOLOGRAM_VIEW_XYZ <layers> <layers> <layers>` | true | 0-3 0 0-2  | Only show layers for hologram X(0,1,2,3) Y(0) Z(0,1,2) |

*Fields marked UUID true will be cleared when a different Blu3print is used


