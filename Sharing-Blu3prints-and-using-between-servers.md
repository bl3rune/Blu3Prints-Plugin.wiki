Because Blu3prints are able to be exported to text, they can be shared and used by other people. The best part is they don't even have to be on the same server! This allows you to preserve your creations across servers or even showcase them online (visualiser website in the pipeline!)

### Exporting
Blu3prints can be exported by using a cartography table or by using the `/blu3print.export` command whilst holding the blu3print item.
It will be exported in the [format explained here in the wiki](https://github.com/bl3rune/Blu3Prints-Plugin/wiki/Exported-Blu3print-Data-Formatting-Explained) as copyable text sent to you in the in-game chat
![Export example](https://github.com/bl3rune/Blu3Prints-Plugin/raw/main/images/Export.png)

### Importing
To use the encoded blu3prints, simply run the command `/blu3print.import <name> <encoded-string>`
Importing existing Blu3prints on the same server will work, but in the background will reuse the same UUID as to not store duplicates
A means to import longer Blu3prints via a `/blu3print.multi-import` command is in the development pipeline atm

### UUIDs and Server management
Blu3prints used in the server already are stored in a cache while the server is running and stored in a file called `blu3print.json` when the server shuts down and loads from there back to the cache when the server starts back up. You can see an example of the UUID used in the image below
![UUID example](https://github.com/bl3rune/Blu3Prints-Plugin/raw/main/images/Completed.png)