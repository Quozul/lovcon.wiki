# Commands
The default configuration of Lovcon comes with 6 commands as exemples

### Default commands
* **Lua:** Execute a lua script directly from the game
* **Print:** Prints a value or a string
* **Test:** This command is an exemple about arguments
* **Loop:** Execute a lua script every x seconds
  * This command is also an exemple about the memory and the update property
* **Exit:** Closes the game
* **Threadprint:** An exemple of messages being printed from threads

## Write your own commands
The file `console/commands.lua` should return a table of all commands.  
Each commands can have up to 7 properties:

* **string** `usage`
  * This is the message that will be printed in the console when an error occur

* **number** `requiredarguments`
  * Sets the amount of required arguments for the command to be executes, if the arguments given by the user is lower than the amount of required arguments the console will be the usage message

* **number** `arguments`
  * As the console splits arguments and give all the characters after it *including white spaces*, you must specify the amount of arguments you need for a command

* **string** `description`
  * Add a small description of the command, this is displayed bellow the command input of the console

* **boolean** `memory`
  * Enables of not the memory (*the default value is `false`*)

* **function** `execution(command, args, memory)`
  * This is the function called when the command is executed
  * 3 arguments are given when the function is called:
    * `command` contain all the characters after the last arguments *including spaces*
    * `args` contain all arguments depending on the amount of arguments specified in the `arguments` property
    * `memory` the memory of the command is also given if, in some cases, you need it (*see the `loop` command exemple*)
  * If you want to do your own argument checking and prints the `usage` message if something is wrong, you can `return true`, the console will automatically prints that message

* **function** `update(dt, memory)`
  * This function is called every time, even if the console is closed so you can execute commands based on the variable stored in the memory
  * 2 arguments are given:
    * `dt` which is the time between the last two frames [link](https://love2d.org/wiki/love.timer.getDelta)
    * `memory`, see above ↑