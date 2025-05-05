The configuration options in the `config.yml` file

These can be edited in-game using the `/blu3print.global <config-key> <value>`

| Configuration | default  | description |
| :---:  | :---:   | :---: |
| blu3print.max-scale | 10 (multiplier) | Maximum scale of blu3print |
| blu3print.max-size` | 100 (blocks) |  Maximum size of any one side of a blu3print |
| blu3print.max-overall-size | 200 (blocks) | Maximum size of any one side of a blu3print times the scale |
| blu3print.cooldown | 500 (milliseconds) | Minimum time between using Blu3print items / writer |
| blu3print.hologram-ttl | 10 (seconds) | Time in seconds before a hologram disappears after being placed |
| blu3print.recipe.ingredients | PAPER, LAPIS_LAZULI, FEATHER | List of ingredients used in crafting the blu3print writer |
| blu3print.ignored-materials | AIR, WATER, LAVA, GRASS | List of materials to ignore when building / placing blu3prints |
| blu3print.update-check-interval | 24 | Number of hours to wait between update checks |
| **Placement** | blu3print.placement.* | Config specific to placement options for Blu3prints |
| *.alignment | center | Whether to place Blu3prints from the LEFT/RIGHT corner or CENTER |
| *.relative | true | Enables placement of Blu3prints rotated relative to the direction in which the player is looking |
| **Messaging** | blu3print.messaging.* | Fine tune messaging for the Blu3Print plugin |
| *.free-placement-message.enabled | true | Enable free placement message |
| *.force-placement-message.enabled | true | Enable force placement message |
| *.discount-placement-message.enabled | true | Enable discount placement message |
| *.update-available-message.enabled | true | Enable update available message on login to players |
| *.cooldown-message.enabled | false | Enable message to players when cooldown triggered |
| **Logging** | blu3print.logging.* | Fine tune messaging for the Blu3Print plugin |
| *.verbose | false | Enable expanded logging and error reporting |
| *.imported-blu3prints.enabled | false | Should server log all imported cache blu3prints on start-up |
| *.update-level | PATCH | What sematic level to notify about new plugin updates for e.g. MAJOR/MINOR/PATCH/NONE |
