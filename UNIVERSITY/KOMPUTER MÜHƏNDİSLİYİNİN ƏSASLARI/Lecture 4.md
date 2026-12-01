# [[LECTURES|BACK]]
#comp_eng 
## Computer system 
1. Hardware 
2. Software
3. Liveware (user)
## Hardaware
1. Input devices 
2. Output devices
3. Processing devices
4. Storage devices
5. Communication devices (Networking devices)

**A motherboard** is the main printed circuit board (PCB) of a
computer. It connects the computer's major components and
allows them to communicate with one another.
Think of the motherboard as the main road network of a city:
the **CPU, RAM, storage devices, and other components are like different buildings, and the motherboard provides the connections between them**.
1. ***CPU socket***
   Holds the processor, which executes instructions and performs calculations.
2. ***RAM slots***
   Hold memory modules that temporarily store data and instructions currently in use
3. ***Expansion slots***
   Allow components such as graphics cards and network cards to be installed.
4. ***Storage connectors***
   Connect storage devices, such as SATA SSDs, hard drives, and M.2 SSDs.
5. ***Input/output ports***
   Connect external devices such as keyboards, mice, monitors, USB drives, and network cables.
6. ***CMOS battery***
   Helps maintain the real-time clock and certain firmware settings when the computer is powered off.
 **WHOLE MOTHER BOARD EXAMPLES**
 
 ![[Pasted image 20261102224546.png]]
 ![[Pasted image 20261102224612.png]]![[Pasted image 20261102224635.png]]![[Pasted image 20261102224655.png]]


1. **CPU** - The processor
    CPU executes instructions.
    Instruction:
    2+3
     ↓
    FETCH
     ↓
    DECODE
    "Addition operation"
     ↓
    EXECUTE
    2+3=5
2. **RAM**
	   Why doesn't the computer simply use SSD for everything?
	RAM = temporary working space
	RAM = where the computer puts what it is currently working on.
	When you turn the computer off, what happens to RAM? → **Its contents** **disappear.**
	**What is modern RAM?**
	Most modern computers use **DRAM (Dynamic RAM)**, particularly **DDR**
	**SDRAM.**
	Current generations include:
	- **DDR4** — still widely used
	- **DDR5** — newer generation, increasingly common
	- **LPDDR4/LPDDR5** — optimized for laptops and mobile devices
	
	SSD
	↓
	Chrome program/data
	↓
	RAM
	↓
	CPU works with it
	
	CPU
	│
	├── Registers← fastest, tiny
	├── L1 Cache← very fast
	├── L2 Cache
	├── L3 Cache
	│
	↓
	RAM     ← main working memory
	│
	↓
	SSD       ← long-term storage
	
	**A RAM module contains multiple DRAM chips, and the memory controller—
	now commonly integrated into the CPU—controls communication with the
	RAM.** 
3. **Storage**
    **SSD/HDD** : Long-term data storage 
    **RAM** is your desk.SSD is kinda your cupboard. 
    **SSD** = where your programs and files live. 
    ***Do today's computer have HDD?*** 
    **Laptops:** Most new laptops use SSD, especially NVMe SSD. HDDs are now uncommon in thin/light laptops. 
    **Desktop PCs:** Can use either SSD or HDD. Many desktops use an SSD for the operating system/programs + HDD for large-capacity storage.

**Essential/major elements of Motherboard**
1. CPU socket
2. DIMM slots — RAM
3. PCIe slots (Peripheral Component Interconnect Express)
4. M.2 slots — commonly NVMe SSD
   Chipset/PCH (Platform Controller Hub)
5. VRM / power delivery6. 
6. BIOS/UEFI flash chip
7. CMOS/RTC battery
8. 24-pin ATX power connector
9. CPU power connector
10. SATA connectors
11. USB headers
12. Audio circuitry
13. Network controller
14. Rear I/O ports
15. Northbridge
16. Southbridge

**Northbridge is responsible for relatively high-speed communication such as:**

CPU
│
┌─────┴─────┐
│ Northbridge│
└─────┬─────┘
┌───┴───┐
RAM         GPU
│
Southbridge
│
┌──────┼────────┐
USB       SATA            Audio

**Modern computers changed this architecture in modern desktop architectures, the CPU commonly contains: 
- CPU cores
- memory controller
- cache
- often integrated graphics
- PCIe connectivity
The remaining chipset is commonly called:
**PCH — Platform Controller Hub**
CPU
┌────────┼─────────┐
│                     |                         |
│                     |                         | 
RAM            PCIe                    iGPU*
│ |
| |
| |
││
│└── GPU / NVMe
│
│
▼
PCH
│
┌────┼─────┬──────┐
USB     SATA     Audio      Network

5. **GPU**
Why does a gaming computer need a powerful GPU? Then connect it to:
graphics, video, 3D rendering, AI workloads.

Modern computing is heterogeneous: different processors can be optimized for
different types of tasks.

Modern computers motherboard consist of:

1. CPU
2. RAM → DDR RAM, SDR RAM
   DDR 4, DDR 5, LPDDR5


SSD
|
Chrome
|
RAM
|
CPU works with it

CPU
|
Registers
|
Cache
3. Storage SSD/HDD
4. GPU
5. PCH (Platform Controller Hub)