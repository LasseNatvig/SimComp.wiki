The SimComp GUI provides a convenient way to write and test assembler programs. It includes (i.a.) a code editor with breakpoints, a performance graph and a execution table. The following sections will explain how to utilize these functions.


## Open program
Open a program by navigating to *File*&rarr;*Open*, use the shortcut *Ctrl+O*/*Cmd+O* or use the *File Viewer*. When a program has been selected the code editor-tab is automatically highlighted.

## Execute program
There are three possible ways to execute the program:
- `Run` - Executes the whole program from first to last instruction.
- `Step` - Executes one instruction given by the current program counter.
- `Next` - Executes all instructions before the next breakpoint in the code editor.

<b>Note:</b> It is possible to combine `Step` and `Next` execution.

When the simulation is done (program counter has reached an `HLT`-instruction) you'll have to reset the simulator to execute again. All functions associated with execution can be accessed either through the buttons in the *output* window, or through the *Build*-menu in the menu bar. 

## Editor
The editor makes it easy to create and change programs. Currently, it lacks some essential editor features like syntax highlighting and suggestions. However, it does have breakpoints.
### Breakpoints
Breakpoints are easily activated by pressing the leftmost line area in the editor. The line area is colored red when the breakpoint is activated. <b>Note:</b> Breakpoints are only effective through `Next` execution. 

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/breakpoints.png" width="400" height="250"/><br>
`Screenshot of the editor with breakpoints.`

## Execution table
The execution table, accessed through the *Execution*-tab, shows relevant information during `Step` and `Next` execution. The information includes: 
- Disassembled instructions
- Current and next program counter 
- Register values

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/execution-table.png" width="400" height="250"/><br>
`Screenshot of the execution table.`


## Memory Windows
*Memory Windows* are intended as tools for analyzing the simulator memory. Open a *Memory Window* by navigating *View&rarr;Memory Window&rarr;New Memory Window* or through the shortcut *Shift+M*. Next, you'll need to configure the window:
- Choose address area
- Choose memory type (Instruction or Data)
- Give the window a name

Press update to configure settings.
 
<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/memory-config.png" width="250" height="360"/><br>

The *Memory Window* provides two ways of displaying memory, either through a table with hexadecimal values, or as a bitmap. To access these you'll have to pull the configuration-part to the side.

### Table
The memory table displays the chosen memory area with hexadecimal values. The horizontal header labels specifies the base address, the vertical header labels specifies the 8 word offset. 

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/memory-table.png" width="400" height="250"/><br>
`Screenshot of table address area.`

### Bitmap
It is also possible to view the memory area as a bitmap by clicking the *Bitmap* tab. The bitmap shows the memory area by interpreting each word as a grayscale value. You'll have to set the width, height and pixel size. If the area is to big for the window you might lose some of the memory area.

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/memory-bitmap.png" width="250" height="300"/><br>
`Screenshot of bitmap address area.`

## Performance Window
To access the performance window navigate to *View*&rarr;*Performance* or use the shortcut *Ctrl+p/Cmd+p*. The performance window contains a plot of MIPS(Million instructions per second) versus time elapsed. The performance is updated every 100ms, this limits the usefulness to time consuming programs. 

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/performance-window.png" width="300" height="200"/><br>
`Screenshot of performance window.` 

## Styles
Currently, the application has three different styles that you can choose from:
- `Blank` White and gray style
- `QtDark` Solely dark style 
- `MSVS Dark` Dark MSVS inspired style

To change navigate to *View*&rarr;*Change style*&rarr;*Style of choice*. <b>Note</b> that some styles might not be compatible with your platform. 

<img src="https://github.com/LasseNatvig/SimComp/blob/gui_1.4/_Wiki/_img/msvs-style.png" width="450" height="320"/><br>
`Screenshot of the MSVS Dark style`