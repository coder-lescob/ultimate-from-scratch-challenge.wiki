# Required knowledge

Before attending any question you may want to get access to the right knowledge to make this.

## The instruction set and the kernel

Firstly we need [the instruction set of riscv32](https://msyksphinz-self.github.io/riscv-isadoc/) and the [linux syscalls for riscv32](https://syscalls.mebeim.net/?table=riscv/32/rv32/latest). Though remark that the registers in the syscall table are labeled a0-a7. Theses are not the real registers the real registers are x10-x17 which a0-a7 maps into.

| hardware register | pseudo register | function                                                  |
|-------------------|-----------------|-----------------------------------------------------------|
|       x0          |       x0        | be 0 at  any time                                         |
|       x1          |       ra        | return address of shallow calls                           |
|       x2          |       sp        | The stack pointer designate the growing part of the stack |
|       x3          |       gp        | Global pointer (points to middle of global data)          |
|       x4          |       tp        | thread pointer (points to thread local storage)           |
|     x5-x7         |      t0-t2      | Temporary registers                                       |
|       x8          |       fp        | Frame pointer                                             |
|       x9          |       s1        | saved 1, saved by the callee                              |
|     x10-x11       |      a0-a1      | the 2 first arguments and may be return value             |
|     x12-x17       |      a2-a7      | the other arguments                                       |
|     x18-x27       |      s2-s11     | callee saved registers 2 to 11                            |
|     x28-x31       |      t3-t6      | Temporary registers 3 to 6                                |

These pseudo registers as I've called them are just names that the convention uses to define their standard usage.

## The bFLT header

This challenge support both bFLT and ELF executable format. Choose the one you like the most, but considering that bFLT is easier and smaller I'm gonna go this route.

First the bFLT header is composed 4 bytes big endian, first a magic which just identifies the file format **bFLT** in this case; a format version usually 4; the offset to the entry point; the offset to the data section; the offset to the end of the data section; the offset to the end of the bss section; the stack size required; the start of the relocation table; the number of relocations; the flags and the build date. Finally there are 20 bytes of 0s to fill the space up to a length of 64. All theses offset are from the start of the file.