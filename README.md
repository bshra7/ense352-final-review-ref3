# ense352-final-review-ref3
<h3> ref 3 notes</h3>

1. True or false: Microcontrollers are normally less expensive than microprocessors.
True. A microcontroller is sold as a complete, low-cost chip, and it needs few or no external parts.

2. Which system board is cheaper, microcontroller-based or general-purpose microprocessor-based?
The microcontroller-based board. The microcontroller already has RAM, ROM and I/O on the chip, so the board needs fewer chips, less wiring and a smaller PCB.

3. A microcontroller normally has which devices on-chip?
(d) all of the above. It has RAM, ROM and I/O ports, plus usually timers and other peripherals.

4. A general-purpose microprocessor normally needs which devices attached?
(d) all of the above. The microprocessor is mainly a CPU, so RAM, ROM and I/O must be added externally. This is why a PC has separate memory chips and I/O controllers.

5. Why is an embedded system also called a dedicated system?
It is built to do one specific task, or a small fixed set of tasks, and not to run arbitrary programs. Examples are a microwave oven controller, a washing machine or a car's engine control unit. The user can't load new applications on it the way they can on a general-purpose PC.

6. What does "embedded system" mean?
It is a computer system (a microcontroller or microprocessor with its program and supporting hardware) built into a larger device or machine to control it or perform a function in it. The user usually doesn't see it as a computer. It is hidden inside products such as phones, cars, printers, appliances and medical devices.

7. Why does having multiple sources of a given product matter?
A second source (several manufacturers making the same or a compatible chip) gives the designer:
    - Supply security: if one maker has a shortage, stops production or has a factory problem, the product can still be built.
    - Competitive pricing: competition between suppliers keeps prices lower.
    - Long-term availability: the part is more likely to stay in production for the life of the product.
    - Compatibility: designs can switch suppliers without redesign. The 8051, for example, is made by Intel, Atmel, Philips (NXP), Dallas and others.


<h2> chapter 2</h2>

 - In the CPU, registers are used to store information temporarily.
 - general purpose registers go from R0 to R12
    - the Stack Pointer is in R13
    - the Link Register is in R14
    - the Program Counter is in R15
- the MOV instruction: copies data from register to register or by an immediate value, for the immediate vlaue its limited to 8 bits only for a 32 bit processor
    - for example:
        - MOV R1, R2 //copy contents of R2 into R1 (R2 = R1)
        - MOV R1, #25 //load R1 with 25 (R1=25)
        - MOV R1, #0x86 //copy 0x86 into R1
- how to fix the problem of having to load 8 bit only number into register using MOV? use LDR to load any 32 bit value to register
    - LDR R1, = ox11223344
- the ADD instruction:
    - ADD R1, R2, R3 //means add contents of R2 + R3 and store it in R1
    - MOV R1, #0x45;
        - ADD R2, R1, 0x46
- the SUB instruction: very similar to addition
    - SUB R1, R2, R3 // R1 = (R2 -R3)

1. True or false: I/O registers are located in memory space in Arm microcontrollers.
True. Arm uses memory-mapped I/O. The peripheral registers (GPIO, timers, UART, and so on) sit at specific addresses in the same address space as RAM and Flash, with no separate I/O address space. The program reads and writes them with ordinary load/store instructions (LDR/STR), or through pointers in C. In Cortex-M devices the peripheral region is typically at 0x4000_0000 and above.

2. What is the use of Flash memory in Arm microcontrollers?
Flash is the on-chip, non-volatile memory that holds the program code (firmware) and constant data. Because it keeps its contents when power is removed, the microcontroller can start running the program as soon as it is powered on or reset.

- Continue LDR instruction
    - LDR Rd,[Rx] ; load Rd with the contents of location pointed to by Rx register. Rx contains an address between 0x00000000 to 0xFFFFFFFF
    - The LDR instruction tells the CPU to load (read in) one word (32-bit or 4 bytes) of data from a
memory location pointed to by Rx to the register Rd. Since each memory location can hold only one byte
(Arm is a byte addressable CPU), and the CPU registers are 32-bit wide, the LDR will bring in 4 bytes of
data from 4 consecutive memory locations. The locations can be in the SRAM, a Flash memory or I/O
registers.
    - For example, the “LDR R2, [R5]” instruction copies the contents of memory locations pointed to
by R5 into register R2. Since the R2 register is 32-bit wide, it expects a 32-bit operand in the range of
0x00000000 to 0xFFFFFFFF. That means the R5 register gives the base address of the memory in which it
holds the data. Therefore, if R5=0x80000, the CPU will fetch into register R2 the contents of memory
locations 0x80000, 0x80001,0x80002, and 0x80003.
    - lets assume R1 = 0x2000100 and use the instructions:
        - LDR R2, [R1]
    - then locations 0x2000100 to 0x2000103 contain the following : 0x15, 0x14, 0x23, 0x32 (highest address)
    - then R2 will be loaded with = ox32231415

- the STR instruction: it bascially does the opposite of what LDR does, and we place the source register first:
    - STR R3, [R1] //will copy the contents of R3 into locations pointed to by R1, the locations 0x20000200 through 0x20000203 in the SRAM memory.

- The LDRB instruction: tells the CPU to load (copy) one byte from a memory location pointed to by
Rx into the least significant byte of Rd. After this instruction is executed, the least significant byte of Rd
will have the same value as the memory location pointed to by Rx. It must be noted that the unused
portion (the upper 24 bits) of the Rd register will be filled by all zeros.
    - lets say R5= 0x4000200 and location 0x4000200 has content: 0x76
    - then :
        - LDRB R1, [R5] //so R1 will be loaded with: 0x00000076
    - so basically this intsruction only takes the lowest address value and stores it in the specified register, so instead of bringing in 32 bits of data we only bring in 8 and fill rest with zeros

- The STRB instruction: to put content or values INTO the memory address (so the opposite of the last two instructions)
    - The STRB instruction tells the CPU to store (copy) the least significant byte of Rx to a memory
location pointed to by the Rd register. After this instruction is executed, the memory locations pointed to
by the Rd will have the same byte as the lower byte of the Rx,
    - assume R5 = 0x4000200 and R1 =0x42315567 
    - then 
        - STRB R1, [R5] //so now location 0x4000200 has value 0x67 stored in it

