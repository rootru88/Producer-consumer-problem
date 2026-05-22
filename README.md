# Producer-consumer-problem

A command-line concurrent system built in C++ using shared memory and POSIX semaphores to demonstrate process synchronization.

## Features
- Shared memory allocation using `mmap`
- Process creation using `fork`
- Strict alternating execution using POSIX semaphores
- Proper process cleanup and resource deallocation

## How to Run
g++ main.cpp -pthread -o app && ./app

## Technologies
- C++
- POSIX Threads/Semaphores (Linux/Unix API)
