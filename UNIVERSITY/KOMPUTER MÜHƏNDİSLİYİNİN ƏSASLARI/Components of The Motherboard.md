# [[INTRODUCTION TO HARDWARE|BACK]] 
#comp_eng  
## The CPU

The CPU (central processing unit), which performs most of the calculations which enable a computer to function is commonly referred to as the **"brain"** of the computer. The CPU retrieves a program instruction from **random-access memory** (RAM), interprets and processes it and then sends back the result so that the relevant components can carry out the instructions.. The CPU is a **microprocessor**, which is fabricated on a **metal oxide–semiconductor** (MOS) **integrated circuit** (IC) chip. It is usually **cooled by a heat sink and fan**, or **water-cooling system**. Most newer CPUs include an on-die **graphics processing unit** (GPU). The clock speed of a CPU governs how fast it executes instructions and is measured in **GHz**; typical values lie between 1 GHz and 5 GHz. Many modern computers have the option to overclock the CPU which enhances performance at the expense of greater thermal output and thus a need for improved cooling. (Details on clocks are provided later in this module) 

## The Chipset 

The chipset, which **includes the north bridge, mediates communication between the CPU and the other components of the system, including main memory**; **as well as south bridge, which is connected to the north bridge, and supports auxiliary interfaces and buses; and, finally, a Super I/O chip, connected through the south bridge, which supports the slowest and most legacy components like serial ports, hardware monitoring and fan control**.

## Random-accsess memory (RAM) 
Random-access memory (RAM) **stores the code and data that are being actively accessed by the CPU**. For example, when a web browser is opened on the computer it takes up memory; this is stored in the RAM until the web browser is closed. It is typically a type of **dynamic RAM (DRAM)**, **such as synchronous DRAM (SDRAM)**, where MOS memory chips store data on memory cells **consisting of MOSFETs and MOS capacitors**. RAM usually comes on **dual in-line memory modules (DIMMs)** in the sizes of **2GB, 4GB, and 8GB, but can be much larger.** The latest memory components are referred to as **Double Data Rate (DDR)** gneration 2, 3, 4, 5 etc or more commonly as DDR2, DDR3, DDR4, DDR5, etc.

## Read-only memory (ROM)
Read-only memory (ROM), which **stores the BIOS that runs when the computer is powered on or otherwise begins execution, a process known as Bootstrapping, or "booting" or "booting up"**. The ROM is typically a nonvolatile BIOS memory chip, which stores data on floating-gate MOSFET memory cells.

- The BIOS (Basic Input Output System) includes boot firmware and power management firmware. Newer motherboards use Unified Extensible Firmware Interface (UEFI) instead of BIOS.
![[Pasted image 20261031171955.png]]
## The Buses
Buses connect the CPU to various internal components and to expand cards for graphics and sound.
![[Pasted image 20261031172038.png]]

## The CMOS
![[Pasted image 20261031172210.png]]
The CMOS (complementary MOS) battery, which powers the CMOS memory for date and time in the BIOS chip. This battery is generally a watch battery.

## The video care/graphics card
The video card (also known as the graphics card) processes computer graphics. More powerful graphics cards are better suited to handle strenuous tasks, such as playing intensive video games or running computer graphics software. A video card contains a graphics processing unit (GPU) and video memory (typically a type of SDRAM), both fabricated on MOS integrated circuit (MOS IC) chips.
![[Pasted image 20261031173604.png|574]]

## The Power MOSFETs
![[Pasted image 20261031175358.png]]
Power MOSFETs make up the voltage regulator module (VRM), which controls how much voltage other hardware components receive.

## Additional components
- **Expansion cards**: An expansion card in computing is a printed circuit board that can be inserted intoan expansion slot of a computer motherboard or backplane to add functionality to a computer system via the expansion bus. Expansion cards can be used to obtain or expand on features not offered by the motherboard.
- **Storage devices**: A storage device is any computing hardware and digital media that is used for storing, porting, and extracting data files and objects. It can hold and store information both temporarily and permanently and can be internal or external to a computer, server, or any similar computing device. Data storage is a core function and fundamental component of computers.
- **Fixed media:** Data is stored by a computer using a variety of media. Hard disk drives (HDDs) are found in virtually all older computers, due to their high capacity and low cost, but solid-state drives (SSDs) are faster and more power- efficient, although currently more expensive than hard drives in terms of dollar per gigabyte, so are often found in personal computers built post- 2007. SSDs use flash memory, which stores data on MOS memory chips consisting of floating-gate MOSFET memory cells. Some systems may use a disk array controller for greater performance or reliability.
- **Removable media:** To transfer data between computers, an external flash memory device (such as a memory card or USB flash drive) oroptical disc (such as a CD ROM, DVD-ROM, or BD-ROM) may be used. Their usefulness depends on being readable by other systems; the majority of machines have an optical disk drive (ODD), and virtually all have at least one Universal Serial Bus (USB) port.
- **Input and output peripherals:** Input and output devices are typically housed externally to the main computer chassis. The following are either standard or very common to many computer systems.
- **Input device:** Input devices allow the user to enter information into the system, or control its operation. Most personal computers have a mouse and keyboard, but laptop systems typically use a touchpad instead of a mouse. Other input devices include webcams, microphones, joysticks, and image scanners.
- **Output device:** Output devices are designed around the senses of human beings. For example, monitors display text that can be read, speakers produce sound that can be heard. Such devices also could include printers or a Braille embosser.
- **One more term - *Bus.*** The definition of a Bus can get very complicated but for this course just consider a bus to be a common connection point or to make it simpler a Bus is a collection of wires.

The following figure provides an overall block diagram of how these various components of the computer are connected together.
![[Pasted image 20261102163624.png]]