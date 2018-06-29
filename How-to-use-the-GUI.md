The SimComp GUI provides a convenient way to write and test assembler programs. It includes (i.a.) a code editor with breakpoints, a performance graph and a execution table. In the following sections we will provide short explanations on how to utilize these functions. 


### Open program
Open a program by navigating to *File*&rarr;*Open* or use the shortcut *Ctrl+O*/*Cmd+O*. When a program has been selected the code editor-tab is automatically highlighted.

### Execute program
There are three possible ways to execute the program:
- `Run` - Executes the whole program from first to last instruction.
- `Step` - Executes one instruction given by the current program counter.
- `Next` - Executes all instructions before the next breakpoint in the code editor.

<b>Note:</b> It is possible to combine `Step` and `Next` execution.

When the simulation is done (program counter has reached an `HLT`-instruction) you'll have to reset the simulator to execute again. All functions associated with execution can be accessed either through the buttons in the *output* window, or through the *Build*-menu in the menu bar. 

### Execution table
The execution table, accessed through the *Execution*-tab, shows the current and the next program counter, 
### Breakpoints

### Memory Windows

### Performance Window

### 