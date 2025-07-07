## What/Where is the target hypervisor?

The target hypervisor will always be in the L1 VM, so it will always be in the snapshot.

HyperPill will reload the snapshot, so the target hyperpill will be resumed to take any input.

## When modifying HyperPill, how do I ensure that I do not break existing functionality?

You should be able to reproduce CVE-2021-3947.

Here is a prepared snapshot to reproduce CVE-2021-3947.

https://drive.google.com/file/d/1Q5kVxLTwsl4OC1i3SvWgwmg6QUEy4mSe/view?usp=sharing

```
export PROJECT_ROOT=/absolute/path/to/HyperPill/
export SNAPSHOT_BASE=/absolute/path/to/snapshots/cve-2021-3947
export MANUAL_RANGES=$SNAPSHOT_BASE/mtree
export RANGE_REGEX="nvme"
# FUZZ_DEBUG_DISASM=1
KVM=1 $PROJECT_ROOT/tests/run_hyperpill.sh cve-2021-3947
```
## Problem: "bus error"

Empty /dev/shm first.  However, if the host's physical memory is small, take a smaller snapshot. In practice, I found a PC/laptop with 16GB memory cannot load an 8GB snapshot.  To take a smaller snapshot, for example, change the command line to run L1 VM from -m 8G to -m 4G and the command line to run L2 VM from -m 4G to 2G.

Note: The snapshot can be any size as long as it is enough to boot L1 and start an L2. However the more memory is used for L2, the easier it will be to generate DMA activity. So ideally L2 should have as much memory as possible. A lot of DMA activity follows a pattern such as mmio_write(dma_ptr); mmio_write(dma_kick). With more L2 memory, a fuzzer-generated dma_ptr has a better chance of being a valid L2 physical address. In theory with 4G memory, any random 32-bit int is a valid DMA pointer (in reality this is more complex due to mmio regions, PCI gap etc). Because of cmp-log etc, it doesn't make an enormous difference, but it was still noticeable.

## Problem: HyperPill hangs with an error message

similar to : [  397.039740] traps: qemu-system-x86[395] trap invalid opcode ip:7f8627324eb3 sp:7f85e3bfd1f8 error:0 in libc.so.6[7f86271ef000+155000]

Solution: Disable host CPU features: by adding -hle,-rtm to the command line to run L1 VM.

Note: Bochs doesn't support xtest. HLE and RTM has been removed from recent Intel chips.

Later, I found Bochs doesn't support tpause as well. So, disable waitpkg.

## How to add a debug stub?

```
    add_breakpoint(0x55a1d4190d17, [](bxInstruction_c *i) {
        dump_regs();
        fuzz_emu_stop_crash("Got you!\n");
    });
```

This should work with symbolization as well, although that only really works well for adding bps to the beginning of functions. e.g add_breakpoint(sym_to_addr("firecracker", "core::panicking::panic_fmt")

## What kind of coverage can HyperPill collect?

When fuzzing, HyperPill collects edge coverage of both QEMU and KVM as feedback.

The coverage report is only for the QEMU source code. The reason we report qemu source coverage rather than everything else is that it's basically the benchmark for comparisons in past papers

## Why Bochs?

QEMU does not support VT-x emulation. SVM emulation was also lacking.
