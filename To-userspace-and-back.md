One of the main purposes of an operating system is to execute user code, and we'd prefer to have that code sandboxed so it can't freely access (and potentially damage) the hardware. On x86_64, this is done by going to Ring 3 &ndash; see https://en.wikipedia.org/wiki/Protection_ring and https://wiki.osdev.org/Getting_to_Ring_3.

## Prerequisites
The kernel should set up the GDT and IDT, and be able to map memory.

## Step 1: Setup TSS
The [TSS](https://wiki.osdev.org/TSS) stores some information allowing the processor to switch privilege levels on interrupt. The STAR (see next step) requires segments to be set up a certain way, so we just do that, then add the TSS to the GDT.

## Step 2: Configure Model Specific Registers
* We use `sysret` to actually get to Ring 3, which must be enabled by setting the `SYSTEM_CALL_EXTENSIONS` bit in the EFER.
* The STAR needs four segments from the TSS, a code segment and a data segment for both kernel and userspace, so the processor can switch between protection levels. The x86_64 crate makes this very easy, and will panic if we haven't set up the TSS correctly.
* The LSTAR needs the virtual address of our syscall function. This doesn't need to be set to get to userspace, but will become important when we try to get back to kernel code.

## Step 3: Map User Memory
User memory must be mapped with the `USER_ACCESSIBLE` flag, or code running in userspace will cause a General Protection Fault. We map memory for a stack and heap that can be used by userspace programs. For now, there is just one of each, since the operating system is single-process.

## Step 4: Load Binary
Now we need some code to run. The kernel loads an ELF binary and maps memory for the code, again with the `USER_ACCESSIBLE` flag.

More to come...