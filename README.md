# User-Level Threads Library (uthreads)

## Project Overview

This project implements a **high-performance User-Level Threads Library in C++**.  
The library provides an API for managing concurrent execution within a single process by implementing a custom **Round-Robin (RR) scheduler**.

Unlike kernel threads, these threads run entirely in **user space**, meaning the library itself manages scheduling, context switching, and thread lifecycle without kernel intervention.

The library supports **up to 100 concurrent threads** and demonstrates several key **Operating Systems concepts** such as scheduling, signals, and context switching.

---

## Key Features

### Custom Scheduling

Implements a **Round-Robin scheduling algorithm** where each thread receives a fixed **CPU quantum**.

### Context Switching

Uses `sigsetjmp` and `siglongjmp` to perform **low-level context switching**, saving and restoring CPU registers and stack pointers.

### Virtual Timer

Uses the system timer `ITIMER_VIRTUAL` to measure **virtual CPU time** consumed by the process.

### Thread State Management

Manages the full thread lifecycle using the following states:

- **READY** – Thread is ready to run
- **RUNNING** – Thread currently executing
- **BLOCKED** – Thread paused until resumed

---

## Technical Implementation Details

### Thread 0 (Main Thread)

The main program thread is automatically initialized as **Thread 0** when the library starts.  
It uses the **process's original stack and program counter**.

### Memory Management

Each spawned thread receives a **dedicated stack of 4096 bytes**.

### Signal Handling

The library handles `SIGVTALRM` signals to trigger **preemptive scheduling** and switch between threads.

### Ready Queue Management

Threads waiting for execution are maintained in a **ready queue**, ensuring fair Round-Robin scheduling.

### Safe State Transitions

Special care is taken for threads that are **both sleeping and blocked**.  
Such threads return to the **READY state only when both conditions are cleared**.

---

## Theoretical Foundations

This project demonstrates several important **Operating Systems concepts**.

### User-Level vs Kernel-Level Threads

| Feature              | User-Level Threads | Kernel-Level Threads      |
| -------------------- | ------------------ | ------------------------- |
| Context switch speed | Fast               | Slower                    |
| Kernel involvement   | None               | Required                  |
| Parallel execution   | Limited            | Full hardware parallelism |

### Signals and Masking

Signal masking is used to protect **critical scheduling sections** and prevent race conditions.

### Address Translation

Manual manipulation of the **stack pointer and program counter** is performed using custom **address translation for jump buffers**.

---

## API Reference

| Function                          | Description                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| `uthread_init(int quantum_usecs)` | Initializes the library and main thread with a given quantum length (microseconds). |
| `uthread_spawn(void (*f)(void))`  | Creates a new thread running function `f` and adds it to the READY queue.           |
| `uthread_terminate(int tid)`      | Terminates the specified thread and frees its resources.                            |
| `uthread_block(int tid)`          | Moves the specified thread to the BLOCKED state.                                    |
| `uthread_resume(int tid)`         | Resumes a BLOCKED thread and returns it to the READY queue.                         |
| `uthread_sleep(int num_quantums)` | Puts the running thread to sleep for a specified number of quantums.                |

---

## Example Usage

```cpp
#include "uthreads.h"

void thread_function()
{
    while (true)
    {
        // Thread work
    }
}

int main()
{
    uthread_init(100000); // quantum = 100ms

    int tid = uthread_spawn(thread_function);

    while (true)
    {
        // main thread work
    }
}
```
