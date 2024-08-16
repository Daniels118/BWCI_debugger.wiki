Most commands have been designed with the same syntax of original gdb commands, so if you are familiar with gdb it will be extremely easy for you to start.

### `advance`

`advance *ip`  
Continue the execution of the active thread until it reaches the given instruction address.

`advance line`  
Continue the execution of the active thread until it reaches the given source line number.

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

### `clear`

### `commands`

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
