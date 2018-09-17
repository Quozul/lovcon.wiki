Welcome to the lovcon wiki!

## What's Lovcon?
Lovecon is an in-game console for your Löve 2D games. You are free to use or edit it's code to make it fit in your games. The console come with a file that let you edit console commands.

## How do I use it?
* Copy the file `console` in your game's folder
  * The console come with some cursors, you have to copy the `data` folder as well, or edit the source code
* Add this awesome line `console.registercallbacks()` in your `love.load()` function so all the callbacks will be registered with only one line
  * If you don't wan't to register all callbacks, you can still call them manually
* Open up the file `console/config.lua` and edit the properties
  * You can find a description of all commands on [this page](https://github.com/Quozul/lovcon/wiki/Config-file)
* Edit the commands in the `console/commands.lua` file
* The default key to open the console is `f1`, you can change it in the config file