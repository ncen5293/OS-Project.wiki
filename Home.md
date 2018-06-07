The program is ran in the terminal.
It will first ask for the the computer specs that relate to this program like size of memory, and number of disks.
Then it will let the user enter commands until they stop (Control-Z or Control-C for Linux).

A       - a new process has been created. 

Q       -The currently running process has spent a time quantum using the CPU.

t       -The process that is currently using the CPU terminates. It leaves the system immediately. Make sure you release the memory used by this process. 

d number file_name       -The process that currently uses the CPU requests the hard disk #number. It wants to read or write file file_name.

D number   -The hard disk #number has finished the work for one process.

m address   -The process that is currently using the CPU requests a memory operation for the logical address.

S r  -Shows what process is currently using the CPU and what processes are waiting in the ready-queue. 

S i  -Shows what processes are currently using the hard disks and what processes are waiting to use them.

S m  -Shows the state of memory.