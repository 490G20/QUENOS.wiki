* Re-emphasis on focus on basic 3 functions: block, relinquish, unblock and just hardcoding them in assembly language
* PCB stood for process control block
* You should have all relevant information (service to invoke, any arguments relevant aka other_pid for unblock) saved on stack, before invoking trap to enter exception handler
* Part of kernel's job is to know the stack of the process that was executing
October 26th 2017 (incomplete)
* PCB stands for process control block
* Some idiosyncrasies exist based on your C compiler for working assembly magic,


* Things can be made to run asynchronously when trap is invoked, entering kernel space and then 2 threads will continue executing
* RECOMMENDATION: Save everything and assume you will switch afterwards
* Kernel has it's own stack, each process has its own stack
* ipending is for determining source of hardware interrupt, don't write into it to differentiate kernel operations
* If you want to use VGA you may need to buy a different board


TODO:
* Determine which specific register is 1st argument in a C to assembly language call, should be in a large altera nios 2 documentation, possibly Section/Chapter 7 Application Binary Interface or something about Conventions for C compiler
* Confirm GitHub license
* Possibly use onQ to purchase additional board, (must fill out form and have faculty buy it)
* Just use numbers 1,2,3 rather than 1,2,4 no need to use bit differentiation for service (block, relinquish, unblock)
* Design consideration: when do you want to switch stacks? 1st call when in kernel or _________ ?
* Even more rudimentary test than 1 previously discussed, 1 process only that relinquishes, enqueue it back onto ready queue, it will be rerun when popped off ready queue, this will test it can save state and resume
* Get and install the correct university monitor program with your Quartus 2 IDE 
* Start pre-emptively working on a print utility to convert binary to ASCII  so it is ready to go when you start debugging and testing
* Note that when you are working on the Quartus 2 IDE to select DE2-115 not the DE0 board used in previous courses, there are some other architectural differences but the overall architecture should be the same


FUTURE:
* Multithread asynchronous considerations for interrupts
* Nested interrupt calls, how to manage the return address (RA)? Save RA before entering (kernel space?) or after?