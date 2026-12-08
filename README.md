Tests for an XC8 compiler bug affecting pointers.

The bug is marked resolved in XC8 Version 4.00 and was absent before 2.00

Misguided merging (XC8-3230, XC8-1593)
In some instances, the compiler mistakenly merged differing blocks of assembly code, thinking they were identical. This was especially noticeable in switch() statements, where expressions in different cases differed only by a type cast. 

The scenario was triggered by a program where a void pointer could be cast to either a byte or word meaning there needed to be two different dereference operations, but as the entry parameters looked the same the compiler "folded" them into the same code.

The demo includes use of the MPLAB X simulator's simulated UART to provide a "console" so the program can write to standard out. This means the program can be compiled as a Windows console application for comparison.

The project configuration given should create a simulated UART tab which is found under the "Output" tab and typically over to the right.
