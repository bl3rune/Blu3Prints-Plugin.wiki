The configuration options in the `config.yml` file

These can be edited in-game using the `/blu3print.global <config-key> <value>`

| Configuration | key | default  | description |
| :---:  | :---: | :---: | :---: |
| blu3print.max-scale | MAX_SCALE | 10 (multiplier) | Maximum scale of blu3print |
| blu3print.max-size` | MAX_SIZE| 100 (blocks) |  Maximum size of any one side of a blu3print |
| blu3print.max-overall-size | MAX_OVERALL_SIZE| 200 (blocks) | Maximum size of any one side of a blu3print times the scale |
| blu3print.cooldown | COOLDOWN| 500 (milliseconds) | Minimum time between using Blu3print items / writer |
| blu3print.hologram-ttl | HOLOGRAM_TTL | 10 (seconds) | Time in seconds before a hologram disappears after being placed |
| blu3print.recipe.ingredients | | PAPER, LAPIS_LAZULI, FEATHER | List of ingredients used in crafting the blu3print writer |
| blu3print.ignored-materials | | AIR, WATER, LAVA, GRASS | List of materials to ignore when building / placing blu3prints |
| blu3print.update-check-interval | UPDATE_CHECK_INTERVAL | 24 | Number of hours to wait between update checks |
| **Placement** | | blu3print.placement.* | Config specific to placement options for Blu3prints |
| *.alignment | ALIGNMENT | center | Whether to place Blu3prints from the LEFT/RIGHT corner or CENTER |
| *.relative | RELATIVE | true | Enables placement of Blu3prints rotated relative to the direction in which the player is looking |
| *.force-place-penalty | FORCE_PLACE_PENALTY | true | global toggle for force placement penalty functionality |
| **Messaging** | | blu3print.messaging.* | Fine tune messaging for the Blu3Print plugin |
| *.free-placement-message.enabled | FREE_PLACEMENT_MESSAGE | true | Enable free placement message |
| *.force-placement-message.enabled | FORCED_PLACEMENT_MESSAGE | true | Enable force placement message |
| *.discount-placement-message.enabled | DISCOUNT_PLACEMENT_MESSAGE | true | Enable discount placement message |
| *.update-available-message.enabled | UPDATE_AVAILABLE_MESSAGE | true | Enable update available message on login to players |
| *.cooldown-message.enabled | COOLDOWN_MESSAGE | false | Enable message to players when cooldown triggered |
| **Logging** | | blu3print.logging.* | Fine tune messaging for the Blu3Print plugin |
| *.verbose | VERBOSE_LOGGING | false | Enable expanded logging and error reporting |
| *.imported-blu3prints.enabled | IMPORTED_BLU3PRINTS_LOGGING | false | Should server log all imported cache blu3prints on start-up |
| *.update-level | UPDATE_LEVEL | PATCH | What sematic level to notify about new plugin updates for e.g. MAJOR/MINOR/PATCH/NONE |
