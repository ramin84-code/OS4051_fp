# Stage 1 Debugging Report — Initial xv6 Boot Failure

This report covers only Stage 1: the boot failure that prevented xv6 from reaching a usable shell. Stage 2 (`mutexrace`) was not investigated or run.

## 10.1 Initial Failure

The repository was checked out on branch `feature/stage-1-repair`, created from `origin/main` (`06d8aaf`). The working tree was clean before starting.

The initial failure was reproduced from a clean build in the configured WSL Ubuntu environment:

```bash
cd /mnt/c/Users/Afra/Projects/University/Active/OS4051_fp
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu
```

For a non-interactive capture, the same QEMU target was run under a timeout:

```bash
cd /mnt/c/Users/Afra/Projects/University/Active/OS4051_fp
timeout 12s make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu \
  > /tmp/stage1_before.out 2>&1 < /dev/null
```

Relevant console output:

```text
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M -smp 1 -nographic -global virtio-mmio.force-legacy=false -drive file=fs.img,if=none,format=raw,id=x0 -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0

xv6 kernel is booting

qemu-system-riscv64: terminating on signal 15 from pid 1099 (timeout)
```

The last valid boot output was:

```text
xv6 kernel is booting
```

The guest did not crash and did not print a panic. It simply stopped making progress: no `init: starting sh`, no shell prompt, and no further serial output. QEMU was still running when the capture timeout terminated it.

## 10.2 Debugging Environment

The project was accessed from the existing Windows repository path through WSL Ubuntu (`/mnt/c/Users/Afra/Projects/University/Active/OS4051_fp`). Tools were already installed; no dependencies or environment settings were changed.

Actual tool versions used:

- OS: Ubuntu 26.04 LTS under WSL2, kernel `Linux 6.6.87.2-microsoft-standard-WSL2`
- RISC-V cross compiler: `riscv64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- RISC-V binutils linker: `GNU ld (GNU Binutils for Ubuntu) 2.46`
- QEMU: `QEMU emulator version 10.2.1 (Debian 1:10.2.1+ds-1ubuntu3.4)`
- Debugger: `GNU gdb (Ubuntu 17.1-2ubuntu1) 17.1` as `gdb-multiarch`
- Build tool: `GNU Make 4.4.1`
- Git: `git version 2.53.0`
- Host compiler used for `mkfs`: `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`

QEMU configuration used by the Makefile:

```text
qemu-system-riscv64 -machine virt -bios none -kernel kernel/kernel -m 128M \
  -smp 1 -nographic -global virtio-mmio.force-legacy=false \
  -drive file=fs.img,if=none,format=raw,id=x0 \
  -device virtio-blk-device,drive=x0,bus=virtio-mmio-bus.0
```

- CPU count: `CPUS=1` (`-smp 1`)
- Memory: `-m 128M`
- GDB stub port: `make -s TOOLPREFIX=riscv64-linux-gnu- CPUS=1 print-gdbport` printed `26000`.
- GDB connection procedure:

```text
gdb-multiarch kernel/kernel
(gdb) set pagination off
(gdb) set architecture riscv:rv64
(gdb) target remote :26000
(gdb) continue
```

For the automated evidence capture, GDB was launched as `gdb-multiarch -q -iex "set pagination off" -iex "set confirm off" kernel/kernel` and driven through a pty so that `continue`, Ctrl+C interrupts, breakpoints, and variable inspection could be captured in a transcript.

## 10.3 GDB Investigation

### First observation: interrupt after boot stalls

QEMU was started with:

```bash
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu-gdb
```

GDB connected to `:26000`, boot was continued for 6 seconds, and then interrupted with Ctrl+C.

Actual GDB output:

```text
Program received signal SIGINT, Interrupt.
scheduler () at kernel/proc.c:441
441	    intr_on();
(gdb) bt
#0  scheduler () at kernel/proc.c:441
#1  0x0000000080000f04 in main () at kernel/main.c:45
(gdb) info registers pc ra sp tp
pc             0x80001e74	0x80001e74 <scheduler+150>
ra             0x80001e32	0x80001e32 <scheduler+84>
sp             0x8000b300	0x8000b300 <stack0+3968>
tp             0x0	0x0
(gdb) p cpus[0].proc
$6 = (struct proc *) 0x0
(gdb) p nextpid
$7 = 2
(gdb) p ticks
$8 = 58
```

The active kernel call stack was `scheduler()` called from `main()`. The CPU had no current process (`cpus[0].proc = 0x0`) but timer ticks were advancing (`ticks = 58`), so interrupts were still being serviced and the guest was looping rather than crashed.

Process table inspection showed that PID 1 existed but was asleep with no channel recorded:

```text
(gdb) p proc[0]
$9 = {lock = {locked = 0, name = 0x80007188 "proc", cpu = 0x0},
  state = SLEEPING, chan = 0x0, killed = 0, xstate = 0, pid = 1, parent = 0x0,
  kstack = 274877894656, sz = 0, pagetable = 0x87f55000,
  trapframe = 0x87f56000, context = {ra = 2147491588, sp = 274877898448, ...},
  ofile = {0x0 <repeats 16 times>},
  cwd = 0x800209d0 <itable+24>, name = '\000' <repeats 15 times>}
