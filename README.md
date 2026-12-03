# 🎟️ xv6 Lottery Scheduler

A **ticket-based Lottery Scheduling algorithm** implemented in the **xv6 RISC-V teaching operating system**.

This project replaces the default **Round-Robin Scheduler** of xv6 with a probabilistic scheduling approach. Each runnable process receives a certain number of tickets, and the number of tickets determines its probability of getting CPU time.

Processes with **more tickets have a higher chance of being selected**, allowing CPU resources to be distributed proportionally among processes.

---

## 📌 Project Overview

**Lottery Scheduling** is a proportional-share CPU scheduling algorithm that uses randomly selected tickets to determine which process executes next.

During each scheduling decision, the scheduler performs the following steps:

1. Calculates the **total number of tickets** assigned to all `RUNNABLE` processes.
2. Generates a **random winning ticket**.
3. Identifies the process that owns the winning ticket.
4. Changes the selected process's state to `RUNNING`.
5. Increments the process's scheduling round counter.
6. Performs a **context switch** to execute the selected process.

**Example:**

Suppose three processes have the following ticket allocations:

| Process | Assigned Tickets | Scheduling Probability |
|---|---:|---:|
| Process A | 10 | 58.82% |
| Process B | 5 | 29.41% |
| Process C | 2 | 11.76% |
| **Total** | **17** | **100%** |

Over a large number of scheduling decisions, the CPU scheduling frequency should approximately follow the **10:5:2 ratio**.

---

## ✨ Features

- **Ticket-Based Scheduling:** Allocates CPU time according to each process's ticket count.
- **Default Ticket Allocation:** Assigns an initial ticket value to newly created processes.
- **Ticket Inheritance:** Child processes inherit their parent's ticket allocation through `fork()`.
- **Scheduling Statistics:** Tracks how many times each process has been selected.
- **Custom System Call:** Introduces `settickets()` to modify process ticket allocation.
- **Random Winner Selection:** Uses the provided pseudo-random number generator to select the winning ticket.
- **Process Monitoring:** Extends `procdump()` to display ticket counts and scheduling rounds.
- **Scheduler Testing:** Includes a dedicated `test_scheduler` user program.
- **Single-CPU Configuration:** Uses one CPU to make scheduling behavior easier to observe and evaluate.

---

## ⚙️ Implementation Details

### 1. Process Information

Two additional fields are introduced in the `struct proc` structure:

```c
int tickets;
int rounds;
```

- **`tickets`** – Stores the number of lottery tickets assigned to a process.
- **`rounds`** – Tracks how many times the process has been selected by the scheduler.

Every newly allocated process starts with the following default values:

```c
tickets = 10;
rounds = 0;
```

### 2. Ticket Inheritance Through fork()

When a process creates a child using `fork()`, the child inherits the parent's ticket allocation. However, its scheduling history starts independently.

```c
np->tickets = p->tickets;
np->rounds = 0;
```

This ensures that the child receives the same scheduling probability as its parent while maintaining a separate scheduling round counter.

### 3. settickets() System Call

A new system call, **`settickets()`**, is implemented to allow user programs to change their ticket allocation.

**Function declaration:**

```c
int settickets(int n);
```

The function accepts a positive integer representing the desired number of tickets.

**Example:**

```c
settickets(10);
```

The system call is integrated into xv6 through the following files:

```text
user/user.h
      ↓
user/usys.pl
      ↓
kernel/syscall.h
      ↓
kernel/syscall.c
      ↓
kernel/sysproc.c
```

This integration allows user-space programs to request ticket allocation changes through the kernel.

### 4. Lottery Scheduling Algorithm

The scheduler first calculates the combined ticket count of all processes in the `RUNNABLE` state.

A random winning ticket is then generated:

```c
int winner = rand() % total;
```

The scheduler traverses the process table while maintaining a cumulative ticket count. Once the cumulative count reaches the winning ticket, the corresponding process is selected.

The selected process is then updated:

```c
p->state = RUNNING;
p->rounds++;
```

Finally, xv6 performs a **context switch** and transfers CPU execution to the selected process.

### 5. Process Statistics and Monitoring

The existing `procdump()` function is extended to display additional scheduling information.

By pressing **`Ctrl + P`** in the xv6 shell, users can inspect the ticket allocation and scheduling history of individual processes.

**Example Output:**

```text
1 sleep  init tickets=10 rounds=37
2 sleep  sh tickets=10 rounds=17
4 run    test_scheduler tickets=10 rounds=121
6 runble test_scheduler tickets=5 rounds=60
8 runble test_scheduler tickets=2 rounds=29
```

The scheduling values may vary between executions because the algorithm uses random selection.

However, over time, processes with larger ticket allocations should generally accumulate more scheduling rounds.

---

## 🧪 Testing the Scheduler

The project includes a dedicated user-space program:

```text
user/test_scheduler.c
```

This program is used to test the proportional scheduling behavior by running processes with different ticket allocations.

**Example Usage:**

Execute the following commands inside the xv6 shell:

```bash
test_scheduler 10 &
test_scheduler 5 &
test_scheduler 2 &
```

Allow the processes to execute for some time and press:

