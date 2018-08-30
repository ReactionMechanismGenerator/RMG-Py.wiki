# Introduction
The purpose of this page is to document the use of multiprocessing in RMG. Scoop has been found to increase the memory consumption until the OS's out of memory killer kills processes and the reaction generation stalls. Consequently, python's multiprocessing module is implemented for MAC and Linux and a deprecation warning is added to scoop functions.

# Implementation
Currently multiprocessing is implemented for reaction generation in rmgpy/rmg/react.py. The processes are spawned and closed within the function. The number of processes is determined based on the ratio of currently available RAM and currently used RAM. The user can input the maximum number of allowed processes from the command line. For each reaction generation the number of processes will be the minimum value either being the number of allowed processes due to user input or the value obtained by the RAM ratio.
The RAM limitation is employed, because multiprocessing is forking the base process and the memory limit (SWAP + RAM) might be exceeded when using too many processors for a base process large in memory. 

In python 3.4 new forking contexts 'spawn' and 'forkserver' are available. These methods will create new processes which share nothing or limited state with the parent and all memory passing is explicit. Once RMG is transferred to python 3 it is recommended to use the spawn or forkserver forking context to allow for an increased number of processes. 

# Use
Multiprocessing is employed from the command line using the -n command and the maximum number of processes the user want to use, here 4. The default is 1 process, only an integer value smaller than the number of available cpu is allowed. 

_python rmg -n 4 input.py_