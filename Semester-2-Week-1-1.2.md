* There are 3 cases we must account for when it comes to process dispatch
*   Very 1st dispatch of 1st process, which will have the QuenosDispatch method run on it
*   The 1st run of a new process that is that did not get dispatched from qmain.c, main method , QuenosDispatch method (the above case)
*   Any process being run again having been run once legitimately before. (Went through 1 of the 2 above scenarios)

* In QuenosNewProcess we should keep the offset value set for subtraction.

* As before, do not overwrite with assembly directives, if you do the C compiler will let you do whatever you want, however it may interfere with what is doing previously. Avoid the mix of C and assembly! Let C do the work for you wherever possible, avoid writing assembly wherever possible! It will all get translated down to assembly.

* Only places you should have assembly directives are in exception_handler and QuenosDispatch.
* Recommended to avoid the use of asm in QuenosNewProcess method and interrupt_handler.

* You should initialize all your threads QuenosNewProcess the same way. Leave the custom stuff for very 1st dispatch of 1st process, process by QuenosDispatch in that method only .

* Recall you have to save RA for nested subroutines and recover it.

* unsigned int* example_pointer = (unsigned int*) 0x69871;