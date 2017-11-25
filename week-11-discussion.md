* When setting up the project in the altera monitor program, make sure that the last tab for memory settings you use the same setting (imem exception vector, 0-20?) used in ELEC 371

Recover supervisors custom updated vendor exception handler code (same as ELEC 371) and integrate it with what we have
  * Reset goes to start not main
* Update qrequest to use pure assembly as he intended, this will better follow convention and leverage kernel saving context for us, let C compiler do some of this work for us
* C can call assembly lanuge subroutines just fine
* ? supervisor's updated vendor provided exception handler, use it
* this exception handler should handle all the stuff our manual asm directives do



Call interrupt handler 
* When trap is called we enter kernel space, various registers (including r4 of interest which gets the appropriate value according to the application binary interface documentation)
* After trap is called simply look onto the stack with the appropriate amount of offset to pull the information (what kernel function to do, and if applicable what pid for unblock) 
* exception handler should save all registers for you?
* take resulting stack pointer- the state of the thread, just save it in C
* we need only to manage the save user_stack pointer in C, and replace it with the kernel stack pointer in the exception handler as appropriate ?

Avoid use of asm( ) directives in C code
*This surrenders control to the C compiler and it may interact with other registers you don't explicitly list in your command or do it in ways you don't know/want
* makes compiler generate code/stuff

* Our current save and restore context methods with embedded asm may be redundant, as the supervisor updated vendor code maybe does it for us?

*? callInterruptHandler
* Pure assembly gives you full control

* application binary interface's part about saving registers is mainly for nested C calls

Faking out prior run history for 1st run 