```text
Ctrl + P
```

The process statistics will display the accumulated scheduling rounds and assigned tickets.

**Expected Scheduling Relationship:**

```text
10 Tickets > 5 Tickets > 2 Tickets
```

The scheduling rounds are not expected to match the exact ticket ratio at every moment because the selection process is probabilistic.

With enough scheduling decisions, the distribution should gradually approach the expected **10:5:2 ratio**.

---

## 📂 Files Modified

The following files were modified or added to implement the Lottery Scheduler:

| File | Purpose |
|---|---|
| `Makefile` | Adds the scheduler test program and configures single-CPU execution. |
| `kernel/proc.c` | Implements lottery scheduling, ticket initialization, inheritance, and process statistics. |
| `kernel/proc.h` | Adds ticket and scheduling round fields to the process structure. |
| `kernel/syscall.c` | Registers the new system call. |
| `kernel/syscall.h` | Defines the system call number for `settickets()`. |
| `kernel/sysproc.c` | Implements the kernel-side `settickets()` function. |
| `user/user.h` | Declares `settickets()` for user-space programs. |
| `user/usys.pl` | Generates the user-space system call entry. |
| `user/test_scheduler.c` | Provides a test program for evaluating lottery scheduling. |

---

## 🚀 Build and Run

### Requirements

To build and execute the project, the following tools are required:

- **Linux Environment**
- **RISC-V GNU Toolchain**
- **QEMU with RISC-V Support**
- **GNU Make**
- **Git**

### Step 1: Clone the Repository

```bash
git clone https://github.com/TamalNath963/xv6-lottery-scheduler.git
cd xv6-lottery-scheduler
```

### Step 2: Build xv6

Compile the operating system using:

```bash
make clean
make
```

### Step 3: Run xv6

Start the operating system with QEMU:

```bash
make qemu
```

### Step 4: Run the Scheduler Test

Inside the xv6 shell, execute:

```bash
test_scheduler 10 &
test_scheduler 5 &
test_scheduler 2 &
```

Press **`Ctrl + P`** to observe the scheduling statistics.

**Note:** This implementation uses the following Makefile configuration:

```makefile
CPUS := 1
```

A single-CPU configuration makes it easier to observe and evaluate the behavior of the lottery scheduling algorithm.

---

## 🗂️ Repository Structure

```text
xv6-lottery-scheduler/
│
├── kernel/
│   ├── proc.c
│   ├── proc.h
│   ├── syscall.c
│   ├── syscall.h
│   └── sysproc.c
│
├── user/
│   ├── test_scheduler.c
│   ├── user.h
│   └── usys.pl
│
├── Makefile
├── LICENSE
└── README.md
```

---

## 📚 Concepts Demonstrated

This project provides practical experience with several important operating system concepts:

- **CPU Scheduling:** Understanding and implementing scheduling algorithms.
- **Proportional-Share Scheduling:** Distributing CPU resources based on ticket allocation.
- **Process Management:** Managing process creation and execution.
- **Process State Transitions:** Understanding different process states.
- **Context Switching:** Transferring CPU execution between processes.
- **Kernel Synchronization:** Working with process locks and synchronization.
- **System Calls:** Extending xv6 with new kernel functionality.
- **User-Kernel Communication:** Connecting user-space programs with kernel services.
- **Process Inheritance:** Understanding how process attributes are inherited through `fork()`.
- **Randomized Algorithms:** Applying pseudo-random selection to CPU scheduling.

---

## 🖥️ About xv6

**xv6** is a teaching operating system developed as a reimplementation of Unix Version 6, originally created by Dennis Ritchie and Ken Thompson.

It follows the design principles of traditional Unix while targeting modern RISC-V architecture.

xv6 is primarily used in MIT's **6.1810: Operating System Engineering** course to help students understand operating system concepts through practical implementation.

**Official Resources:**

- [xv6 RISC-V Repository](https://github.com/mit-pdos/xv6-riscv)
- [MIT 6.1810 – Operating System Engineering](https://pdos.csail.mit.edu/6.1810/)

The original xv6 source code, documentation, copyright notices, and licensing remain attributed to their respective authors and contributors.

---

## 🙏 Acknowledgements

Special thanks to the **MIT PDOS group** and the xv6 contributors for developing and maintaining the xv6 RISC-V teaching operating system.

xv6 is inspired by Unix Version 6 and John Lions's *Commentary on UNIX 6th Edition*.

This repository contains additional modifications developed to implement and explore a ticket-based Lottery Scheduling algorithm in xv6 RISC-V.

---

## 👨‍💻 Author

**Tamal Deb Nath**

- **GitHub:** [@TamalNath963](https://github.com/TamalNath963)
- **Project:** [xv6-lottery-scheduler](https://github.com/TamalNath963/xv6-lottery-scheduler)

---

## 📄 License

This project is based on the original **xv6 RISC-V source code** and retains its original `LICENSE` file.

The original copyright notices, permissions, and licensing terms must remain intact.

This implementation is developed for **educational purposes**, focusing on CPU scheduling, proportional resource allocation, process management, and system call integration in xv6 RISC-V.
