# [[INTRODUCTION TO HARDWARE|BACK]] 
#comp_eng 
Drilling down a level of detail we see that the CPU is composed of two major components. **The Control Unit** and **the Arithmetic/Logic Unit (ALU)**. This organization is officially known as the Stored Program Digital Computer or more commonly as the Von Neumann Architecture.
	***Von Neumann architecture scheme***
	The template for all modern computers is the Von Neumann architecture, detailed in a 1945 paper by Hungarian mathematician John von Neumann. This describes a design architecture for an electronic digital computer with subdivisions of a processing unit consisting of an arithmetic logic unit and processor registers, a control unit containing an instruction register and program counter, a memory to store both data and instructions, external mass storage, and input and output mechanisms. The meaning of the term has evolved to mean a stored-program computer in which an instruction fetch and a data operation cannot occur at the same time because they share a common bus. This is referred to as the Von Neumann bottleneck and often limits the performance of the system.
    
The next several modules will introduce the basic logic gate that are used to make these various components of the CPU.

***MORE TERMS:***
- **Algorithm** - a finite list of well-defined instructions that carries out an operations
- **Program** - a set of computer instructions that implements an algorithm.Has to compile, link and run.
- **Pseudocode** - falls between an algorithm and a program.Some parts compile and some will not.
- **Instructions Set Architecture (ISA)-** Assembly language level or what the proqrammer can see or use .Includes the data types (bits per word),
   the registers that the programmer has direct control over, instruction types, formatting, and addressing modes.An abstract model of a computer  that describes what it does not how it does it.
  - **Computer Organization -** the hardware used to implement(==🟢**həyata keçirmək**==) the instruction set.Registers, adders, pipelines, cache, shift registers, floating point processor,etc.
  - **Microarchitecture -** How the hardware is implemented on the chip.Layers, masks, buses connections between the various hardware elements.
  - **Machine code -**  this what  is run on the CPU. It is the 1 and 0 that are translated from your C ++ Python and Java
  - **Assembly language -** is the human readable version of the machine code.Example instructions are: ADD,LDA,STA,TRX etc
  - **Reduced Instruction Set Computer (RISC) and Complex Instruction Set Computer (CISC) -** The RISC developers worked to have a smaller instruction set so that the instructions could run faster.This course willl mostly deal with RISC and mpore specifically with the ARM. CISC worked on having more instructions and adressing modes. Examples of the CISC are the Intel Processors line like yhe ICore Processors.

	The lines between  the two have blurred modern times in that both sides have used technology from the other.