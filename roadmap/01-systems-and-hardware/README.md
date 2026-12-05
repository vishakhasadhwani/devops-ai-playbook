# Lab 1: Systems and Hardware

← [Back to the roadmap](../../README.md#layer-1-systems-and-hardware) · Next: [Lab 2 →](../02-programming-languages/)

**Goal.** Use your own laptop to see processes, scheduling, memory and permissions in action, and find out what your hardware actually is.

You need: a terminal (macOS Terminal, Linux shell, or WSL on Windows).

---

## Lab 1.1: What's running right now?

Open 15 Chrome tabs, start a video, then:

```bash
top            # macOS and Linux. Press q to quit.
htop           # nicer, if installed (brew install htop / sudo apt install htop)
ps aux | head -20
```

On macOS also open **Activity Monitor**. On Windows open **Task Manager → Details**.

Write down:
- The 3 processes using the most CPU.
- The 3 processes using the most memory.
- One process name you've never heard of. Look it up.

## Lab 1.2: A process from birth to death

```bash
sleep 300 &          # start a process in the background
echo $!              # its process ID (PID)
ps -p $!             # look at it
kill $!              # stop it
ps -p $!             # it's gone
```

Now try `kill -STOP <pid>` and `kill -CONT <pid>` on a `sleep` process. What state does `ps` show in between?

## Lab 1.3: Permissions

```bash
mkdir ~/perm-lab && cd ~/perm-lab
echo 'echo hello from a script' > hi.sh
./hi.sh              # fails. Why?
ls -l hi.sh          # read the permission bits
chmod +x hi.sh
./hi.sh              # works
chmod 600 hi.sh && ls -l hi.sh
```

Explain `-rwxr-xr--` out loud: who can do what?

## Lab 1.4: What hardware do you have?

```bash
# macOS
sysctl -n machdep.cpu.brand_string
sysctl -n hw.ncpu hw.memsize
system_profiler SPDisplaysDataType | grep -i -E "chipset|cores|metal"

# Linux / WSL
lscpu | head -20
free -h
nvidia-smi           # only if you have an NVIDIA GPU
```

Answer: how many CPU cores do you have? How much RAM? Does your machine have a GPU, and is it separate from the CPU or built into the same chip?

## Lab 1.5: Fill the disk (safely)

```bash
df -h .                                        # free space now
dd if=/dev/zero of=~/perm-lab/big.file bs=1m count=1024   # 1 GB file (Linux: bs=1M)
df -h .                                        # free space after
rm ~/perm-lab/big.file
```

What do you think happens to a database or a logging service when this hits 100%?

---

## Self-check

If you can answer these without looking anything up, skip to the AI layer.

1. What's the difference between a program and a process?
2. What does the CPU scheduler decide?
3. What happens when a Linux machine runs out of memory? What is the OOM killer?
4. What do the three permission groups in `ls -l` stand for?
5. Why does a GPU have thousands of cores when a CPU has a handful?
6. Order these fastest to slowest: RAM, L1 cache, SSD, GPU memory (HBM), network storage.
7. Why does AI performance often depend on moving data, not on doing math?

## Notes

Keep your answers and screenshots in a `notes/` folder in your fork. You'll reuse Lab 1.4 in Layer 8.
