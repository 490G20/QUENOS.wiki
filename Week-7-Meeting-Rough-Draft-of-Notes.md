* Re-emphasis on focus on basic 3 functions: block, relinquish, unblock and just hardcoding them in assembly language
* PCB stood for process control block
* You should have all relevant information (service to invoke, any arguments relevant aka other_pid for unblock) saved on stack, before invoking trap to enter exception handler
* Part of kernel's job is to know the stack of the process that was executing
October 26th 2017 (incomplete)


* Things can be made to run asynchronously when trap is invoked, entering kernel space and then 2 threads will continue executing
* RECOMMENDATION: Save everything and assume you will switch afterwards
* Kernel has it's own stack, each process has its own stack
* ipending is for determining source of hardware interrupt, don't write into it to differentiate kernel operations
* Just use numbers 1,2,3 rather than 1,2,4 no need to use bit differentiation for service (block, relinquish, unblock)


TODO:
* Determine which specific register is 1st argument in a C to assembly language call, should be in a large altera nios 2 documentation, possibly Section/Chapter 7 Application Binary Interface or something about Conventions for C compiler
* Confirm GitHub license
* Possibly use onQ to purchase additional board, (must fill out form and have faculty buy it)

FUTURE:
* Multithread asynchronous considerations for 