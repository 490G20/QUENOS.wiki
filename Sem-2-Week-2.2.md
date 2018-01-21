0) add debug flag for compiler --DDebug

# 1) Messaging
* need library routine to send something to process
* need service for receiving

* just pass an array of chars between 2 threads for initial proof of concept

* send(recipient, pointer_to_message_in_memory)
*   send routine does not need to block the sender process

*   must check state of the receiver, if it is block then must check WHY

*   ?if someone is blocked waiting for a message, then unblock them

*   have pointer to message in memory simply be something along the lines of char a[16] (will initialize with all garbage or 
*   zero values probably)

*   sender must relinquish kernel after it sends the message

* receive method could block self if it hasn't received the message yet
*   receive pops all messages until it runs out of messages to look at?

* message_struct could look something like the following, user code only needs to touch data field, kernel?/other only needs to interact with the links 
 
{
  Message* next_message;
  Message* past_message;
  char* message; // hardcap it instead for early proof of concept, later go to dynamic mem allocation
}

* must account for different scenarios
*   sender sends **before ** receiver thread runs receive method and prepares to receive
*   sender sends **after ** receiver  ""                         ""                  ""
*   multiple senders want to message the same threads

* Use process control block (pcb) have a queue/linked list for process messages

* Put pointer to message into appropriate place onto stack after the interrupt handler call, before the eret inside the exception_handler.c file?

future: dynamic memory allocation
* kernel needs to know where to get a process' messageS?
* Shared pool of memory, must allocate and deallocate properly

# 2) Timer (interrupts?)
* have field in process control block added for future time to wake up process
* insert processes blocked based on relative time offset delay 
*   need to intelligently insert sleeping threads into the right spot in queue
* use kernel count capability to countdown until when a process should wake up

easy proof of concept test
*   wake up after 2 seconds, print something, do 1 thread blocked by timer only
*   restrict to only 1 thread can be asleep at a time for simplicity

later do multiple requests and test proper insertion

test process can just do

while(1){
  sleep(2); //have right units for 2 seconds or w.e


  printString("CAN'T WAKE ME UP INSIDE");
}

Prove kernel can handle traps vs timer interrupts,

# 3) Asides

* sp is for local variables for a process not messages

* register gp is involved with the use of global variables
*   compiler sorts this out

* yes gp is initialized by startup code
* main is called by start up, works fine for 1 thread and 1 program because there is already an operating system present

* Because we are faking out all this with our own C program gp is ok for main, the computer thinks

* Previous code only had ea saved onto each stack

* Alternative solution: Avoid use of gp register altogether

* no global variables for processes
* have each thread have its own global space
* avoid static variables if possible
* pass pointers to global variables around, 
* restrict use of gp to kernel only, set gp to a value when you set register sp to ksp