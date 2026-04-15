# Multi-Container Runtime with Kernel Memory Monitor

## Project Overview
This project implements a lightweight container runtime in C along with a Linux kernel module for memory monitoring. The system allows multiple containers to run simultaneously under a supervisor process and enforces memory limits using kernel-space tracking.

The goal of this project is to understand operating system concepts such as process isolation, inter-process communication, synchronization, memory management, and scheduling.

---

## Architecture

The project has two main components:

1. User-Space Runtime (engine.c)  
The runtime acts as a supervisor process. It manages multiple containers, handles commands like start, run, ps, logs, and stop, and maintains metadata for each container. It also captures container output using a logging system.

2. Kernel-Space Monitor (monitor.c)  
The kernel module tracks container processes using their PIDs. It periodically checks memory usage and enforces limits. If the soft limit is exceeded, it logs a warning. If the hard limit is exceeded, the process is terminated.

---

## Features

- Multiple containers running under a single supervisor  
- Process isolation using namespaces  
- Command-line interface for container management  
- Logging system using a bounded buffer  
- Kernel-level memory monitoring  
- Soft and hard memory limits  
- Scheduling experiment support  

---

## Technologies Used

- C Programming  
- Linux System Calls (clone, exec, ioctl)  
- Linux Kernel Module (LKM)  
- Pipes and IPC mechanisms  
- POSIX Threads  

---

## How to Run

1. Build the project  
make

2. Load the kernel module  
sudo insmod monitor.ko

3. Verify device  
ls /dev/container_monitor

4. Start the supervisor  
sudo ./engine supervisor ./rootfs-base

5. Create container rootfs  
cp -a ./rootfs-base ./rootfs-alpha

6. Run container  
sudo ./engine run alpha ./rootfs-alpha /memory_hog

7. View logs  
sudo ./engine logs alpha

8. Check kernel logs  
sudo dmesg | tail

9. Stop container  
sudo ./engine stop alpha

10. Unload module  
sudo rmmod monitor

---

## Project Structure

engine.c – user-space runtime and supervisor  
monitor.c – kernel module for memory monitoring  
monitor_ioctl.h – shared definitions  
memory_hog.c – memory test workload  
cpu_hog.c – CPU workload for scheduling  
Makefile – build file  

---

## Output

The system demonstrates:
- Running multiple containers  
- Tracking container metadata  
- Logging container output  
- Communication between CLI and supervisor  
- Soft limit warning messages  
- Hard limit enforcement (process termination)  
- Scheduling behavior using different workloads  
- Clean shutdown without zombie processes  

---

## GitHub Repository

https://github.com/codewithkeerthanaM/os-multi-container-runtime

---

## Team Members

Keerthana M (PES2UG24CS638)  
Rehana N (PES2UG24CS678)  

---

## Conclusion

This project shows how container runtimes work internally by combining user-space control with kernel-level monitoring. It provides a clear understanding of how operating systems manage processes, memory, and system resources.
