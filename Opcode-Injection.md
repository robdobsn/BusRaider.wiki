One of the more interesting features of the BusRaider is its ability to insert opcodes (and associated data) onto the data bus of the target processor. This capability is used for two purposes:
* To execute software downloaded via the BusRaider, for instance with file formats such a SNA (snapshot) format for the ZX Spectrum which contain register values and execution address. 
* For single-step debugging to read the values of the target processor’s registers at each step.

Operation in each of these cases depends on the use of wait-state generation to hold the target processor at the current 
 execution point and then selectively releasing the wait-state while appropriate instructions are placed on the bus or data read from the bus as appropriate.

### Program Execution with Opcode Injection

NOTE: This option isn’t available in the current BusRaider version and programs are always executed by inserting instructions into the RAM (video memory) of the target machine. It will probably be restored in future. In the case of 
target program execution with opcode injection, the bus control sequence looks as follows:

![Opcode Inject](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/OpcodeInject1.png) 

What we are seeing here is a view of the data bus and control bus while opcode insertion takes place for program execution. The actual instructions being injected are shown below. For each actual opcode (including prefixes 0xDD, 0xED, 0xFD and 0xCB) the M1 line is asserted (low) and the BusRaider uses this to synchronize the start of the sequence. You can see the PAGE line at the bottom which is active (low) when opcodes or data are being inserted onto the Z80 bus. Looking at the blue line you should see the same opcodes and data as in the table below, starting after the leading 0x0000.

```
  	0x00,                       // nop - in case previous instruction was prefixed
        0xdd, 0x21, 0x00, 0x00,     // ld ix, xxxx
        0xfd, 0x21, 0x00, 0x00,     // ld iy, xxxx
        0x21, 0x00, 0x00,           // ld hl, xxxx
        0x11, 0x00, 0x00,           // ld de, xxxx
        0x01, 0x00, 0x00,           // ld bc, xxxx
        0xd9,                       // exx
        0x21, 0x00, 0x00,           // ld hl, xxxx
        0x11, 0x00, 0x00,           // ld de, xxxx
        0x01, 0x00, 0x00,           // ld bc, xxxx
        0xf1, 0x00, 0x00,           // pop af + two bytes that are read as if from stack
        0x08,                       // ex af,af'
        0xf1, 0x00, 0x00,           // pop af + two bytes that are read as if from stack
        0x31, 0x00, 0x00,           // ld sp, xxxx
        0x3e, 0x00,                 // ld a, xx
        0xed, 0x47,                 // ld i, a
        0x3e, 0x00,                 // ld a, xx
        0xed, 0x4f,                 // ld r, a
        0x3e, 0x00,                 // ld a, xx
        0xed, 0x46,                 // im 0
        0xfb,                       // ei
        0xc3, 0x00, 0x00            // jp xxxx

```

The purpose of this code is to set the registers to be as they were when a snapshot was taken (normally this information is extracted from a snapshot file format such as the SNA, Z80 or ZTX formats commonly used with the ZX Spectrum). In cases where only the program counter (execution address) needs to be specified (e.g. TRS80 CMD format) the same opcode injection is used but the other registers are initialised with 0 values.

### Program Execution with Opcode Injection Off

When opcode injection is turned off the approach taken to program execution is to write code into two areas of the target machine’s memory to set registers and execute the program on the target. The code written is as follows:
* Jump instruction at the reset vector location (0 for Z80) which makes execution jump to the register setting code
* Register setting code which is a block of around 55 bytes which is written to a “safe” area of RAM in the target machine. In general this “safe” area will be part of the display RAM and, in that case, the code may show up on the memory mapped display if it is not quickly overwritten.
The actual code executed in this case is identical to that which is injected to set registers

### Register Query Bus Control

The register query opcode injection mechanism works in the same way as described above but with different opcodes and read operations. The overall bus control sequence for single-stepping (which is where register query is used) can be understood from a couple of levels and it is important to understand that this process begins and ends with the Z80 processor held in a wait-state. 

Looking at the entirety of what happens when you click step in the debug UI:

* Any instruction that is previously executing is allowed to complete and the start of a new M1 (instruction fetch) cycle (excluding an M1 on an instruction that was prefixed) is awaited
* When the new M1 cycle begins opcode insertion is started and, in place of the instruction the processor expected, a generated instruction is injected to query one of the registers and/or put the results onto the data bus.
* At certain points the data bus is read by the BusRaider and the contents are stored in its copy of the register state.
* This continues until all the register contents have been read.
* On next final opcode or data injection cycle the BUSRQ signal is generated (while the wait signal is still asserted)
* Wait is released
* BUSACK is awaited
* Once BUSACK is received the contents of target machine’s entire memory is read and copied to a buffer in the Pi Zero
* The BUSRQ is released and the processor is freed to execute but with wait-state generation enabled on all memory requests and this results in it being held at the very next M1 cycle 

The logic analyser capture below shows this entire activity including both the register get and the subsequent RAM grab.

![RAM Grab](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/RamGrab1.png)

Detail of the register read operation can be seen here:

![Register Read](https://github.com/robdobsn/PiBusRaider/blob/master/Blog/RegisterRead1.png) 
The 0xED, 0xB0 and 0x83 values are the completion of the previous instruction (and LDIR prefixed instruction fetch with read and write following). Following this we can see the PAGE line being asserted to avoid RAM conflicts and the instructions 0xF5, 0xED, 0x5F, 0x77 being inserted. There is then a write cycle starting at around 62uS on the timeline and this is during execution of the 0x77 instruction which is LD (HL), A. At this point the BusRaider is reading the data bus for the information contained in this write operation (which happens to have been the R register contents a moment ago) and the BusRaider stores this in the register table that is returned to the debugger.

The full set of opcodes inserted to query registers and then restore state are as follows:

```
    // loop:
        0xF5,           //     push af
        0xED, 0x5F,     //     ld a,r - note that this instruction puts IFF2 into PF flag
        0x77,           //     ld (hl),a
        0xED, 0x57,     //     ld a,i
        0x77,           //     ld (hl),a
        0x33,           //     inc sp
        0x33,           //     inc sp
        0x12,           //     ld (de),a
        0x02,           //     ld (bc),a
        0xD9,           //     exx
        0x77,           //     ld (hl),a
        0x12,           //     ld (de),a
        0x02,           //     ld (bc),a
        0xD9,           //     exx
        0x08,           //     ex af,af'
        0xF5,           //     push af
        0x33,           //     inc sp
        0x33,           //     inc sp
        0x08,           //     ex af,af'
        0xDD, 0xE5,     //     push ix        
        0x33,           //     inc sp
        0x33,           //     inc sp    
        0xFD, 0xE5,     //     push iy - no inc sp as we pop af lower down which restores sp to where it was    
        0x3E, 0x00,     //     ld a, 0 - note that the value 0 gets changed in the code below  
        0xED, 0x4F,     //     ld r, a
        0xF1, 0x00, 0x00,    //     pop af + two bytes that are read is if from stack 
                        //     - note that the values 0, 0 get changed in the code below  
        0x18, 0xDE      //     jr loop 
```

The loop instruction at the end might be regarded as a bit of an oddity as it doesn’t so much create a jump but just puts the program counter (PC) back to where it was before the register query code was injected.
