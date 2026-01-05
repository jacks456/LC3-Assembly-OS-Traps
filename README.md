# LC-3 Linked List Manager & Trap Routines

**Background**
Linked lists are dynamic data structures that allow for efficient memory usage, but managing them in low-level assembly language requires manual pointer manipulation and rigorous stack management. This project implements a complete Linked List Manager in LC-3 Assembly, interfacing directly with the operating system's Trap Vector Table to handle custom I/O operations.

**The Program**
This project creates a Command Line Interface (CLI) that allows users to dynamically build and modify a linked list. Key technical features include:

* **Custom Trap Service Routines (TSRs):** Implemented custom system calls (TRAPs) for character input and output handling, modifying the system's Trap Vector Table to register these new routines.
* **Double Pointers:** Utilized pointers-to-pointers to handle edge cases, such as removing the head node or inserting into an empty list.
* **Runtime Stack Management:** Strictly adhered to the LC-3 calling convention, using the stack for parameter passing, return values, and preserving register state across nested subroutine calls.
* **Menu System:** Users can select options to Add, Remove, or Print nodes interactively.

**Compiling & Running**
To run this program, you will need the LC-3 Simulator.

1.  **Assemble:** Convert the assembly source files (`.asm`) into machine object files (`.obj`).
2.  **Load:** Load the resulting object files into the simulator.
3.  **Execute:** Set the PC to `x3000` and run.

**Examples**
*Sample Interaction:*

```text
Enter Option (1=Add, 2=Remove, 3=Print, 4=Quit): 1
Enter Value: 42
Node added.

Enter Option: 1
Enter Value: 15
Node added.

Enter Option: 3
List: 42 -> 15 -> NULL
