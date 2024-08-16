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

`compile code [-raw] -- [expression]`  
Compile and execute `expression`. If expression is not provided on the same line, you will be prompted for multiple lines of code; to terminate the code block enter `end`.

`compile file [-raw] filename`  
Compile and execute the code from the provided file.

The code will be wrapped in a temporary script named `_gdb_expr_`. If you need to declare local variables, you must set the `-raw` flag and provide the full script definition.

### `condition`, `cond`

`condition n expression`  
Set a condition on breakpoint `n`.

`condition n`  
Remove the condition from breakpoint `n`.

### `continue`, `c`

Resume script execution.

### `define`

`define cmdname`  
Create a user defined command. You will be prompted for multiple lines of code; to terminate the code block enter `end`.

### `delete`, `d`

`delete`  
Delete all breakpoints. You will be asked for confirmation.

`delete n`  
Delete breakpoint `n`.

`delete display n`  
Delete the global display `n`.

### `directory`

`directory dir1 ... dirN`  
Add directory names to front of source path.

`directory`  
Clear source path.

### `disassemble`, `disas`

`disassemble [/m|/s]`  
Show ASM code around the current instruction.

`disassemble [/m|/s] [from,to]`  
Show ASM code between `from` and `to`. An instruction address can be absolute or relative to the current address; to use relative address simply prepend a `+` or a `-` to the offset.

The options `/m` and `/s` can be used to display original source lines, if available.

### `disable`

`disable`  
Disable all breakpoints.

`disable n`  
Disable breakpoint `n`.

`disable display n`  
Disable the global display `n`.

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
