Welcome to the lovcon wiki!

## What's Lovcon?
Lovecon is an in-game console for your Löve 2D games. You are free to use or edit it's code to make it fit in your games. The console come with a file that let you edit console commands.

## How do I use it?
* Copy the file `console` in your game's folder
  * The console come with some cursors, you have to copy the `data` folder as well or edit the source code
* Open up the file `console/config.lua` and edit the properties
  * **Note:** Changing the font can result to bugs
  * Set `limit` to `nil` to save all logs
* Edit the commands in the `console/commands.lua` file
* The default key to open the console is F1, you can change it in the config file