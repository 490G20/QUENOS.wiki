* Avoid use of (standard c) printf, use JTAG UART like in previous courses, (send numerical characters to enumerate each expected stage of program execution for easy checking 0 1 2 3, etc)

* We must make sure to put the address of the stack pointer into register SP itself for 1st run.

* SWI is missing actions to overwrite SP register.

* Dispatch method is only run on 1st run, note the similarities between the the dispatch method and the last parts of the interrupt_handler method.

* Ensure your dispatch method writes to the ea, sp (and estatus) register with correct initial values.

* the symbol ea should automatically be aliased to register 29 , which can make our code clearer

* For the future we will want to overwrite the estatus as well on 1st run along with ea and sp in the dispatch method. To enable interrupts (hardware or software, review)

* Don't mix use of printf near asm directives

* Print statements should be as simple as *jtag_uart = 'x';

* We need to save prev stack pointer to the c variable before overwriting register sp with the value of ksp, also correct it to the ldw operation.

* 1st dispatch must account for the fact that on initial dispatch values must unwind from 128 offset.

Review

* ea must contain desired PC value of new running process 

* on 1st run we don't need to worry about saving or zero-ing out register values we will be overwriting anyway

* software interrupts are not maskable
* when status is set to 0 don't allow interrupts from hardware sources?
