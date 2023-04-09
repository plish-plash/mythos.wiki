One of the main purposes of an operating system is to execute user code, and we'd prefer to have that code sandboxed so it can't freely access (and potentially damage) the hardware. On x86_64, this is done by going to Ring 3 &ndash; see https://en.wikipedia.org/wiki/Protection_ring and https://wiki.osdev.org/Getting_to_Ring_3.

### Prerequisites
The kernel should set up the GDT and IDT, and be able to map memory.

### Step 1: Setup TSS
The [TSS](https://wiki.osdev.org/TSS) stores some information allowing the processor to switch privilege levels on interrupt. The STAR (see next step) requires segments to be set up a certain way, so we just do that, then add the TSS to the GDT.

### Step 2: Configure Model Specific Registers
* We use `sysret` to actually get to Ring 3, which must be enabled by setting the `SYSTEM_CALL_EXTENSIONS` bit in the EFER.
* The STAR needs four segments from the TSS, a code segment and a data segment for both kernel and userspace, so the processor can switch between protection levels. The x86_64 crate makes this easy, and will panic if we haven't set up the TSS correctly.
* The LSTAR needs the virtual address of our syscall handler function. This doesn't need to be set to get to userspace, but will become important when we try to get back to kernel code (see step 6 below).

### Step 3: Map User Memory
User memory must be mapped with the `USER_ACCESSIBLE` flag, or code running in userspace will cause a General Protection Fault. We map memory for a stack and heap that can be used by userspace programs. For now, there is just one of each, since the operating system is single-process.

### Step 4: Load Binary
Now we need some code to run. The kernel loads an ELF binary and maps memory for the code, again with the `USER_ACCESSIBLE` flag.

### Step 5: Jump to Userspace
The setup is done, and all that's left is to jump to the user code. The `sysret` instruction is designed to return to userspace after executing a system call, but it's fairly easy to use it as an unconditional jump. To do so:
* `rcx` should contain the virtual address to jump to.
* `r11` should contain flags to be loaded into RFLAGS. 0x202 is a good value for this (interrupts enabled).
* The userspace stack must manually be set by loading its virtual address into `rsp`.

The assembly looks roughly like this:
```asm
mov rsp, {user_stack}
mov rcx, {user_entry}
mov r11, 0x202
sysretq
```
After this, the CPU should be executing the code at `{user_entry}` in Ring 3! However, user code can't do anything very interesting yet, except maybe execute a privileged instruction like `hlt` to cause a General Protection Fault.

### Step 6: Syscalls
Getting to userspace is fine, but the real magic happens when userspace can communicate with the kernel. This allows the kernel to provide controlled access to the hardware and other interfaces like terminals for user code. We've already gone through the trouble of setting up syscalls in the model specific registers, and with a little more work, user code will be able to use the `syscall` instruction to call functions in kernel code directly.

Another option for user code to get back to the kernel is to use interrupts, which may be a better choice depending on what your goal is &ndash; interrupts will automatically swap to the kernel stack, for example. Modern operating systems use a mix of both, but mine only uses syscalls, so that's what I'll be describing here.

In user code, we just have to put any arguments in registers or on the stack, then execute the `syscall` instruction &ndash; it's similar to a normal `call`, except it doesn't take an argument, since it always jumps to the address we set in the LSTAR earlier.

Speaking of, here's the syscall handler function that goes in that register. Note that this is a "naked function": the processor jumps directly to the `syscall_handler` label, so we don't want a function prelude that might mess up the registers set by the user code. In Rust we can use the `global_asm!` macro for this.
```asm
.globl syscall_handler
syscall_handler:
    ; back in Ring 0
    ; do work here
    sysretq
```
When `syscall` is executed in userspace, it first saves the address of the next instruction in `rcx` and the current RFLAGS in `r11` before jumping to our function. This conveniently lets us use `sysret` in the same way as a normal function would use `ret`, jumping back to the caller after the function is done executing. `rcx` and `r11` need to be preserved for this to work, though.

Note that the stack isn't touched by any of these instructions, so syscalls will use the user stack if you don't manually set `rsp` to something else.