# Introduction on OISC
The Cythan machine is OISC machine: One Instruction Set Computer.

This mean that when you code in Cythan, you don't use command, because there is only one command. You use argument of the same command.

Most of OISC computer machine work by making one very complex command that is a group of all the instruction of most needed commands. Cythan have use one simple command, but the way the machine is archtectured allow this simple command to make everything need to simulate a Turing machine.

# The architecture of the machine

The machine is compose of one line of memory cells. There are no extern data use by the machine whitch is needed for working.

The memory cells goes from -infinity to +infinity.

### The positive memory cells _(and zero)_

Every positive memory cells is composed of two integers.

The first cell (`0`) is the pointer cell:
* the first integer is for the pointer position.
* The second integer is for the pointer increment.

### The negative memory cells

Every negative memory cell is composed of one single integer.
