#### Game Project File Example

```json
{
   "version": "1.0",
   # this one is for some global non zipped resources
   "resourceFolders": 
   [
      "$(gameDir)/resources/models",
      # neat stuff for user mods
      "$(userDir)/game/mods/models"
   ],

   "defaultSettings":
   {
      # flag for autodetection of system capabilites
      "autodetect": false,
      "render":
      {
         # some stuff for render system
      }
   },

   # this one should work with bundles
   "data":
   {
      # character db gets all characters bundles from some folder
      "charactersFolders": ["$(gameDir)/resources/characters"],
      "locationsFolders": ["$(gameDir)/resources/locations", "$(userDir)/game/mods/locations"],
      "saveFolder": "$(userDir)/game/saves",
   }
}
```

Editor should inline this project config into the game. For settings, game should be able to create override for the default settings somewhere in the user's folder.

Internal editor structure for source files for the game project can be hardcoded for the first time. If it becomes clear that it is better to make it configurable, I will create a task for it.

:clipboard: Implement optimal settings autodetection (resolution as a first thing).

:clipboard: Implement parameters in the data manager, e.g. replace **$(gameDir)** with root folder of the game.

:memo: it seems, that it is better to detect user folder in the installation script & write the result to the settings.

Approximate project structure:

* :open_file_folder: Game Project
   * :page_facing_up: project.json
   * :open_file_folder: sources
      * :file_folder: models
      * :file_folder: scripts
      * :file_folder: meta
   * :open_file_folder: output
      * :page_facing_up: settings.json
      * :video_game: game
      * :open_file_folder: resources
         * :package: gameResources.pak
         * :open_file_folder: areas
             * :package: location.zip
         * :open_file_folder: actors
             * :package: ninja.zip