- LDRH instruction: load with the half word pointed to by the register; starting at LSB 
    - LDRH R1, [R5] // lets assume R5 = 0x4000200 and location 0x4000200 has content: 0x56768990 then R7= ox00008990

| Data Size | Bits | Decimal Range | Hexadecimal Range | Load Instruction Used |
|-----------|------|---------------|-------------------|-----------------------|
| Byte      | 8    | 0 – 255       | 0 – 0xFF          | LDRB                  |
| Half-word | 16   | 0 – 65,535    | 0 – 0xFFFF        | LDRH                  |
| Word      | 32   | 0 – 2³² − 1   | 0 – 0xFFFFFFFF    | LDR                   |

- STRH instruction: takes the address of the second register and stores a the half word of the first register in it
    - STRH R1, [R5] // assume R5 = 0x4000200 and R1= 0x12345678 then address : 0x4000200 will have content 0x78 and address 0x4000201 will have content : 0x56

| Data Size | Bits | Decimal       | Hexadecimal    | Store Instruction Used |
|-----------|------|---------------|----------------|------------------------|
| Byte      | 8    | 0 – 255       | 0 – 0xFF       | STRB                   |
| Half-word | 16   | 0 – 65535     | 0 – 0xFFFF     | STRH                   |
| Word      | 32   | 0 – 2³² − 1   | 0 – 0xFFFFFFFF | STR                    |

Review Questions
1. True or false. You can’t store an immediate value directly into a memory location.
    - true , because you have to mov the value then store an immendiate value into memory location. You must first put the value in a register (MOV/LDR), then STR/STRB it
2. Write instructions to store byte value 0x95 into memory location with address 0x20.
    - MOV R1, #0x95
    - MOV r2, #0x20
    - STRB R1, [R2] // R2= 0x20, R1=ox12345695
3. Write instructions to store the content of R2 to memory location pointed to by R8.
    - STR R2, [R8]
4. Write instructions to load values from memory locations 0x20–0x23 into R4 register.
    - LDRH R4, [R3] // R3=ox20
5. What is the largest hex value that can be stored in a single byte location in the data memory?
What is the decimal equivalent of this value?
    - 0xff, 255
6. “LDR R6, [R3]” puts the result in _____.
    - R6
7. What does “STRB R1, [R2]” do?
    - stores one byte from R1 value into memory address pointed to by R2, so lets say R2= 0x4000200 and R1= 0x12345678 then address 0x4000200 will have content =0x78
8. What is the largest hex value that can be moved into four consecutive locations in the data
memory? What is the decimal equivalent of this value?
    - 0xffffffff

Current Program Status Register: flag register to indicate arithmetic conditions. there are a couple of flags:
- the N flag (negative): If the MSB bit of the result is zero, then N = 0 and the result is positive.
If the D31 bit is one, then N = 1 and the result is negative
- The Z flag (zero flag): The zero flag reflects the result of an arithmetic or logic operation. If the result is zero, then Z = 1. Therefore, Z = 0 if the result is not zero.
- The carry flag (C): This flag is set whenever there is a carry out from the D31 bit. This flag bit is affected after a 32-bit addition or subtraction.
- The overflow flag (V): This flag is set whenever the result of a signed number operation is too large, causing the highorder bit to overflow into the sign bit. In general, the carry flag is used to detect errors in unsigned arithmetic operations while the overflow flag is used to detect errors in signed arithmetic operations.
- If we need an instruction to update the value of status bits in CPSR, we have to put the ‘S’ suffix at the end of the opcode. That means, for example, ADDS instead of ADD is used, and SUBS instead of SUB.
Show the status of the C and Z flags after the addition of
1. 0x0000009C and 0xFFFFFF64 in the following instruction:
; assume R1 = 0x0000009C and R2 = 0xFFFFFF64
    - ADDS R2, R1, R2 ; add R1 to R2 and place the result in R2
        - 0x0000009C + 0xFFFFFF64 = 0x100000000 with C=1, N= 1
2. 0x0000009C and 0xFFFFFF69 in the following instruction:
; assume R1 = 0x0000009C and R2 = 0xFFFFFF69
    - ADDS R2, R1, R2 ; add R1 to R2 and place the result in R2
        - result = 0x100000005, C=1 and Z= 0 because R2= ox00000005 so the result is not zero

- Show the status of the Z flag during the execution of the following program:
    - MOV R2, #4 ; R2 = 4
    - MOV R3, #2 ; R3 = 2
    - MOV R4, #4 ; R4 = 4
    - SUBS R5, R2, R3 ; R5 = R2 - R3 (R5 = 4 - 2 = 2) //Z=0
    - SUBS R5, R2, R4 ; R5 = R2 - R4 (R5 = 4 - 4 = 0) // Z=1
3. Find the C and Z flag bits for the following code:
    - ; assume R2 = 0x67
    - ; assume R1 = 0x99
        - ADDS R2, R1, R2
            -  C=1, Z=1
- to store a hex value: put #0x before the number
- to store a decimal just put the #number
- to store a binary number you have to put #2_binarynumber
- to store ASCII charcters you put them in single quotes ex: #'64'

- assembler directives: instructions tell cpu what to do, directives give directions to assembler
    - The AREA directive tells the assembler to define a new section of memory. The memory can be
code (instructions) or data and can have attributes such as READONLY, READWRITE, and so on. This is
used to define one or more blocks of indivisible memory for code or data to be used by the linker. Every
assembly language program has at least one AREA. The following is the format:
        - AREA sectionname, attribute, attribute, ... The following line defines a new area named MY_ASM_PROG1 which has CODE and READONLY attributes:
            - AREA MY_ASM_PROG1, CODE, READONLY

    - END: Another pseudocode is the END directive. This indicates to the assembler the end of the source      file. The END directive is the last line of the Arm assembly program, meaning that anything after the END directive in the source file is ignored by the assembler.
    - Program 2-1: Add Two Values: Arm assembly language program to add some data and store the SUM in R3.
