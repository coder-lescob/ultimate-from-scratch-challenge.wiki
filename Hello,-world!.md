# The first step is always a Hello, world!

When learning new languages, the first program usually written is one that prints Hello, world! to the screen. This tradition comes a long way backwards in time up to a C tutorial.

Today we're gonna make a Hello, world! program inside this challenge repo.

## Required knowledge

First we have to find the instruction set of riscv32 which is [here](https://msyksphinz-self.github.io/riscv-isadoc/) and the [linux syscalls for riscv32](https://syscalls.mebeim.net/?table=riscv/32/rv32/latest). Though remark that the registers in the syscall table are labeled a0-a7. Theses are not the real registers the real registers are x10-x17 which a0-a7 maps into.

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

The dump of the head should look like so:

```Dump
00000000: 6246 4c54 0000 0004 0000 0040 0007 d2e0  bFLT.......@....
00000010: 0008 a800 0009 e2d0 0000 3e80 0008 a800  ..........>.....
00000020: 0000 0000 0000 0001 0000 0000 0000 0000  ................
00000030: 0000 0000 0000 0000 0000 0000 0000 0000  ................
```

With the entry point at offset 0x40 which is just after the header, then a random offset for the data start and data end though data end should be bigger than data start otherwise the format is though 'invalid', then bss end should be bigger than data end since bss is expected to be after data but for a hello, world! it does not really matter. Then the stack size I've allocated 16 KB. Then for the relocation table fill the entry with a random number then put the number of relocations to 0. The flags and build date is up you, I've filled them with 0s.

## The machine code

### Exit the app

In order to exit the app properly we must ask the operating system using what's known as a system call or syscall for short. In order to trigger the syscall use the ecall instruction from riscv32. However the inputs come from arguments which are stored in registers so we must load them before. Since in riscv32 assembly there is no load immediate we must use the instruction addi with src register r0 to behave the same.

```Assembly
  addi x17, x0, 0x5d ; we must load 0x5d in a7 to trigger an exit syscall
  addi x10, x0, 0    ; same principle to load 0 in a0 aka x10
  ecall              ; trigger the system call
```

This assembly code is what we'll use to exit our program. Though we have no assembler so we must do it manually. Use the specifications from [here](https://msyksphinz-self.github.io/riscv-isadoc/) to assemble it and do not forget that you have to store it little endian which means that the bytes are backwards looking. At the end we should end up with:

```Machine Code
9808d005 ; addi x7, x0, x05d
13050000 ; addi x10, x0, 0
73000000 ; ecall
```

But this is only to exit the app. We need to print hello, world! before

### print

Do you like the comfort of python where print is just one line? Me too, welcome to assembly where it doesn't.

First we need to setup the output to the stdout file descriptor by loading 1, in a0. Then we want to load the address of the Hello, world! string in a1. In order to do so we'll use auipc a1, 0 which loads the content of PC in a1 then add the string offset to a1. Then load the length in a2 with addi a2, x0, 14 and finally load the syscall number 64 for write in a7 and trigger the syscall.

```Assembly
addi  x10, x0, 1 ; load 1 in x10 aka a0
auipc x11, 0     ; x11 aka a1 = PC
add   x11, x11, hello_offset ; adds the offset to hello
addi  x12, x0, 14 ; x12 aka a2 = 14
addi  x17, x0, 64 ; syscall num 64 = write
ecall             ; trigger
```

Now we must solve the hello_offset, easy first we put the string hello, world! after the last instruction, the first thing we do in our program is write then we exit. exit takes 3 instructions, write takes 4 instructions after the auipc. each instructions is 4 bytes so we get (3 + 4) * 4 = 32. so hello_offset = 32 = 0x20.

Now assemble it using your mind and a paper.

```Machine Code
13050100 ; addi  x10, x0, 1
97050000 ; auipc x11, 0
93850502 ; addi  x11, x11, 0x20      
1306e000 ; addi  x12, x0, 14 
93080004 ; addi  x17, x0, 64
73000000 ; ecall
```

### Full machine code

You should en up with something like:

```Machine Code
13050100 ; addi  x10, x0, 1
97050000 ; auipc x11, 0
93850502 ; addi  x11, x11, 0x20      
1306e000 ; addi  x12, x0, 14 
93080004 ; addi  x17, x0, 64
73000000 ; ecall
9808d005 ; addi x7, x0, x05d
13050000 ; addi x10, x0, 0
73000000 ; ecall
Hello, world!\n ; \n is new line
```

## Executable

Your full executable should look like:

```Machine Code
00000000: 6246 4c54 0000 0004 0000 0040 0007 d2e0  bFLT.......@....
00000010: 0008 a800 0009 e2d0 0000 3e80 0008 a800  ..........>.....
00000020: 0000 0000 0000 0001 0000 0000 0000 0000  ................
00000030: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000040: 1305 1000 9705 0000 9385 0502 1306 e000  ................
00000050: 9308 0004 7300 0000 9308 d005 1305 0000  ....s...........
00000060: 7300 0000 6865 6c6c 6f2c 2077 6f72 6c64  s...hello, world
00000070: 210a                                     !.
```

## make it executable in the challenge distro

First use the printf command to write the raw binary to a file named hello.bin.

```Shell
printf 
  "\x62\x46\x4c\x54\x00\x00\x00\x04\x00\x00\x00\x40\x00\x07\xd2\xe0
  \x00\x08\xa8\x00\x00\x09\xe2\xd0\x00\x00\x3e\x80\x00\x08\xa8\x00
  \x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x00
  \x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00
  \x13\x05\x10\x00\x97\x05\x00\x00\x93\x85\x05\x02\x13\x06\xe0\x00
  \x93\x08\x00\x04\x73\x00\x00\x00\x93\x08\xd0\x05\x13\x05\x00\x00
  \x73\x00\x00\x00\x68\x65\x6c\x6c\x6f\x2c\x20\x77\x6f\x72\x6c\x64
  \x21\x0a" > hello.bin
```

Note that I have intentionally made that printf call readable here but you must only make it in one line with:

```Shell
printf "\x62\x46\x4c\x54\x00\x00\x00\x04\x00\x00\x00\x40\x00\x07\xd2\xe0\x00\x08\xa8\x00\x00\x09\xe2\xd0\x00\x00\x3e\x80\x00\x08\xa8\x00\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x13\x05\x10\x00\x97\x05\x00\x00\x93\x85\x05\x02\x13\x06\xe0\x00\x93\x08\x00\x04\x73\x00\x00\x00\x93\x08\xd0\x05\x13\x05\x00\x00\x73\x00\x00\x00\x68\x65\x6c\x6c\x6f\x2c\x20\x77\x6f\x72\x6c\x64\x21\x0a" > hello.bin
```

Then make the file executable:

```Shell
chmod +x hello.bin
```

and run it:

<img width="458" height="157" alt="image" src="https://github.com/user-attachments/assets/982e7a1f-eb72-48ee-a9d2-440f9c5f7450" />
