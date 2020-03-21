sevendays, a weekly scheduler for home automation

# How it works
## Commands
Sevendays has a list of commands to execute on a schedule. These commands can call any function,either predefined or from a library. Each command consists of a function to call and a defined set of arguments. The function, and argument set is defined during setup. The values of the arguments can be dynamically changed at runtime.

## Schedule
The schedule is an array structs. Each struct consists of a time element (execution tick) and a command element. The execution tick is the time during the week that the command will be executed.
