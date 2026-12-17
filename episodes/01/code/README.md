# Run GS/OS 64 in QEMU

Choose the setup for your computer, then follow [Build and run](#build-and-run). The macOS steps were tested on an Apple silicon Mac. The Linux and Windows steps are untested.

## macOS

You need a Mac with [Homebrew](https://brew.sh/) and Apple's command-line tools. If you have yet to install the command-line tools, run `xcode-select --install` in Terminal and finish the installer.

Install the build tools and emulator:

```sh
brew install qemu llvm lld
```

## Ubuntu Linux (untested)

In a terminal, install Git and the build tools. The `qemu-system-arm` package provides `qemu-system-aarch64`, which emulates the 64-bit ARM machine GS/OS 64 boots on.

```sh
sudo apt update
sudo apt install git build-essential clang llvm lld qemu-system-arm
```

Continue to [Build and run](#build-and-run).

## Windows with WSL 2 (untested)

This setup runs the build and QEMU inside Ubuntu on Windows. If Ubuntu is already installed in WSL 2, open it and go to the next paragraph. Otherwise, open PowerShell as administrator and run the command below. Follow the [Microsoft WSL setup guide](https://learn.microsoft.com/windows/wsl/install) if you need to enable WSL or restart Windows.

```powershell
wsl --install -d Ubuntu
```

Open **Ubuntu** from the Start menu and finish setting up your Ubuntu user if prompted. Run the [Ubuntu Linux](#ubuntu-linux-untested) install commands in the Ubuntu terminal. Then follow [Build and run](#build-and-run) in the same terminal. Use a folder inside your Ubuntu home directory for the checkout.

## Build and run

Get the Episode 1 snapshot and run it:

```sh
git clone --branch ep01-commented https://github.com/paulatwilson/my-life-in-8-bits-and-pieces.git
cd my-life-in-8-bits-and-pieces/episodes/01/code
make run
```

You can also [download the snapshot as a ZIP](https://github.com/paulatwilson/my-life-in-8-bits-and-pieces/archive/refs/tags/ep01-commented.zip). Unzip it, open your terminal in its `episodes/01/code` folder, and run `make run`.

QEMU emulates a 64-bit ARM computer. The first build creates a local disk image called `hard-disk.img`. GS/OS 64 keeps the account and files you create in that image between runs.

## At the first boot

1. Create an administrator account in the terminal. Enter a name and type a password for this demo. The password stays hidden while you type it.
2. Press Return at the colour and start-mode prompts for the defaults. Log in with the name and password you just chose.
3. At the GS/OS 64 prompt, type `help` to see the commands. Try `type "/Hard Disk/Read Me"` to read the welcome file at the root of the disk. You can use `create "Old Ideas"` to make a folder and `cat` to see it in the directory listing.
4. To exit QEMU, press Control-A, release both keys, then press X.

## Read the code

The [Episode 1 page](../README.md#code-milestones) links the code to the steps in the video. To see how those pieces work together, follow `type "/Hard Disk/Read Me"` from the keyboard to the disk.

1. [The shell](userland/system/shell.c) splits what you typed into a command and its arguments. It starts the command and waits for it to finish.
2. [The type command](userland/commands/type.c) opens the file and asks [libgs](userland/lib/gs.c) to read a chunk. Libgs runs the ARM `svc` instruction to hand the request to the kernel.
3. [The system call handler](kernel/core/syscall.c) checks the file handle and the program's memory. [GSFS](common/gsfs.c) finds the blocks that hold the requested bytes. The [virtio disk driver](common/virtio_blk.c) asks QEMU to read them.
4. The kernel returns the byte count to the command. The command writes those bytes to the console and repeats until it reaches the end of the file.

For the boot sequence, start with [the loader](loader/main.c). Follow it into [the kernel entry in assembly](kernel/arch/aarch64/boot.S) and then [the kernel startup in C](kernel/core/main.c).