(gdb) p proc[1]
$10 = {lock = {locked = 0, name = 0x80007188 "proc", cpu = 0x0},
  state = UNUSED, chan = 0x0, killed = 0, xstate = 0, pid = 0, ...}
(gdb) p proc[2]
$11 = {... state = UNUSED ... pid = 0 ...}
(gdb) p proc[3]
$12 = {... state = UNUSED ... pid = 0 ...}
```

Key facts from this observation:

- `proc[0]` had PID 1 and had been allocated by `userinit()` (`pagetable = 0x87f55000`, `trapframe = 0x87f56000`, `cwd = &itable+24`).
- Its lock was not held (`proc[0].lock.locked = 0`), yet its state was `SLEEPING` and its channel `p->chan` was `0x0`.
- `nextpid = 2`, meaning only PID 1 had been allocated.
- `proc[1]` through `proc[3]` were `UNUSED`.
- `scheduler()` selects a process only when `p->state == RUNNABLE` (`kernel/proc.c:447`). No process was `RUNNABLE`, so `scheduler()` kept looping and executing `wfi`.

### Breakpoint-based reproduction of the state transition

The debug session was restarted from a clean QEMU boot with breakpoints placed at the sleep and wakeup state transitions and at the scheduler's runnability test:

```text
(gdb) break kernel/proc.c:568
Breakpoint 1 at 0x80001fce: file kernel/proc.c, line 568.
(gdb) break kernel/proc.c:585
Breakpoint 2 at 0x80002022: file kernel/proc.c, line 585.
(gdb) break kernel/proc.c:447 if p->pid == 1
Breakpoint 3 at 0x80001e40: file kernel/proc.c, line 447.
```

#### Breakpoint 1 — PID 1 going to sleep

Actual GDB output:

```text
Breakpoint 1, sleep () at kernel/proc.c:568
568	    p->state = SLEEPING;
(gdb) bt
#0  sleep () at kernel/proc.c:568
#1  0x0000000080005c1a in virtio_disk_rw (b=b@entry=0x800182f0 <bcache+24>,
    write=write@entry=0) at kernel/virtio_disk.c:290
#2  0x0000000080002d9e in bread (dev=dev@entry=1, blockno=blockno@entry=1)
    at kernel/bio.c:98
#3  0x00000000800036b6 in readsb (dev=1, sb=0x80020998 <sb>) at kernel/fs.c:35
#4  fsinit (dev=dev@entry=1) at kernel/fs.c:44
#5  0x00000000800019ce in forkret () at kernel/proc.c:528
#6  0x00000000800019a2 in myproc () at kernel/proc.c:90
Backtrace stopped: frame did not save the PC
(gdb) list
563	{
564	  struct proc *p = myproc();
565	
566	  acquire(&p->lock);
567	  if (p->chan != 0) {
568	    p->state = SLEEPING;
569	    sched();
570	  }
571	  release(&p->lock);
572	}
(gdb) p p->pid
$1 = 1
(gdb) p p->state
$2 = RUNNING
(gdb) p p->chan
$3 = (void *) 0x800182f0 <bcache+24>
(gdb) p p->killed
$4 = 0
(gdb) up
#1  0x0000000080005c1a in virtio_disk_rw (b=b@entry=0x800182f0 <bcache+24>,
    write=write@entry=0) at kernel/virtio_disk.c:290
