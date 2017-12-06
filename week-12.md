could use printf if you really wanted to

noted that we need to save previous sp value, switch to kernel stack before calling interrupt handler in exception_handler.c

suggested we use global variables in exception_handler.c and the extern keyword to get at them in other files (like qcore.c) and to feed that information into the process_descriptor block elsewhere

Thread switching

management of ea, et, etc eret copies ea to pc and estatus to status, so this is a part of the information we have to preload on first run of the kernel

ea must be set with the correct pc for thread to run

For thread 0 when trap is called exception_handler is run, hardware is automatically saves things like ea
hardware should set status register such that no nested interrupts can occur (status bit should be set to 0)
saved status is restored

could save ea along with stack pointer to process descriptor block but not really necessary

use unsigned int* for stuff

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

recall that register to memory interactions require stw, ldw, mov and it's friends are for registers 

32 bit addressable addresses require movia, 16 bit can be tricked in with r0( )

Reread the basic computer reference for altera nios 2

?use .data

3 instructions for assembly equivalent to a =7 

4 for a = b (point ot b, get b, point to a, write to a)

Just movia to set pointer address into a register and store into there

Details about context switching 

