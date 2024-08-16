Most commands have been designed with the same syntax of original gdb commands, so if you are familiar with gdb it will be extremely easy for you to start.

### `advance`

`advance *ip|linenumber`  
Continue the execution of the active thread until it reaches the given instruction address or line number.

### `backtrace`, `bt`, `where`

`backtrace`  
Print all frames in the active thread.

`backtrace n`  
Print all frames between current and current+n.

### `break`, `b`

`break`  
Set breakpoint at next instruction.

`break [file:]line [thread threadId] [if expr]`  
Set breakpoint at line number.

### `call`

`call script_name [arg0,...,argN]`  
Call a CHL script with optional parameters.

### `catch`

`catch syscall native_name`  
Pause the execution whenever the given native function name is called. To find out the native function name for a given CHL statement, please refer to [this page](https://github.com/Daniels118/blackandwhite_ci/blob/main/chlasm_ci/dev_doc/instruction_examples.txt).

`catch call script_name`  
Pause the execution whenever the given script name is called synchronous.

`catch run script_name`  
Pause the execution whenever the given script name is started in background.

### `clear`

`clear`  
Delete breakpoints at next instruction.

`clear *ip|[file:]linenumber`  
Delete breakpoints at given instruction address or line number.

### `commands`

`commands [breakpoint]`  
Define a list of commands to be executed when the specified breakpoint is hit.
If you omit the breakpoint ID, the command list will be attached to the last breakpoint set.
Each command must be entered on a separate line; to end the list, enter `end`.

### `compile`

### `condition`, `cond`

### `continue`, `c`

### `define`

### `delete`, `d`

### `directory`

### `disassemble`, `disas`

### `disable`

### `display`

### `down`

### `down-silently`

### `echo`

### `enable`

### `end` (script only)

### `eval`

### `fg`

### `finish`

### `frame`, `f`

### `help`

### `if` (script only)

### `ignore`

### `info`

### `jump`, `j`

### `kill`

### `list`

### `loop_break` (script only)

### `loop_continue` (script only)

### `make`

### `next`, `n`

### `nexti`, `ni`

### `output`

### `print`, `p`

### `printf`

### `quit`, `q`

### `return`, `ret`

### `run`, `r`

### `select-frame`

### `set`

### `shell`, `!`

### `show`

### `source`

### `step`, `s`

### `stepi`, `si`

### `tbreak`

### `thread`

### `undisplay`

### `until`, `u`

### `up`

### `updatechl` (custom)

### `watch`

### `whatis`

### `while` (script only)

### `x`
