# Run GS/OS 64 on macOS

You need a Mac with [Homebrew](https://brew.sh/) and Apple's command-line tools. If you have yet to install the command-line tools, run `xcode-select --install` in Terminal and finish the installer.

Install the build tools and emulator:

```sh
brew install qemu llvm lld
```

Get the Episode 1 snapshot and run it:

```sh
git clone --branch ep01-first-boot https://github.com/paulatwilson/my-life-in-8-bits-and-pieces.git
cd my-life-in-8-bits-and-pieces/episodes/01/code
make run
```

You can also [download the snapshot as a ZIP](https://github.com/paulatwilson/my-life-in-8-bits-and-pieces/archive/refs/tags/ep01-first-boot.zip). Unzip it, open Terminal in its `episodes/01/code` folder, and run `make run`.

QEMU emulates a 64-bit ARM computer. The first build creates a local disk image called `hard-disk.img`. GS/OS 64 keeps the account and files you create in that image between runs.

## At the first boot

1. Create an administrator account in the terminal. Enter a name and type a password for this demo. The password stays hidden while you type it.
2. Press Return at the colour and start-mode prompts for the defaults. Log in with the name and password you just chose.
3. At the GS/OS 64 prompt, type `help` to see the commands. Try `type "/Hard Disk/Read Me"` to read the welcome file at the root of the disk. You can use `create "Old Ideas"` to make a folder and `cat` to see it in the directory listing.
4. To exit QEMU, press Control-A, release both keys, then press X.

## Find your way around the code

Start with [the boot loader](loader/main.c). It reads `System/kernel` from the disk and loads it into memory. Follow [the assembly entry point](kernel/arch/aarch64/boot.S) to [the C kernel entry point](kernel/core/main.c), where the kernel sets up the machine and starts the first program. The [Episode 1 page](../README.md#code-milestones) links the rest of the code to the steps in the video.