290	    sleep();
(gdb) p/x b
$5 = 0x800182f0
(gdb) p b->disk
$6 = 1
(gdb) p b->blockno
$7 = 1
(gdb) down
#0  sleep () at kernel/proc.c:568
568	    p->state = SLEEPING;
(gdb) next
569	    sched();
(gdb) p p->state
$8 = SLEEPING
(gdb) p p->chan
$9 = (void *) 0x800182f0 <bcache+24>
```

The backtrace after `forkret` is not a normal call chain: PID 1 was first entered through `swtch()`, and GDB's unwinder stops after `forkret()`. The meaningful call stack is `sleep` ← `virtio_disk_rw` ← `bread` ← `readsb` ← `fsinit` ← `forkret`.

At this point PID 1 was reading filesystem block 1 during `fsinit()` in the first invocation of `forkret()`. It registered the buffer `0x800182f0` as its sleep channel, then transitioned from `RUNNING` to `SLEEPING` with `p->chan = 0x800182f0` and entered `sched()`.

#### Breakpoint 2 — wakeup clearing the channel

Actual GDB output:

```text
Breakpoint 2, wakeup (chan=0x800182f0 <bcache+24>) at kernel/proc.c:585
585	      p->chan = 0;
(gdb) bt
#0  wakeup (chan=0x800182f0 <bcache+24>) at kernel/proc.c:585
#1  0x0000000080005cfc in virtio_disk_intr () at kernel/virtio_disk.c:327
#2  0x00000000800025f8 in devintr () at kernel/trap.c:201
#3  0x0000000080002752 in kerneltrap () at kernel/trap.c:149
#4  0x0000000080005748 in kernelvec () at kernel/kernelvec.S:38
Backtrace stopped: frame did not save the PC
(gdb) frame 0
#0  wakeup (chan=0x800182f0 <bcache+24>) at kernel/proc.c:585
(gdb) list
580	  for (p = proc; p < &proc[NPROC]; p++) {
581	    acquire(&p->lock);
582	    if (p->chan == chan) {
583	      // If the process is waiting for wakeups on this channel,
584	      // signal that the wakeup happened by clearing p->chan.
585	      p->chan = 0;
586	    }
587	    release(&p->lock);
588	  }
589	}
(gdb) p/x p
$10 = 0x800128a8
(gdb) p/x &proc[0]
$11 = 0x800128a8
(gdb) p p->pid
$12 = 1
(gdb) p p->state
$13 = SLEEPING
(gdb) p p->chan
$14 = (void *) 0x800182f0 <bcache+24>
(gdb) p/x chan
$15 = 0x800182f0
(gdb) next
587	    release(&p->lock);
(gdb) p p->chan
$16 = (void *) 0x0
(gdb) p p->state
$17 = SLEEPING
```

The disk completion interrupt ran `virtio_disk_intr()`, which set `b->disk = 0` and called `wakeup(b)`. Inside `wakeup()`, the process matched was PID 1 (`p = &proc[0]`), whose state was `SLEEPING` and whose channel matched the interrupted buffer. After the only wakeup action (`p->chan = 0`), the channel was cleared to `0x0`, but the process state remained `SLEEPING`.

#### Breakpoint 3 — scheduler's runnability decision

After wakeup completed, the conditional breakpoint at the scheduler's runnability check was reached for PID 1:

```text
Breakpoint 3, scheduler () at kernel/proc.c:447
447	      if (p->state == RUNNABLE) {
(gdb) bt
#0  scheduler () at kernel/proc.c:447
#1  0x0000000080000f04 in main () at kernel/main.c:45
(gdb) p/x p
$18 = 0x800128a8
(gdb) p p->pid
$19 = 1
(gdb) p p->state
$20 = SLEEPING
(gdb) p p->state == RUNNABLE
$21 = 0
(gdb) next
463	      release(&p->lock);
(gdb) p p->state
$22 = SLEEPING
```

The scheduler evaluated `p->state == RUNNABLE` as false (`0`) and skipped PID 1, proceeding to release `p->lock` without scheduling it.

After removing the conditional breakpoint, execution was continued for 3 seconds and interrupted again. Actual GDB output:

```text
Program received signal SIGINT, Interrupt.
scheduler () at kernel/proc.c:441
441	    intr_on();
(gdb) bt
#0  scheduler () at kernel/proc.c:441
#1  0x0000000080000f04 in main () at kernel/main.c:45
(gdb) p cpus[0].proc
$23 = (struct proc *) 0x0
(gdb) p ticks
$24 = 30
(gdb) p nextpid
$25 = 2
(gdb) p proc[0].pid
$26 = 1
(gdb) p proc[0].state
$27 = SLEEPING
(gdb) p proc[0].chan
$28 = (void *) 0x0
(gdb) p proc[0].lock.locked
$29 = 0
(gdb) p proc[1].state
$30 = UNUSED
(gdb) p proc[2].state
$31 = UNUSED
(gdb) p proc[3].state
$32 = UNUSED
```

The only process, PID 1, was permanently stranded in `SLEEPING` with `chan = 0x0`. Because `wakeup()` had already cleared `chan`, no later wakeup could match this process again; the scheduler had no `RUNNABLE` process and looped forever.

## 10.4 Kernel Invariant

What should always be true:

For xv6's split sleep protocol (`sleep_prepare()` + `sleep()`), a process blocked on a channel must become `RUNNABLE` when the awaited event calls `wakeup(chan)`, while the process is already in `SLEEPING`. Two cases must be handled under `p->lock`:

1. If `wakeup()` happens after `sleep_prepare()` but before `sleep()` marks the process `SLEEPING`, clearing `p->chan` prevents the process from sleeping (`sleep()` checks `p->chan != 0`).
2. If `wakeup()` happens after the process has set `p->state = SLEEPING` and called `sched()`, `wakeup()` must clear `p->chan` **and** transition `p->state` from `SLEEPING` to `RUNNABLE`.

The scheduler uses only `p->state == RUNNABLE` (`kernel/proc.c:447`) to decide whether a process can run. A sleeping process whose channel has been cleared but whose state remains `SLEEPING` can never be selected and can never be matched by another `wakeup()`.

What the actual execution showed:

- PID 1 set `p->state = SLEEPING` with `p->chan = 0x800182f0`.
- `wakeup(0x800182f0)` matched PID 1, executed `p->chan = 0`, and left `p->state = SLEEPING`.
- The scheduler checked PID 1 and saw `p->state == RUNNABLE` is false (`0`).
- All other process slots were `UNUSED`; `cpus[0].proc` was `0x0`; the guest remained in `scheduler()` while `ticks` continued to advance.

The exact invariant violation:

`wakeup()` cleared the wait channel of a process that was already in `SLEEPING` state without changing its state to `RUNNABLE`. This broke the guarantee that a woken sleeping process becomes runnable, stranding PID 1 in `SLEEPING` with `p->chan == 0`.

## 10.5 Root Cause

The defect is in `wakeup()` in `kernel/proc.c`:

```c
    if (p->chan == chan) {
      // If the process is waiting for wakeups on this channel,
      // signal that the wakeup happened by clearing p->chan.
      p->chan = 0;
    }
```

The function only cleared `p->chan`. This is sufficient for the race where `wakeup()` occurs before `sleep()` marks the process `SLEEPING`, but it is insufficient when the process is already sleeping: the process remains in `SLEEPING` state and the scheduler never selects it. Clearing the channel also removes the only key that a future `wakeup()` could use to find the process, making the stall permanent.

Why the initial boot behavior occurs:

1. `main()` initializes the kernel and creates the first process, PID 1, via `userinit()`.
2. The scheduler runs PID 1. Its first execution enters `forkret()`, which calls `fsinit(ROOTDEV)`.
3. `fsinit()` → `readsb()` → `bread()` reads block 1 from the virtio disk. `virtio_disk_rw()` waits for completion using `sleep_prepare(b)` and `sleep()`.
4. `sleep()` sets PID 1 to `SLEEPING` and switches back to the scheduler.
5. The disk completion interrupt runs `virtio_disk_intr()`, sets `b->disk = 0`, and calls `wakeup(b)`.
6. `wakeup()` clears `proc[0].chan` but leaves `proc[0].state == SLEEPING`.
7. The scheduler finds no `RUNNABLE` process and loops forever. Timer interrupts still update `ticks`, so the guest does not panic; it simply hangs after printing `xv6 kernel is booting`, before `init` can be executed and before any shell prompt appears.

## 10.6 Repair

Files changed:

- `kernel/proc.c` only.

Exact logical change:

```diff
     if (p->chan == chan) {
       // If the process is waiting for wakeups on this channel,
       // signal that the wakeup happened by clearing p->chan.
       p->chan = 0;
+      // If it already went to sleep, make it runnable again.
+      if (p->state == SLEEPING)
+        p->state = RUNNABLE;
     }
```

Why the repair is minimal:

- It changes only the faulty `wakeup()` logic, adding three lines inside the existing `p->chan == chan` case while `p->lock` is held.
- It does not change syscalls, scheduling policy, tests, expected outputs, timing, or any other subsystem.
- It introduces no delays, no debugging output, and no workarounds.

Why the repair restores the violated invariant:

- If `wakeup()` runs between `sleep_prepare()` and `sleep()`, `p->state` is not `SLEEPING` (the process is still `RUNNING`). The repair clears `p->chan` without corrupting the process state; `sleep()` then observes `p->chan == 0` and returns without blocking.
- If the process has already set `p->state = SLEEPING` and called `sched()`, `wakeup()` clears `p->chan` and changes `p->state` to `RUNNABLE` under `p->lock`. The scheduler thus observes `p->state == RUNNABLE` and schedules the process again.
- The state transition is guarded by `p->state == SLEEPING`, so a still-running process cannot be incorrectly marked `RUNNABLE`.

## 10.7 Validation

### Clean rebuild and shell use

After applying the fix, the project was cleaned and rebuilt in WSL Ubuntu:

```bash
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu
```

The build completed successfully. Actual console output from the boot and shell interaction:

```text
xv6 kernel is booting

init: starting sh
$ echo stage1-boot-ok
stage1-boot-ok
$ ls
.              1 1 1024
..             1 1 1024
README         2 2 2489
cat            2 3 36808
echo           2 4 35672
forktest       2 5 18216
grep           2 6 44264
init           2 7 36056
kill           2 8 35592
ln             2 9 35392
ls             2 10 42960
mkdir          2 11 35648
rm             2 12 35640
sh             2 13 58360
stressfs       2 14 36504
usertests      2 15 213600
grind          2 16 51904
wc             2 17 37808
zombie         2 18 34928
logstress      2 19 37640
forphan        2 20 36432
dorphan        2 21 35880
sync           2 22 35024
mutexrace      2 23 41960
console        3 24 0
$ cat README | grep xv6
xv6 is a re-implementation of Dennis Ritchie's and Ken Thompson's Unix
Version 6 (v6).  xv6 loosely follows the structure and style of v6,
xv6 is inspired by John Lions's Commentary on UNIX 6th Edition (Peer
(kaashoek,rtm@mit.edu).  The main purpose of xv6 is as a teaching
$ echo stage1-shell-usable
stage1-shell-usable
$ 
```

The shell accepted commands, ran an external program (`ls`), executed a pipeline (`cat README | grep xv6`), and returned to the prompt normally. The original failure (hang after `xv6 kernel is booting`) no longer occurred.

### Repeated boot check

Three additional fresh QEMU boots were executed from the clean build. Each boot was checked for `init: starting sh`, the `$ ` prompt, successful execution of an `echo repeat-N-ok` command, and successful `ls` output containing `README`. Actual results:

```text
boot 1: PASS (qemu exit=0)
boot 2: PASS (qemu exit=0)
boot 3: PASS (qemu exit=0)
```

### Post-fix GDB verification

A GDB session was run against the repaired kernel with a breakpoint at the new state transition `kernel/proc.c:588` (`p->state = RUNNABLE;`).

Actual GDB output:

```text
Breakpoint 1, wakeup (chan=0x80018300 <bcache+24>) at kernel/proc.c:588
588	        p->state = RUNNABLE;
(gdb) bt
#0  wakeup (chan=0x80018300 <bcache+24>) at kernel/proc.c:588
#1  0x0000000080005d1c in virtio_disk_intr () at kernel/virtio_disk.c:327
#2  0x000000008000260e in devintr () at kernel/trap.c:201
#3  0x0000000080002768 in kerneltrap () at kernel/trap.c:149
#4  0x0000000080005768 in kernelvec () at kernel/kernelvec.S:38
Backtrace stopped: frame did not save the PC
(gdb) p p->pid
$1 = 1
(gdb) p p->state
$2 = SLEEPING
(gdb) p p->chan
$3 = (void *) 0x0
(gdb) next
590	    release(&p->lock);
(gdb) p p->state
$4 = RUNNABLE
(gdb) p p->chan
$5 = (void *) 0x0
```

QEMU output from the same post-fix GDB run reached the shell:

```text
xv6 kernel is booting

init: starting sh
$ 
```

After continuing for 4 seconds and interrupting, GDB showed `scheduler()` at `kernel/proc.c:441`, `cpus[0].proc = 0x0`, `ticks = 40`, and `proc[0]` with `pid = 1`, `state = SLEEPING`, `chan = 0x800128b8 <proc>`. This is a normal wait-channel sleep after the shell was started, not the previous stranded state (`chan == 0`).

### Scope and limitations

- No test programs, `test-xv6.py`, Makefile, expected outputs, or other kernel subsystems were modified.
- Stage 2 was not investigated, and `mutexrace` was not run.
- Full `usertests` regression was not executed; validation covered clean builds, shell usability, repeated boots, and post-fix GDB confirmation of the state transition.
- The baseline repository tracks generated build artifacts (`.o`, `.d`, binaries, `fs.img`, and `.gdbinit`). These were rebuilt for validation and then restored to their baseline versions so that the commits contain only the intended source and documentation changes, with no generated binaries or disk images included.
