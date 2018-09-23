# Config file
Lovcon comes with a config file to edit some default values, the config file is located in `console/config.lua`, here is a list of all properties you can edit:

* **Width and height:** The default size of the console

* **Font:** The default font of the console
  * **Note:** Changing the font can result to bugs
  * Leave it to `nil` to set the font to the current font used

* **Limit:** The maximum amount of logs saved, if the limit is reached, the older logs will be removed
  ** Leave it to `nil` to save all logs

* **Openkey:** The key that toggles the console
  * Default key: `f1`

* **Cursors:** Enables the cursors

* **Animations:** Enables animations