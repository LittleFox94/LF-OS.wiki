# Startup-modules

LF OS is a highly modular operating system. Every driver is it's own task and can be replaced at runtime. Why should anyone be forced to recompile the kernel to change startup-code?

The kernel has support for so called "startup-modules". This is a simple flat binary with a custom header to be loaded at 128MB right before starting the multitasking system. It can be used to initialize additional hardware, to draw a bootscreen ... It is also planned to launch tasks from these modules, which can be used to start initial driver-tasks.