```asm
        EXPORT __main
        AREA    PROG_2_1, CODE, READONLY
__main
        MOV     R1, #0x25       ; R1 = 0x25
        MOV     R2, #0x34       ; R2 = 0x34
        ADD     R3, R2, R1      ; R3 = R2 + R1
HERE    B       HERE            ; stay here forever
        END
        ;Result: R3 = 0x25 + 0x34 = 0x59
```
6. Give the value in memory location 0x200000 after the execution of the following instructions:
    - MYCOUNT EQU 0x95
    - MYMEM EQU 0x200000
    - MOV R0, #MYCOUNT ; R0=0x95
    - LDR R2, =MYMEM ; R2= 0x200000
    - STRB R0, [R2] ; address 0x200000 has content or value = 0x95

7. Give the value in data memory 0x630000 after the execution of the following instructions:
    - MYDATA EQU 12 
    - MYMEM EQU 0x00630000
    - FACTOR EQU 0x10
    - MOV R1, #MYDATA ; R1=0x0C
    - MOV R2, #FACTOR ; R2= 0x10
    - LDR R3, =MYMEM ; R3=0x00630000
    - ADD R1, R2, R1 ; R1=0x10+0x0C  = 0x1C
    - STRB R1, [R3] ; data memory ox630000 will have content 0x1C stored init

8. Write an Arm assembly program that loads R2 and R3 with 22 and 33, respectively. Then, adds
R2 to R3.
    - MOV R2, #22
    - MOV R3, #33
    - ADDS R3, R2, R3 ; R3 = R2 + R3= 22+33= 55

| Directive | Description |
|-----------|-------------|
| DCB | Allocates one or more bytes of memory, and defines the initial runtime contents of the memory. |
| DCW | Allocates one or more halfwords of memory, aligned on two-byte boundaries, and defines the initial runtime contents of the memory. |
| DCWU | Allocates one or more halfwords of memory, and defines the initial runtime contents of the memory. The data is not aligned. |
| DCD | Allocates one or more words of memory, aligned on four-byte boundaries, and defines the initial runtime contents of the memory. |

- Strings: You can use DCB together with double quotations to store strings. The following snippet of code,
stores “Hello World!” in the flash memory:
    - AREA MY_STRINGS, CODE, READONLY
    - MY_MSG DCB “Hello World!”

- SPACE directive: Using the SPACE directive, we can allocate memory for variables without initial values. The
following lines allocate 4 and 2 bytes of memory and name them as LONG_VAR and OUR_ALFA:
    - LONG_VAR SPACE 4 ; Allocate 4 bytes
    - OUR_ALFA SPACE 2 ; Allocate 2 bytes

Review Questions
1. True or false. DCB allocates a byte of memory.
    - true 
2. True or false. DCB cannot initialize memory.
     - false 
3. True or false. SPACE allocates memory.
    - True. SPACE reserves a zeroed block of memory

- An assembly language instruction consists of four fields:
    - [label] opcode [operands] [; comment] square brackets are optional fields
    - In addition to the instructions, an assembly language program contains directives. While instructions tell the CPU what to do, directives give directions to the assembler.
        - For example, in Program 2-4, the MOV and ADD instructions are commands to the CPU, AREA and END are       directives to the assembler.

Review Questions
1. What is the purpose of assembler directives?
    - to tell the assember what to do
2. **Instructions** are translated by the assembler into machine code, whereas
**directives** are not.
3. True or false. Assembly language is a high-level language.
    - false
4. Which of the following instructions produces machine code? List all that do.
(a) MOV R6, #0x25 (b) ADD R2, R1, R3 (c) END (d) HERE B HERE
    - a, b, d
5. True or false. Assembler directives are not used by the CPU itself. They are simply a guide to the
assembler.
    - true 
6. In Question 4, which one is an assembler directive?
    - the END

- Instructions are commands for the CPU. The assembler translates each one into machine code, and the CPU executes it at runtime.
- Directives are commands for the assembler. They tell it how to build the program (where to put data, how much memory to set aside, where the file ends). They are acted on at assembly time and produce no executable machine code of their own.

3. Which of the following files is usually produced by a text editor?
(a) myprog.asm (b) myprog.obj (c) myprog.hex (d) myprog.lst
    - .asm file
4. Which of the following files is produced by an assembler?
(a) myprog.asm (b) myprog.obj (c) myprog.hex (d) myprog.lst
    - myprog.obj is the object file, containing the machine code.
    - myprog.lst is the list file, showing each source line alongside its address and generated machine code.

- Program counter in the Arm: The most important register in Arm is the PC (program counter). As we mentioned earlier, register R15 is the program counter in Arm CPU. The program counter is used by the CPU to point to the address of the next instruction to be executed. As the CPU fetches the opcode from the program memory, the
program counter is incremented automatically to point to the next instruction.
- “at what address does the CPU wake up to when power is applied or when the CPU is reset?” Each microprocessor is different. In the case of the Cortex-M microcontrollers, when the CPU is powered up or reset, the PC (program counter) is loaded with the contents of memory location 0x00000004.
    - Therefore, the instruction “MOV R1, #0x25” has a machine code of “F04F0125”. See Figure 2-16. Similarly, the machine code “F04F0234” is located in location 0x00000004 and represents the opcode and the operands for the instruction “MOV R2, #0x34”. In the same way, machine code “EB020301” is located in address offset 0x00000008 and represents the opcode and the operand for the instruction “ADD R3, R1, R2”. The opcode for “B HERE” and its target address offset are located in location 0x0000000C. so bascilaly the sddress of the PC increments by 4 at each line of code

- The idea of pipelining in its simplest form is to allow the CPU to fetch and execute at the same time. That is an instruction is being fetched while the previous instruction is being executed.
    - One limitation of pipelining is that the speed of execution is limited to the slowest stage of the pipeline.
- Cortex-M (except Cortex-M0) uses Harvard architecture, which means that there are separate buses for the code and the data memory. See Figure 2-22. The Harvard architecture feeds the CPU with both code and data at the same time via two sets of buses, one for code and one for data. This lets the CPU fetch the next instruction while accessing the memory using the LDR/STR instructions.

