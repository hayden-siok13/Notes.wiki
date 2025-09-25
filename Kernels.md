# What is a Kernel in Operating Systems?
A Kernel is a core part of an operating system. It acts as a bridge between software applications and the hardware of a computer. The Kernel manages system resources such as the CPU, memory, and devices. It does this to ensure everything works together smoothly and efficiently. Kernels handle tasks like running programs, accessing files, and connecting to devices like printers and keyboards. 

## Types of Kernels
- Monolithic kernel: All OS services run in kernel space fast, but have less fault-isolation. Some examples include Unix, Linux, and Open VMS.
- Microkernel: minimal kernel functionality; most services moved to the user space for better reliability, but have more overhead. Some examples include Minix 3 and Mach.
- Hybrid kernel: these mix monolithic and microkernel ideas. Some services in kernel for speed, others isolated for safety. An example of this is the Windows NT family
- Nanokernel: extremely minimal kernel, provides only basic hardware abstraction; everything else is outside. Some examples of these kernels are Nemesis, XOK, and Aegis.
- Exokernel: separates protection vs. management; gives apps direct control over hardware abstractions so apps decide what abstractions to build. 

## What Functions do Kernels Perform?
Kernels are responsible for various critical functions that ensure smooth operation of the computer system. These functions include the following:
- Process Management: Scheduling and execution processes.
- Memory Management: Allocation and deallocation of memory space, managing virtual memory, handling memory protection and sharing. 
- Device Management: Managing input/output devices, providing a unified interface for hardware devices and handling device driver communication. 
- File System Management: Managing file operations and providing a file system interface to applications.
- Resource Management: Managing system resources (CPU time, disk space, network bandwidth). Mainly allocating and deallocating resources as needed.
- Security and Access Control: Enforcing access control policies like user permissions and authentication.
- Inter-Process Communication: Facilitating communication between process by providing mechanisms like message passing and shared memory. 

## How Kernels Work
- The kernel is the first part of the OS loaded into memory during boot. It stays resident while the system is running.
- It operates in a privileged mode (kernel mode), separate from user mode for applications; user apps can't directly access hardware or critical resources. 
- Applications make requests to the kernel via system calls. The kernel handles these by switching from user mode to kernel mode. 
- Kernel executes the requested operation (process creation, memory allocation, etc.).
- On completion, kernel returns results to user space.
- Kernel does context switching as needed to allow multitasking. 

## Kernel Major vs Minor


## How Kernels Can be Exploited

