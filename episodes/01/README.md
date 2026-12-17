# Episode 1 · Building GS/OS 64 from scratch

[Watch Episode 1 on YouTube](https://youtu.be/6ehyRTgadMA) · [View the slides as a PDF](slides.pdf)

For the animated slides, [download the HTML slideshow](https://github.com/paulatwilson/my-life-in-8-bits-and-pieces/releases/download/ep01-first-boot/slides.html) and open it in your browser. Use the left and right arrow keys to move between slides and advance the diagrams.

[Build and run GS/OS 64 on macOS](code/README.md) · [Browse the Episode 1 snapshot](https://github.com/paulatwilson/my-life-in-8-bits-and-pieces/tree/ep01-first-boot/episodes/01/code)

## Code milestones

The video walks through how the system was built. The earliest saved snapshot already has all eleven steps working together. Use the links below to find the code for the main stages in that snapshot.

| Video steps | Milestone | Start here |
| --- | --- | --- |
| 1–3 | **Start the kernel.** QEMU provides an ARM computer. The kernel sets up a stack and writes to the serial terminal. | [Build rules](code/Makefile) and [kernel entry](code/kernel/arch/aarch64/boot.S) |
| 4–6 | **Share the processor and memory.** Timer interrupts let the scheduler switch tasks. The memory manager hands out pages of RAM. | [Timer](code/kernel/core/timer.c) and [scheduler](code/kernel/core/sched.c). [Page allocator](code/kernel/core/pmm.c) and [memory map](code/kernel/arch/aarch64/mmu.c). |
| 7–9 | **Boot from a disk.** The disk driver reads blocks. GSFS uses those blocks to find files, which lets the loader find and start the kernel. | [Disk driver](code/common/virtio_blk.c) and [GSFS](code/common/gsfs.c). See how the [boot loader](code/loader/main.c) uses them. |
| 10–11 | **Log in and run commands.** Programs request kernel services through system calls. After you log in, the shell reads your commands and starts programs. | [System calls](code/kernel/core/syscall.c) and the [library that calls them](code/userland/lib/gs.c). Follow [login](code/userland/system/login.c) into the [shell](code/userland/system/shell.c). |
