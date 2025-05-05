The Blu3print is composed of multiple sections that define the structure and composition of the design.

# Encoding Symbols
The following symbols are used withing the encoded string to represent different complex information
| Symbol | Meaning| Description |
| :---:   | :---: | :---: |
| ~ | HEADER_END | Defines the split between the HEADER and BODY sections |
| \| | COLUMN_END | Defines the end of a column within the BODY structure and as a high level separator between header sections |
| - | ROW_END | Defines the end of a row within the BODY structure and as a low level separator within header sections |
| . | DOUBLE_CHARACTER | Used within BODY to pre-empt the usage of two characters (normally one) to represent a mapped ingredient e.g. `.AB` |
| = | MAPS_TO | Used within HEADER ingredients map to define mappings | 
| : | MODIFIER | Used as a separator for the HEADER dimensions section | 
| ! | CONDENSED | Used as a shortcut in the HEADER ingredients to represent info from the COMPLEX DATA section |
| A | VOID | Used within the BODY to represent AIR |
| B-Z a-z AA-zz| MAPPED INGREDIENT | Ingredients mapped in header like B=STONE and used in body like `AB2AB4A` |
| 2+ | QUANTITY | Numbers only represent quantities in BODY and size in dimensions section or scale / rotation in Perspective section |

# Header
The header contains multiple sections that define the materials used in the Blu3print, the dimensions of it, the perspective from which the body section is captured, the scale multiple to time the dimensions by, and complex block data such as the direction that individual blocks are facing.

### Ingredients Map Section
This section defines the ingredients mappings for the encoded values in the BODY e.g.
- A is always AIR
- B=STONE
- C=WOODEN_PLANKS
- D=OAK_LOGS

### Dimensions of Blu3print Section
This simply defines the X : Y : Z sizes for the Blu3print
e.g. 2 : 4 : 8 >> 2X , 4Y, 8Z

### Perspective Information Section
Describes the perspective from which the body section was calculated
- N/S/E/W/U/D - Blu3print faces the direction North, South, East, West, Up, Down
- 0/1/2/3 - Blu3print is rotated 0 / 90 / 180 / 270 degrees clockwise from the direction it faces
- 1+ - Scale of to multiply the dimensions of the BLu3print by
> [!WARNING]
> Scale will be removed from encoding as of version 2.0 and functionality will be moved to `/blu3print.config` command

# Body
Encoded structure of the blu3print e.g.
- "B-" >> OAK_LOGS until, END OF ROW
- "BA-" >> 1 OAK_LOGS and then AIR until, END OF ROW
- "B2A-" >> 2 OAK_LOGS and then AIR until, END OF ROW
- "ACA|" >> AIR, OAK_PLANK, AIR until, END OF COLUMN
- "-" >> AIR until, END OF ROW

# Header V2 (in development will be the v2.0.0 release)

### Complex Data Section (in development)
**Will be used to represent complex block data for things like stairs/slabs/redstone e.g.**
- A=f:w  >> A = FACING WEST
- B=OAK_STAIRS
- C=h:t  >> C = HALF TOP

### Ingredients Map Section
**Will reference Complex Data**
- A=AIR
- B=STONE
- C=!ABC  >> C = OAK_STAIRS, FACING WEST, HALF TOP

### Dimensions of Blu3print Section
- Existing values...

### Perspective Information Section
- Existing values without scale...
