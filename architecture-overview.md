# Architecture overview

LF OS is designed as operating system with a microkernel. Every driver is it's own unprivileged task, communication with the hardware is done through API calls in the kernel. Programs can host "services" which can receive messages, which is the primary method to use hardware from user-programs. Some faster IPC methods will be implemented to make hardware-usage more efficient.

When completed, the kernel will only contain code for multitasking, memory-management and some primitive initializations (such as GDT, IDT and alike on i386). All higher functionality will come from separate tasks and can't crash the system.

More informations:
* [[services|services]]
* [[interaction between tasks|task interaction]]