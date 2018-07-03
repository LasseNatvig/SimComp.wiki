The SimComp GUI provides a convenient way to write and test assembler programs. It includes (i.a.) a code editor with breakpoints, a performance graph and a execution table. The following sections will explain how to utilize these functions.


### Open program
Open a program by navigating to *File*&rarr;*Open*, use the shortcut *Ctrl+O*/*Cmd+O* or use the *File Viewer*. When a program has been selected the code editor-tab is automatically highlighted.

### Execute program
There are three possible ways to execute the program:
- `Run` - Executes the whole program from first to last instruction.
- `Step` - Executes one instruction given by the current program counter.
- `Next` - Executes all instructions before the next breakpoint in the code editor.

<b>Note:</b> It is possible to combine `Step` and `Next` execution.

When the simulation is done (program counter has reached an `HLT`-instruction) you'll have to reset the simulator to execute again. All functions associated with execution can be accessed either through the buttons in the *output* window, or through the *Build*-menu in the menu bar. 

### Editor
The editor makes it easy to create and change programs. Currently, it lacks some essential editor features like syntax highlighting and suggestions. However, it does have breakpoints.
#### Breakpoints
Breakpoints are easily activated by pressing the leftmost line area in the editor. The line area is colored red when the breakpoint is activated. <b>Note:</b> Breakpoints are only effective through `Next` execution. 

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/breakpoints.png" width="400" height="250"/><br>

### Execution table
The execution table, accessed through the *Execution*-tab, shows relevant information during `Step` and `Next` execution. The information includes: 
- Disassembled instructions
- Current and next program counter 
- Register values

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/execution-table.png" width="400" height="250"/><br>
`Screenshot of the execution table.`

Setting breakpoint is done through the *Editor*
### Memory Windows
*Memory Windows* are intended as tools for analyzing the simulator memory. Open a *Memory Window* by navigating *View&rarr;Memory Window&rarr;New Memory Window* or through the shortcut *Shift+M*. 
- #### Map

- #### Display
### Performance Window

### Styles