- Let's walk through LDR R2, [R5] with made-up values, so you can see each step.
    - Starting state:
        - R5 = 0x20000200 (this is an address, not the data itself)
        - SRAM location 0x20000200 contains 0x0000007B (decimal 123)
        - R2 = 0x00000000 (we'll watch this change)

    - Step by step:
        - The CPU reads R5. It finds 0x20000200 and treats it as the address of the data it wants.
        - The CPU puts 0x20000200 on the address bus. This is the CPU saying "I want whatever is stored at this location."
        - The memory system decodes the address. 0x20000200 falls in the SRAM range (0x20000000 and up), so SRAM responds.
        - SRAM puts the contents of that location on the data bus. It places 0x0000007B on the data bus.
The CPU reads the data bus and stores the value in R2.
    - That's why it's called register indirect addressing: the instruction doesn't contain the address or the data directly. It names a register, and that register points to the data.

<h2>chapter 2 review questions</h2>

Section 2.1: The General-Purpose Registers in the Arm
1. Arm is a(n) _____-bit microprocessor.
    - 32 
2. The general-purpose registers are _____ bits wide.
    - 32
3. The value in MOV R2, #value is _____ bits wide.
    - 8
4. The largest number that an Arm GPR register can have is _____ in hex.
    - 0xffffffff
5. What is the result of the following code and where is it kept?
    - MOV R2, #0x15
    - MOV R1, #0x13
    - ADD R2, R1, R2
        - result: r2 = 28
6. Which of the followings is (are) illegal?
(a) MOV R1, #0x52 (b) MOV R2, #0x50 (c) MOV R1, #0x00
(d) MOV R1, 255 (e) MOV R17, #25 (f) MOV R23, #0xF5
(g) MOV 123, 0x50 (h) MOV R1,#0x1234
    - d, e, f, g, h
7. Which of the following is (are) illegal?
(a) ADD R2, #20, R1 (b) ADD R1, R1, R2 (c) ADD R5, R16, R3
    - c
8. What is the result of the following code and where is it kept?
    - MOV R9, #0x25
    - ADD R8, R9, #0x1F
        - r8 = 25 + 1f
9. What is the result of the following code and where is it kept?
    - MOV R1, #0x15
    - ADD R6, R1, #0xEA
        - r6 = r1+EA
10. True or false. We have 32 general purpose registers in the Arm.
    - false
11. True or false. R13 and R14 are special function registers.
    - yes
12. Show the lowest and highest values (in hex) that the Arm program counter can take.
    - lowest: 0x00000000 and highest = 0xffffffff

Section 2.2: The Arm Memory Map
13. True or false. The peripheral registers are mapped to memory space.
    - yes
14. True or false. The On-chip Flash is the same size in all members of Arm.
    - no
15. True or false. The On-chip data SRAM is the same size in all members of Arm.
    - no
16. What is the maximum number of bytes that the Arm can access?
    - 2^32 bytes
17. Find the address of the last location of on-chip Flash for each of the following, assuming the first
location is 0:
(a) Arm with 32 KB (b) Arm with 8 KB
(c) Arm with 64 KB (d) Arm with 16 KB
(e) Arm with 128 KB (f) Arm with 256 KB
18. A given Arm has 0x7FFF as the address of the last location of its on-chip ROM. What is the size of
on-chip Flash for this Arm?
    - 0111 1111 1111 1111 = 
19. Repeat Question 18 for 0x3FFF.
20. Find the on-chip program memory size in K for the Arm chip with the following address ranges:
(a) 0x0000–0x1FFF (b) 0x0000–0x3FFF
(c) 0x0000–0x7FFF (d) 0x0000–0xFFFF
(e) 0x0000–0x1FFFF (f) 0x00000–0x3FFFF
21. Find the on-chip program memory size in K for the Arm chips with the following address ranges:
(a) 0x00000–0xFFFFFF (b) 0x00000–0x7FFFF
(c) 0x00000–0x7FFFFF (d) 0x00000–0xFFFFF
(e) 0x00000–0x1FFFFF (f) 0x00000–0x3FFFFF

Section 2.3: Load and Store Instructions in Arm
22. Show a simple code to store values 0x30 and 0x97 into locations 0x20000015 and 0x20000016,
respectively.
    - mov r1, #0x30
    - ldr r1 = 0x20000015
    - strb r1, [r2]
    - mov r3, #0x97
    - ldr r3 = 0x20000016
    - strb r1, [r4]
23. Show a simple code to load the value 0x55 into locations 0x20000030–0x20000038.
    - mov r1, #ox55
    - ldr r1= 0x20000030
    - strb r1, [r3]
    - strb r1, [r3, #1]
    - strb r1, [r3, #2]
    - strb r1, [r3, #3]
24. True or false. We cannot load immediate values into the data SRAM directly.
    - true
25. Show a simple code to load the value 0x11 into locations 0x20000010–0x20000015. thats 6 locations
    - mov r1, 0x11
    - ldr r1 = 0x20000010
    - strb r1, [r2]
    - strb r1, [r2, #1]
    - strb r1, [r2, #2]
    - strb r1, [r2, #3]
    - strb r1, [r2, #4]

26. Show a simple code to load the value 0x19 into locations 0x20000034–0x2000003C. thats 9 locations
    - mov r1, #0x19
    - ldr r1 = 0x20000034
    - strb r1, [r2]
    - strb r1, [r2, #1]
    - strb r1, [r2, #2]
27. Show the contents of the memory locations after the execution of each instruction.
(a) LDR R2, =0x129F
LDR R1, =0x20001450
LDR R2, [R1]
(b) LDR R4, =0x8C63
LDR R1, =0x20002400
LDRH R4, [R1]
0x20001450 = ( 0x9f ) 0x20002400 = ( 0x63 )
0x20001451 = ( 0x12 ) 0x20002401 = ( 0x8c )

Section 2.4: Arm CPSR (Current Program Status Register)
28. The status register is a(n) ______ -bit register.
    - 32
29. Which bits of the status register are used for the C and Z flag bits, respectively?
    - c is bit 29 and z is bit 30
30. Which bits of the status register are used for the V and N flag bits, respectively?
    - v= 28 and n = 31
31. In the ADD instruction, when is C raised?
    - never
32. In the ADD instruction, when is Z raised?
    - never
33. What is the status of the C and Z flags after the following code?-
    - LDR R0, =0xFFFFFFFF
    - LDR R1, =0xFFFFFFF1
    - ADDS R1, R0, R1 // r1 = 0xfffffff0 with carry bit =1
        - C =1, Z= 0
39. Show a simple code to (a) load the value 0x23456789 into locations 0x20000060–0x2000006F,
and (b) add them together and place the result in R9 as the values are added. Use EQU to assign
the names TEMP0–TEMP3 to locations 0x20000060–0x2000006F.
    
```asm
        TEMP0 EQU 0x20000060
        TEMP1 EQU 0x2000064
        TEMP2 EQU Ox2000068
        TEMP3 EQU 0x200006C

        EXPORT __main
        AREA    PROG_2_1, CODE, READONLY
__main
        ; store ox23456780 into the 4 words
        LDR R0, = 0x23456780
        LDR R1 = TEMP0
        STR R0, [R1]
        LDR R1 = TEMP1
        STR R0, [R1]
        LDR R1 = TEMP2
        STR R0, [R1]
        LDR R1 = TEMP3
        STR R0, [R1]

        ; part b add the values
        MOV R9, #0
        LDR R1 = TEMP0
        LDR R2, [R1]
        ADD R9, R9, R2
        LDR R1 = TEMP1
        LDR R2, [R1]
        ADD R9, R9, R2
        LDR R1 = TEMP2
        LDR R2, [R1]
        ADD R9, R9, R2


HERE    B       HERE            ; stay here forever
        END
        ;Result: R3 = 0x25 + 0x34 = 0x59
```

Section 2.6: Assembler data allocation directives
40. Allocate 4 bytes of memory and initialize them with 1, 2, 3, and 4.
    - AREA DATA, MYDATA, READONLY
    - DCB 1, 2, 3, 4
41. Using DCB, store your first name in the flash memory.
    - AREA DATA, MYDATA, READONLY
    - NAME DCB "MY NAME", 0
42. Allocate 60 bytes of SRAM.
    - AREA MYAREA, READWRITE
    - SPACE 60
43. Allocate 4 bytes of RAM and name it as Temp.
    - AREA DATA, MYDATA, READONLY
    - TEMP SPACE 4

Section 2.9: The Program Counter and Program ROM Space in the Arm
53. Every Cortex-M loads PC with _________ when it is powered up.
    - 0X00000004
54. Write a program to add each of your 5-digit ID to a register and place the result into memory
location 0x2000100. Use the program listing to show the Flash memory addresses and their
contents. ID= 12345
    - MOV R0, #0
    - ADD R0, R0, #1
    - ADD R0, R0, #2
    - ADD R0, R0, #3
    - ADD R0, R0, #4
    - ADD R0, R0, #5
    - LDR R1 = 0X2000100
    - STR R0,, [R1]

55. Give the addressing mode for each of the following:
(a) MOV R5, R3 (b) MOV R0, #56
(c) LDR R5, [R3] (d) ADD R9, R1, R2
(e) LDR R7, [R2] (f) LDRB R1, [R4]

Section 2.11: Pipelining and Harvard Architecture in Arm
56. The Arm Cortex-M3 uses a pipeline of _______ stages.
    - 3
57. Give the names of the pipeline stages in the Cortex.
    - fetch, decode, execute

<h1>Chapter 3</h1>


- Unsigned numbers are numbers that represent only zero or positive numbers. 
    - All the bits are used to represent data and no bits are set aside for the positive or negative sign.

| Data Size | Bits | Decimal | Hexadecimal | Load instruction used |
|-----------|------|---------|-------------|-----------------------|
| Byte | 8 | 0 – 255 | 0 – 0xFF | STRB |
| Half-word | 16 | 0 – 65535 | 0 – 0xFFFF | STRH |
| Word | 32 | 0 – 2³²-1 | 0 – 0xFFFFFFFF | STR |

*Table 3-1: Unsigned Data Range Summary in Arm*

- ADC (add with carry): This instruction is used for adding multiword (data larger than 32-bit) numbers. The form of the ADC instruction is
    - ADC Rd, Rn, Op2 ; Rd = Rn + Op2 + Carry
- In discussing addition, the following two cases will be examined:
• Addition of single word data

```asm
;------------------------------------------------------------
; Example 3-3: Sum of five 32-bit unsigned words (planet masses)
; Data (decimal): 1000000000, 2000000000, 3000000000,
;                 4000000000, 4100000000
; Result: 64-bit sum in R9:R8 (R9 = upper word, R8 = lower word)
;------------------------------------------------------------

            AREA EXAMPLE3_3, CODE, READONLY
            ENTRY
            EXPORT __main

__main
            ; Load the five data values
            LDR  R1, =1000000000
            LDR  R2, =2000000000
            LDR  R3, =3000000000
            LDR  R4, =4000000000
            LDR  R5, =4100000000

            ; Clear the result registers
            MOV  R8, #0            ; R8 = 0 (lower word of sum)
            MOV  R9, #0            ; R9 = 0 (upper word, accumulates carries)

            ; Add each value; ADC propagates any carry into R9
            ADDS R8, R8, R1        ; R8 = R8 + R1
            ADC  R9, R9, #0        ; R9 = R9 + 0 + Carry

            ADDS R8, R8, R2        ; R8 = R8 + R2
            ADC  R9, R9, #0        ; R9 = R9 + 0 + Carry

            ADDS R8, R8, R3        ; R8 = R8 + R3
            ADC  R9, R9, #0        ; R9 = R9 + 0 + Carry

            ADDS R8, R8, R4        ; R8 = R8 + R4
            ADC  R9, R9, #0        ; R9 = R9 + 0 + Carry

            ADDS R8, R8, R5        ; R8 = R8 + R5
            ADC  R9, R9, #0        ; R9 = R9 + 0 + Carry

HERE        B    HERE              ; stop here
            END
```

• Addition of multiword data
- SBC (subtract with borrow): SBC Rd, Rn, Op2 ; Rd = Rn – Op2 – 1 + C This instruction is used for subtraction of multiword (data larger than 32-bit) numbers. Notice that in some other architectures, the CPU inverts the C flag after subtraction so the content of carry flag is the borrow bit of subtract operation.
- Multiplication of unsigned numbers in Arm: The Arm gives you two choices of unsigned multiplication: regular multiply and long multiply. The regular multiply instruction (MUL) is used when the result is less than 32-bit, while the long multiply (MULL) is used when the result is greater than 32-bit.
    - MUL (multiply)
        - MUL Rd, Rn, Op2 ; Rd = Rn × Op2. In multiplication, all the operands must be in register. Immediate value is not allowed as an operand.
    - For this reason, we must use UMULL (unsigned multiply long) instruction if the result is going to 
    be greater than 0xFFFFFFFF.
    - UMULL (unsigned multiply long)
        - UMULL RdLo, RdHi, Rn, Op2 ; RdHi:RdLoRd = Rn × Op2
        - LDR R1, =0x54000000 ; R1 = 0x54000000 
        - LDR R2, =0x10000002 ; R2 = 0x10000002
        - UMULL R3, R4, R2, R1 ; 0x54000000 × 0x10000002 = 0x054000000A8000000
        - ; R3 = 0xA8000000, the lower 32 bits
        - ; R4 = 0x05400000, the higher 32 bits

- Division of unsigned numbers in Arm to divide unsigned numbers UDIV can be used:
    - UDIV Rd, Rn, Op2 ; Rd = Rn / Op2  
    - The following example divides 8 by 3 and stores the result in R5:
        - MOV R1, #8 ; R1 = 8
        - MOV R2, #3 ; R2 = 3
        - UDIV R5, R1, R2 ; R5 = 8/3 = 2
- RSB (reverse subtract): The format for the RSB instruction is
    - RSB Rd, Rn, Op2 ; Rd = Op2 – Rn // usually its rn-op2
    - remember when you subtract u keep the first number the same and take the 2s complemnet of the seconf number and then add the first origional number and the 2s complement form of the second one
- Multiply and Accumulate Instructions in Arm: In some applications such as digital signal processing (DSP) we need to multiply two variables and add the result to another variable. The Arm has an instruction to do both in a single instruction. The format of MLA (multiply and accumulate) instruction is as follows:
    - MLA Rd, Rm, Rs, Rn ; Rd = Rm × Rs + Rn
- if the MLA instruction is used, the destination register will only hold the lower word (32 bits) of the sum and the portion beyond 32-bit is dropped. For this reason, we must use UMLAL (unsigned multiply and accumulate
long) instruction if the result is going to be greater than 0xFFFFFFFF. The format of UMLAL instruction is
as follows:
    - UMLAL RdLo, RdHi, Rn, Op2 ; RdHi:RdLo = Rn × Op2 + RdHi:RdLo

| Instruction (Flags Unchanged) | Action | Instruction (Flags Changed) | Action |
|-------------------------------|--------|-----------------------------|--------|
| AND | ANDing | ANDS | ANDing and set flags |
| ORR | ORing | ORRS | ORing and set flags |
| EOR | Exclusive-ORing | EORS | Exclusive-ORing and set flags |
| BIC | Bit clearing | BICS | Bit clearing and set flags |

- AND
    - AND Rd, Rn, Op2 ; Rd = Rn ANDed Op2 // same thing for ORR, EOR
- BIC (bit clear): The BIC (bit clear) instruction is used to clear the selected bits of the Rn register. The selected bits are held by Op2. In reality, the BIC instruction performs AND operation on Rn register with the complement of Op2 and places the result in destination register.
    - BIC Rd, Rn, Op2 ; clear certain bits of Rn specified
    - MOV R2, #0xAA
    - BIC R3, R2, #0x0F ; now R3 = 0xAA AND 0xF0 = 0xA0
- MVN (move not)
    - MVN Rd, Rn ; move the complement of Rn to Rd
    - The MVN (move not) instruction is used to generate one’s complement of an operand. For example, the      instruction “MVN R2, #0” will make R2=0xFFFFFFFF.
- Section 3.3: Shift and Rotate Instructions: In this section we explore the shift and rotate instructions.
- LSL (Logical Shift Left) instruction (<<) so it moves the digits towards the left towards the msb and fills rest with zeros
    - LSL Rd, Rm, Rn
    - Shift left is a logical shift. It is the reverse of LSR. After every shift, the LSB is filled with 0 and the MSB goes to C flag in CPSR if the ‘S’ suffix is used in the instruction.
    - LDR R1, =0x0F000006
    - LSLS R2, R1, #8 //means shift the number r1 8 times and store result on r2 and updat flags in they do
    - After eight shifts left, the R2 register has 0x00000600 and C = 1. The eight MSBs are lost through the
carry, one by one, and 0s fill the eight LSBs.
    - Notice that the LSL instruction multiplies the content of the register by power of 2 as long as there
is no carry out. For example, when a number is shifted left 3 times, it is multiplied by 23.
- LSR (Logical Shift Right) Instruction (>>) shift to right towrdas the lsb and fill the top with zeros
    - LSR Rd, Rm, Rn 
    - The operand is shifted right bit by bit, and for every shift the LSB (least significant bit) will go to
the carry flag if the ‘S’ suffix is used in the instruction and the MSB (most significant bit) is filled with 0.
    - One can use the LSR to divide a number by 2.
- ROR (Rotate Right) instruction. so bascilally when we rotate before we would throw away the bits now we reserve them with rotation so in ROR when we rotate right whatever leave the lsb side gets to enter back from the msb side 
    - ROR Rd, Rm, Rn ; Rd=rotate Rm right Rn bit positions
    - LDR R2, =0x00000010
    - ROR R0, R2, #8 ; R0=R2 is rotated right 8 times ; now, R0 = 0x10000000, C=0
- RRX (Rotate Right with extend) instruction
    - RRXS Rd, Rm ; Rd=rotate Rm right 1 bit through C flag. Each bit of Rm register is rotated from left to right one bit through C flag when RRXS instruction is used.

<h1>Chapter 4: Branch, Call, and Looping in Arm</h1>
- Section 4.1: Looping and Branch Instructions
- Using instruction BNE for looping: The BNE (branch if not equal) instruction uses the zero flag in the status register (CPSR). The BNE instruction is used as follows:
    - BACK ......... ; start of the loop
    - ......... ; body of the loop
    - ......... ; body of the loop
    - SUBS Rn, Rn, #1 ; Rn = Rn - 1, set the flag Z = 1 if Rn = 0 ; rn is like a counter
    - BNE BACK ; branch if Z = 0

```asm
; --- This program adds the value 9 to R0 1000 times ---
; (a) clear R0, (b) add 9 to R0 a thousand times, (c) place the sum in R4

            AREA EXAMPLE4_1, CODE, READONLY
            ENTRY
            EXPORT __main

__main
            LDR  R2, =1000         ; R2 = 1000 (decimal), loop counter
            MOV  R0, #0            ; R0 = 0 (sum)

AGAIN       ADD  R0, R0, #9        ; R0 = R0 + 9
            SUBS R2, R2, #1        ; decrement counter and set the flags have to use it to update flags or we cant use BNE
            BNE  AGAIN             ; repeat until counter = 0 (when Z = 1)

            MOV  R4, R0            ; place the sum in R4

HERE        B    HERE              ; stay here
            END
```

```asm
; --- Write a program to place value 0x55 into 100 consecutive bytes of RAM locations. ---
; (a) clear R0, (b) add 9 to R0 a thousand times, (c) place the sum in R4

RAM_ADDR EQU 0x20000000
EXPORT __main
AREA EXAMPLE4_2, CODE, READONLY
__main
MOV R2, #25 ; counter (25 x 4 = 100 byte block size)
LDR R1, =RAM_ADDR ; R1 = RAM Address
LDR R0, =0x55555555 ; R0 = 0x55555555
OVER STR R0, [R1] ; send it to RAM
ADD R1, R1, #4 ; R1 = R1 + 4 to increment pointer
SUBS R2, R2, #1 ; R2 = R2 – 1 for decrement counter
BNE OVER ; keep doing it
HERE B HERE
END
```
- pg 108 and 109 important
- BCC : branch if carry is clear: C=0
    - u have to use ADDS, SUBS, RORS and so on to update flags so conditionals for loop is executed
- Comparison of unsigned numbers: It must be emphasized that “CMP Rn, Op2” instruction is really a subtract
operation (SUBS) without a destination. Op2 is subtracted from Rn (Rn – Op2), the result is discarded and flags are set accordingly.
    - CMP Rn, Op2 ; compare Rn with Op2 and set the flags
| Comparison | C | Z |
|------------|---|---|
| Rn > Op2 | 1 | 0 |
| Rn = Op2 | 1 | 1 |
| Rn < Op2 | 0 | 0 |
- TEQ (test equal): 
    - TEQ Rn, Op2 ; Rn EX-ORed with Op2 and flag bits are set
    - The TEQ instruction is used to test to see if the contents of two registers or one register and the
immediate value are equal. Like CMP and TST, TEQ is an EORS instruction without a destination. After the
source operands are Ex-ORed together the flag bits are set according to the result. If result is 0, then Z flag is raised and one can use BEQ (branch zero) to make decision.
- uncoditional branch: b (branch) and bx branch
- Section 4.2: Calling Subroutine with BL: Another control transfer instruction is the BL (branch with link) instruction, which is used to call a subroutine. Subroutines are often used to perform tasks that need to be performed frequently. This makes a program more structured in addition to saving memory space.
- Before jumping to a subroutine, BL saves the address of the instruction immediately following the BL call into R14 so the processor knows where to resume execution later
- **a very important example**
```asm
; This program fills a block of memory with a fixed value and
; then transfers (copies) the block to a new area of memory

RAM1_ADDR   EQU  0x40000000        ; Change the address for your Arm
RAM2_ADDR   EQU  0x40000100        ; Change the address for your Arm

            AREA PROGRAM4_3, CODE, READONLY
            ENTRY
            EXPORT __main

__main      PROC ;here just list all the subroutines 
            BL   FILL              ; call block fill subroutine
            BL   COPY              ; call block transfer subroutine
HERE        B    HERE              ; branch here (stay here)
            ENDP

; ---------------- BLOCK FILL SUBROUTINE
FILL        PROC
            LDR  R1, =RAM1_ADDR    ; R1 = RAM address pointer; r1=0x40000000
            MOV  R0, #10           ; counter
            LDR  R2, =0x55555555   ; value to fill with, r2=0x55555555
L1          STR  R2, [R1]          ; send it to RAM, so the r1 points to an address, fill the content of that address with r2
            ADD  R1, R1, #4        ; R1 = R1 + 4 to increment pointer so go to next address, 0x40000004
            SUBS R0, R0, #1        ; R0 = R0 - 1 to decrement counter
            BNE  L1                ; keep doing it until R0 is 0; stay in this routine until counter is 0
            BX   LR                ; return to caller ; i think now we can go to the copy subroutine
            ENDP

; ---------------- BLOCK COPY SUBROUTINE
COPY        PROC
            LDR  R1, =RAM1_ADDR    ; R1 = RAM address pointer (source)
            LDR  R2, =RAM2_ADDR    ; R2 = RAM address pointer (destination)
            MOV  R0, #10           ; counter
L2          LDR  R3, [R1]          ; get from RAM1, store whatevr is in RAM1 address into r3
            STR  R3, [R2]          ; send it to RAM2; r2 points to address fill content of that address with r3
            ADD  R1, R1, #4        ; increment pointer for RAM1
            ADD  R2, R2, #4        ; increment pointer for RAM2
            SUBS R0, R0, #1        ; decrement counter
            BNE  L2                ; keep doing it until R0 is 0
            BX   LR                ; return to caller
            ENDP

            END
```
- Section 4.4: Stack in Arm Cortex
- Storing data on to the stack is called push and getting data from the stack is called pop.Each stack has a stack pointer (SP) that points to the top-of-stack where data is pushed onto or popped off. In Arm Cortex, register R13 is used as stack pointer.
- PUSH {R5-R9} ;store R5, R6, R7, R8, and R9 onto the stack
    - When we push data onto the stack, the SP is decremented by 4 to point to the word above the top of stack and then the content of a register is copied into that space.
- Popping the contents of the stack back into a given register is the opposite process of pushing. When the POP instruction is executed, the data in the top location of the stack is copied the registers and the SP is incremented by 4.
- Section 5.1: Signed Numbers Concept
- The overflow flag is set to 1 when there is a carry into the most significant bit (D31) or out of the
most significant bit, but not both.
- In summary, after executing the instruction CMP Rn, Op2 the flags are changed as follows:
    - Op2 > Rn V = N
    - Op2 = Rn Z = 1
    - Op2 < Rn N ≠ V
- **important example**
```asm
; Finding the lowest of signed numbers
AREA PROG5_1, CODE, READONLY
__main LDR R0, =SIGN_DAT
MOV R3, #9
LDRSB R2, [R0] ; bring first number into R2 and sign extend it
LOOP ADD R0, R0, #1 ; point to next
SUBS R3, R3, #1 ; decrement counter
BEQ DONE ; if R3 is zero, done
LDRSB R1, [R0] ; bring next number into R1 and sign extend it
CMP R1, R2 ; compare R1 and R2
MOVLT R2, R1 ; if R1 is smaller, keep it in R2
B LOOP
DONE LDR R0, =LOWEST ; R0 = address of LOWEST
STR R2, [R0] ; store R2 in location SUM
HERE B HERE
SIGN_DAT DCB +13, -10, +19, +14, -18, -9, +12, -19, +16
ALIGN
AREA VARIABLES, DATA, READWRITE
LOWEST DCD 0
END
```
- CMN instruction: While the CMP instruction sets the flags by subtracting operand2 from operand1, the CMN sets the flags by adding operand2 from operand1. As the result CMN compares the destination operand with the negative of the source operand:
- **important example**
```asm
EXPORT __main
AREA EXAMPLE5_11, CODE, READONLY
__main MOV R5, #13
LDR R0, =OUR_DATA
MOV R3, #9
BEGIN
LDRSB R1, [R0] ; R1 = contents of loc. pointed to by R0
; (sign extended)
CMN R1, R5 ; compare R1 and negative of R5
BEQ FOUND ; branch if R1 is equal to negative of R5
ADDS R0, R0, #1 ; increment pointer
SUBS R3, R3, #1 ; decrement counter
BNE BEGIN ; if R3 is not zero branch BEGIN
NOT_FOUND B NOT_FOUND
FOUND B FOUND
OUR_DATA DCB +13, -10, -13, +14, -18, -9, +12, -19, +16
END
```
- LDRSB loads into the destination register a byte from memory and sign extends
    - assume memory location 0x80000 has +96 = 0110 0000 and R1=0x80000
        - LDRSB R0, [R1] ; now R0 = 00000000000000000000000001100000
- LDRSH loads the destination register with a 16-bit signed number and sign-extends to the rest of
the 16 bits of the 32-bit register.
    - ; assume 0x80000 contains +260 = 0000 0001 0000 0100 and R1=0x80000
        - LDRSH R0, [R1] ; R0=0000 0000 0000 0000 0000 0001 0000 0100
    - The sign bit of the 16-bit data is copied to the rest of the 32-bit register.
- calculate sum of signed numbers example:
```asm
    AREA PROG, CODE, READONLY
    LDR R0, = signData
    MOV R3, #6
    MOV R2, #0
LOOP LDRSB R1, [R0] ;LOAD INTO R1 AND SIGN EXTEND
    ADD R2, R2, R1
    ADD R0, R0, #1 ; POINT TO NEXT DATA ITEM
    SUB R3, R3 #1 ; DECREMENT COUNTER
    BNE LOOP ; LOOP BACK IF THE REUSLT OF N FLAG OF SUBS = 0, IF N FLAG IS 1 THAT MEANS WE HAVE LOOPED THROUGH ALL THE NUMBERS OR THE DATA VALUES
    LDR R0, =SUM
    STR R2, [R0]
HERE B HERE

    signData DCB +13, -10, +8, -7, +9, -2
    AREA SUMDATA, DATA, READWRITE
    SUM DCD 0
    END 
```
<h1>Chapter 6</h1>
- The rate of data transfer is generally called bus bandwidth. In other words, bus bandwidth is a
measure of how fast buses transfer information between the CPU and memory or peripherals. The wider
the data bus, the higher the bus bandwidth.
- LDR R2, =0x7698E39F ; R2=0x7698E39F
- LDR R1, =0x80000000
- STR R2, [R1]
    - Solution:
    - a) For little endian we have:
        - Location 80000000 = (9F)
        - Location 80000001 = (E3)
        - Location 80000002 = (98)
        - Location 80000003 = (76)
<h1>Chapter 7 </h1>
- The char data type is a byte size data whose bits are designated as D7-D0.
- The short int (or usually referring as short) data type is a 2-byte size data whose bits are designated
as D15-D0. It can be signed or unsigned. In the signed format, the D15 bit is used for the + or - sign and
takes values between -32,768 to +32,767. In the unsigned short int we have values between 0x0000 to
0xFFFF in hex or 0 to 65,535 in decimal since there is no sign and the entire 16 bits are used for the
magnitude.
-The int data type of the ARM processors is 4-byte size and identical to long int data type described
below.
- long int: The long int (or long) data type is a 4-byte size data whose bits are designated as D31-D0. It can
be signed or unsigned. In the signed format the D31 bit is used for the + or - sign and takes values between
–231 to +231–1. In the unsigned long we have values between 0x00000000 to 0xFFFFFFFF in hex.
- Aligned allocation puts each variable at an address that is a multiple of its size (halfwords on even addresses, words on multiples of 4). Unaligned allocation packs them back to back with no gaps.
- long long: The long long data type is an 8-byte size data whose bits are designated as D63-D0. It can be
signed or unsigned. In the signed format the D63 bit is used for the + or - sign and takes values between
–263to +263–1. In the unsigned long long we have values between 0x0000000000000000 to
0xFFFFFFFFFFFFFFFF in hex.
- As discussed in Chapter 3, OR can be used to set a bit, and AND can be used to clear a bit.
- To clear bit(s) in a register,
    - register &= ~MASK;
- To set bit(s) in a register,
    - register |= MASK;
- To toggle bit(s) in a register,
    - register ^= MASK;
<h1> Chapter 8</h1>
- General Purpose I/O (GPIO): The GPIO ports are used for interfacing devices such as LEDs, switches, LCD, keypad, and so on.
