# FPGA中内存接口

[https://www.xilinx.com/support/documents/ip_documentation/mig_7series/v4_1/ug586_7Series_MIS.pdf](https://www.xilinx.com/support/documents/ip_documentation/mig_7series/v4_1/ug586_7Series_MIS.pdf)

# Example：66

**memc_ui_top**是**基于标准UI的内存接口**(**ui_top+MC+PHY**),是FPGA访问内存的接口;

user_design_top包含memc_ui_top来包装复杂的内存访问、iodelayctrl来协调FPGA时序、infrastructure是提供时钟的架构;

traffic generator是FPGA**访问内存命令**的生成器；

> **[图片提取文字 (image.png)]:**
> ## Simulating the Example Design (for Designs with the Standard User Interface)
> 
> The MIG tool provides a synthesizable test bench to generate various traffic data patterns to the Memory Controller (MC). This test bench consists of a memc\_ui\_top wrapper, a traffic\_generator that generates traffic patterns through the user interface to a ui\_top core, and an infrastructure core that provides clock resources to the memc\_ui\_top core. A block diagram of the example design test bench is shown in Figure 1-39.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image.png)

> **[图片提取文字 (image.png)]:**
> ddr2\_sim\_tb\_top or ddr3\_sim\_tb\_top **Example Design** user\_design\_top Wrapper user\_design\_top iodelayctrl infrastructure memc\_ui\_top mem\_Intfc ui\_top MC app\_addr cmd app\_cmd accept app\_en use\_addr app\_rdy app\_hi\_pri bank\_mach\_next traffic\_gen\_top DDR2/DDR3 data\_buf\_addr SDRAM app\_wdf\_data phy\_top wr\_data\_en app\_wdf\_end Parameter: wr\_data\_addr app\_wdf\_mask BEGIN\_ADDR wr\_data\_en app\_wdf\_wren END\_ADDR wr\_data\_be app\_wdf\_rdy nCK\_PER\_CLK rd\_data\_en app\_rd\_data\_end app\_rd\_data\_valid rd\_data app\_rd\_data error
> 
> UG586\_c1\_41\_120311
> 
> Figure 1-39: Synthesizable Example Design Block Diagram
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%201.png)

**memc_ui_top_axi**是**基于AXI的内存接口**(**AXI+MC+PHY**),是FPGA访问内存的接口;

traffic generator也通过**AXI**和内存接口的AXI通信；

> **[图片提取文字 (image.png)]:**
> ## Simulating the Example Design (for Designs with the AXI4 Interface)
> 
> The MIG tool provides a synthesizable AXI4 test bench to generate various traffic patterns to the Memory Controller. This test bench consists of an instance of user design (Memory Controller) with AXI4 interface, a traffic\_generator (axi4\_tg) that generates traffic patterns through the AXI4 interface of the controller as shown in Figure 1-41. The infrastructure block inside the user design provides clock resources to both the controller and the traffic generator. Figure 1-41 shows a block diagram of the example design test bench. The details of the clocks in Figure 1-41 are provided in Clocking Architecture, page 119.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%202.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-41: Synthesizable Example Design Block for AXI4 Interface
> 
> Figure 1-42 shows the simple write transaction being performed on the AXI4 interface. This transaction consists of a command phase, a data phase, and a response phase. This follows the standard AXI4 protocol.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%203.png)

# 内存接口Core：90

**native inter>user inter>axi inter**是**层层封装**的接口，提供简单易用、processor的AXI访问、ECC控制、独立读写通道等**特性**；

native inter是内存控制器提供访问DDR的接口；

user inter是user inter block将native inter包装后提供的接口；

axi slave inter是将AXI请求映射到user inter的接口；

> **[图片提取文字 (image.png)]:**
> ## **AXI4 Slave Interface Block**
> 
> The AXI4 slave interface block maps AXI4 transactions to the UI interface to provide an industry-standard bus protocol interface to the Memory Controller. The AXI4 slave interface is optional in designs provided through the MIG tool. The RTL is consistent between both tools. For details on the AXI4 signaling protocol, see the ARM AMBA specifications [Ref 4].
> 
> The overall design is composed of separate blocks to handle each AXI channel, which allows for independent read and write transactions. Read and write commands to the UI rely on a simple round-robin arbiter to handle simultaneous requests. The address read/address write modules are responsible for chopping the AXI4 burst/wrap requests into smaller memory size burst lengths of either four or eight, and also conveying the smaller burst lengths to the read/write data modules so they can interact with the user interface.
> 
> If ECC is enabled, all write commands with any of the mask bits enabled are issued as read-modify-write operation.
> 
> If ECC is enabled, all write commands with none of the mask bits enabled are issued as write operation.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%204.png)

> **[图片提取文字 (image.png)]:**
> ## **User Interface Block**
> 
> The UI block presents the UI to a user design. It provides a simple alternative to the native interface. The UI block:
> 
> - Buffers read and write data
> - Reorders read return data to match the request order
> - Presents a flat address space and translates it to the addressing required by the SDRAM
> 
> ## **Native Interface**
> 
> The native interface connects to an FPGA user design to allow access to an external memory device.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%205.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> 1. System clock (sys\_clk\_p and sys\_clk\_n/sys\_clk\_i), Reference clock (clk\_ref\_p and clk\_ref\_n/clk\_ref\_i), and system reset (sys\_rst\_n) port connections are not shown in block diagram.
> 
> Figure 1-51: 7 Series FPGAs Memory Interface Solution
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%206.png)

> **[图片提取文字 (image.png)]:**
> # **User FPGA Logic**
> 
> The user FPGA logic block shown in Figure 1-51 is any FPGA design that requires to be connected to an external DDR2 or DDR3 SDRAM. The user FPGA logic connects to the Memory Controller through the user interface. An example user FPGA logic is provided with the core.
> 
> # **AXI4 Slave Interface Block**
> 
> The AXI4 slave interface maps AXI4 transactions to the UI to provide an industry-standard bus protocol interface to the Memory Controller.
> 
> # User Interface Block and User Interface
> 
> The UI block presents the UI to the user FPGA logic block. It provides a simple alternative to the native interface by presenting a flat address space and buffering read and write data.
> 
> ## Memory Controller and Native Interface
> 
> The front end of the Memory Controller (MC) presents the native interface to the UI block. The native interface allows the user design to submit memory read and write requests and provides the mechanism to move data from the user design to the external memory device, and vice versa. The backend of the Memory Controller connects to the physical interface and handles all the interface requirements to that module. The Memory Controller also provides a reordering option that reorders received requests to optimize data throughput and latency.
> 
> # PHY and the Physical Interface
> 
> The front end of the PHY connects to the Memory Controller. The backend of the PHY connects to the external memory device. The PHY handles all memory device signal sequencing and timing.
> 
> ### **IDELAYCTRL**
> 
> An IDELAYCTRL is required in any bank that uses IDELAYs. IDELAYs are associated with the data group (DQ). Any bank/clock region that uses these signals require an IDELAYCTRL.
> 
> The MIG tool instantiates one IDELAYCTRL and then uses the IODELAY\_GROUP attribute (see the iodelay\_ctrl.v module). Based on this attribute, the Vivado Design Suite properly replicates IDELAYCTRLs as needed within the design.
> 
> The IDELAYCTRL reference frequency is set by the MIG tool to either 200 MHz, 300 MHz, or 400 MHz depending on memory interface frequency and speed grade of the FPGA. Based on the IODELAY\_GROUP attribute that is set, the Vivado Design Suite replicates the IDELAYCTRLs for each region where the IDELAY blocks exist.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%207.png)

# FPGA时钟架构

时钟网络传递时钟信号；

> **[图片提取文字 (image.png)]:**
> ## **Clocking Architecture**
> 
> The PHY design requires that a PLL module be used to generate various clocks, and both global and local clock networks are used to distribute the clock throughout the design. The PHY also requires one MMCM in the same bank as the PLL. This MMCM compensates for the insertion delay of the BUFG to the PHY.
> 
> The clock generation and distribution circuitry and networks drive blocks within the PHY that can be divided roughly into four separate, general functions:
> 
> - Internal (FPGA) logic
> - Write path (output) I/O logic
> - Read path (input) and delay I/O logic
> - IDELAY reference clock
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%208.png)

当DDR时钟CK超过667M时，**参考时钟频率**要求300/400M，否则只需要200M，该时钟**由MIG负责**生成MMCM来提供；

一些相位**phaser**的要求；

> **[图片提取文字 (image.png)]:**
> For DDR3 designs, one MMCM is required for IDELAY reference clock generation. If the design frequency is > 667 MHz, then IDELAY reference clock is either 300 MHz or 400 MHz (depending on FPGA speed grade). MIG instantiates one MMCM for 300 MHz and 400 MHz clock generation.
> 
> One MMCM and one PLL are required for the PHY. The PLL is used to generate the clocks for most of the internal logic, the frequency reference clocks to the phasers, and a synchronization pulse required for keeping PHY control blocks synchronized in multi-I/O bank implementations.
> 
> For DDR3 SDRAM clock frequencies between 400 MHz and 933 MHz, both the phaser frequency reference clocks have the same frequency as the memory clock frequency. For DDR2 or DDR3 SDRAM clock frequencies below 400 MHz, one of the phaser frequency reference clocks runs at the same frequency as the memory clock and the second frequency reference clock must be either 2x or 4x the memory clock frequency such that it meets the range requirement of 400 MHz to 933 MHz. The two phaser frequency reference clocks must be generated by the same PLL so they are in phase with each other. The block diagram of the clocking architecture is shown in Figure 1-52. The phase of freq\_refclk varies based on frequency of operation and banks selected for memory interface pins.
> 
> - When HP banks are selected for memory interface pins in GUI and the memory frequencies ≥ 400 MHz, the phase is 337.5°.
> - When HP banks are selected for memory interface pins in GUI and the memory frequencies are between 200–400 MHz (excluding 400 MHz), the phase is 315°.
> - For Low Voltage devices when HP banks are selected for memory interface pins in GUI and the memory frequencies ≥ 400 MHz, the phase is 337.5°.
> - For Low Voltage devices when HP banks are selected for memory interface pins in GUI and the memory frequencies are between 200–400 MHz (excluding 400 MHz), the phase is 0°.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%209.png)

> **[图片提取文字 (image.png)]:**
> - When HR banks are selected for memory interface pins in GUI and the memory frequencies ≥ 400 MHz, the phase is 337.5°.
> - When HR banks are selected for memory interface pins in GUI and the memory frequencies are between 200–400 MHz (excluding 400 MHz), the phase is 0°.
> 
> input frequency to be equal to the memory clock frequency. This 1:1 ratio is not required. The PLL input divider (D) can be any value listed in the 7 Series FPGAs Clocking Resources User Guide (UG472) [Ref 10] as long as the PLLE2 operating conditions are met and the other constraints listed here are observed. The PLL multiply (M) value must be between 1 and 16 inclusive. The PLL output divider (O) for the memory clock must be 2 for 800 Mb/s and above, and 4 for 400 to 800 Mb/s. The PLL VCO frequency range must be kept in the range specified in the silicon data sheet. The sync\_pulse must be 1/16 of the mem\_refclk frequency and must have a duty cycle of 1/16 or 6.25%. For information on physical placement of the PLL and the System Clock CCIO input, see Design Guidelines, page 192.
> 
> The default setting for the PLL multiply (M) and divide (D) values is for the system clock
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2010.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-52: Clocking Architecture
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2011.png)

**IO内侧**逻辑（MC侧）的时钟频率是DDR时钟的1/2或1/4，由全局时钟资源提供，比例由MIG的控制器决定；

接口时钟是**内存接口PHY**提供给DDR的时钟CK，**内存控制器MC**和内存接口交互的时钟PHY_clk；

> **[图片提取文字 (image.png)]:**
> ## Internal (FPGA) Logic Clock
> 
> clock.
> 
> ![](_page_0_Picture_5.jpeg)
> 
> The internal FPGA logic is clocked by a global clocking resource at a half or quarter
> 
> selected in the MIG tool. This PLL also outputs the high-speed DDR2 or DDR3 memory
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2012.png)

> **[图片提取文字 (image.png)]:**
> PHY to Controler CLock Ratio: 2:1或者4:1; 4:1:接口时钟频率为400MHZ,那么读写的数据到用户逻辑测,工作时钟就是100MHZ. ui数据接口位宽:同时这个比例会影响到ui接口的数据位宽; 2:1时,ui位宽是物理层位宽的4倍,4:1时,ui位宽是物理层位宽的8倍。 从时钟频率和数据匹配的角度也能得出这个计算关系是正确的。
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2013.png)

**写DDR路径** IO时钟

> **[图片提取文字 (image.png)]:**
> ## Write Path (Output) I/O Logic Clock
> 
> PHASER\_OUT provides synchronized clocks for each byte group to the OUT\_FIFOs and to the OSERDES/ODDR. The PHASER\_OUT generates a byte clock (OCLK), a divided byte clock (OCLKDIV), and a delayed byte clock (OCLK\_DELAYED) for its associated byte group. These clocks are generated directly from the Frequency Reference clock and are in phase with each other. The byte clock is the same frequency as the Frequency Reference clock and the divided byte clock is half the frequency of the Frequency Reference clock. OCLK\_DELAYED is used to clock the DQS ODDR to achieve the required 90° phase offset between the write DQS and its associated DQ bits. The PHASER\_OUT also drives the signaling required to generate DQS during writes, the DQS and DQ 3-state associated with the data byte group, and the Read Enable for the OUT\_FIFO of the byte group. The clocking details of the address/control and the write paths using PHASER\_OUT are shown in Figure 1-58 and Figure 1-60.
> 
> The output path comprising both data and controls is clocked by PHASER\_OUT. The
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2014.png)

**读DDR路径** IO时钟

> **[图片提取文字 (image.png)]:**
> ## Read Path (Input) I/O Logic Clock
> 
> PHASER IN is shown in Figure 1-60.
> 
> The input read datapath is clocked by the PHASER\_IN block. The PHASER\_IN block provides synchronized clocks for each byte group to the IN\_FIFOs and to the IDDR/ISERDES. The PHASER\_IN block receives the DQS signal for the associated byte group and generates two delayed clocks for DDR2 or DDR3 SDRAM data captures: read byte clock (ICLK) and read divided byte clock (ICLKDIV). ICLK is the delayed version of the frequency reference clock that is phase-aligned with its associated DQS. ICLKDIV is used to capture data into the first rank of flip-flops in the ISERDES. ICLKDIV is aligned to ICLK and is the parallel transfer clock for the last rank of flip-flops in the ISERDES. ICLKDIV is also used as the write clock for the IN\_FIFO associated with the byte group. The PHASER\_IN block also drives the write enable (WrEnable) for the IN\_FIFO of the byte group. The clocking details of the read path using
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2015.png)

IDELAY**参考时钟**：PLL提供200M给MIG，MIG自动生成MMCM倍频出IDELAY所需的时钟；

> **[图片提取文字 (image.png)]:**
> ## IDELAY Reference Clock
> 
> You need to always supply a 200 MHz ref\_clk and then MIG creates the appropriate IDELAYCTRL frequency with an additional MMCM. The IDELAYCTRL module continuously calibrates the IDELAY elements in the I/O region to account for varying environmental conditions. The IP core assumes an external clock signal is driving the IDELAYCTRL module.
> 
> If a PLL clock drives the IDELAYCTRL input clock, the PLL lock signal needs to be incorporated in the rst\_tmp\_idelay signal inside the IODELAY\_CTRL.v module. This ensures that the clock is stable before being used.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2016.png)

# 内存控制器

> **[图片提取文字 (image.png)]:**
> ## **Memory Controller**
> 
> In the core default configuration, the Memory Controller (MC) resides between the UI block
> 
> and the physical layer. This is depicted in Figure 1-53.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2017.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-53: Memory Controller
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2018.png)

> **[图片提取文字 (image.png)]:**
> The Memory Controller is the primary logic block of the memory interface. The Memory Controller receives requests from the UI and stores them in a logical queue. Requests are optionally reordered to optimize system throughput and latency.
> 
> The Memory Controller block is organized as four main pieces:
> 
> - A configurable number of "bank machines"
> - A configurable number of "rank machines"
> - A column machine
> - An arbitration block
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2019.png)

。。。

# PHY

> **[图片提取文字 (image.png)]:**
> ## PHY
> 
> The PHY provides a physical interface to an external DDR2 or DDR3 SDRAM. The PHY generates the signal timing and sequencing required to interface to the memory device. It contains the clock-, address-, and control-generation logic, write and read datapaths, and state logic for initializing the SDRAM after power-up. In addition, the PHY contains calibration logic to perform timing training of the read and write datapaths to account for system static and dynamic delays.
> 
> The PHY is provided as a single HDL codebase for DDR2 and DDR3 SDRAMs. The MIG tool customizes the SDRAM type and numerous other design-specific parameters through top-level HDL parameters and constraints contained in a XDC file.
> 
> ## **Overall PHY Architecture**
> 
> The 7 series FPGA PHY is composed of dedicated blocks and soft calibration logic. The dedicated blocks are structured adjacent to one another with back-to-back interconnects to minimize the clock and datapath routing necessary to build high-performance physical layers. Dedicated clock structures within an I/O bank referred to as byte group clocks help minimize the number of loads driven by the byte group clock drivers. Byte group clocks are driven by phaser blocks. The phaser blocks (PHASER\_IN and PHASER\_OUT) are multi-stage programmable delay line loops that can dynamically track DQS signal variation and provide precision phase adjustment.
> 
> Each 7 series FPGA I/O bank has dedicated blocks comprising a PHY control block, four PHASER\_IN and PHASER\_OUT blocks, four IN/OUT\_FIFOs, IOLOGIC (ISERDES, OSERDES, ODDR, IDELAY), and IOBs. Four byte groups exist in an I/O bank, and each byte group contains the PHASER\_IN and PHASER\_OUT, IN\_FIFO and OUT\_FIFO, and twelve IOLOGIC and IOB blocks. Ten of the twelve IOIs in a byte group are used for DQ and DM bits, and the other two IOIs are used to implement differential DQS signals.
> 
> Figure 1-55 shows the dedicated blocks available in a single I/O bank. A single PHY control block communicates with all four PHASER\_IN and PHASER\_OUT blocks within the I/O bank.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2020.png)

内存控制器和PHY交互的时钟**PHY_clk**比DDR时钟频率**CK**慢，频率比是1/2或1/4，因为PHY控制逻辑dedicated；

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-55: Single Bank DDR2/DDR3 PHY Block Diagram
> 
> The Memory Controller and calibration logic communicate with this dedicated PHY in the slow frequency clock domain, which is either a divided by 4 or divided by 2 version of the DDR2 or DDR3 memory clock. A block diagram of the PHY design is shown in Figure 1-56.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2021.png)

PHY Block

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2022.png)

内存初始化和校验过程

> **[图片提取文字 (image.png)]:**
> ## Memory Initialization and Calibration Sequence
> 
> calibration.
> 
> initialization is finished, and the controller can begin issuing commands to the memory.
> 
> Figure 1-57 shows the overall flow of memory initialization and the different stages of
> 
> After deassertion of system reset, the PHY performs the required power-on initialization
> 
> the write and read datapaths. After calibration is complete, the PHY indicates that
> 
> sequence for the memory. This is followed by several stages of timing calibration for both
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2023.png)

> **[图片提取文字 (image.png)]:**
> The calibration stages in Figure 1-57 correspond to these sections:
> 
> - Memory Initialization, page 144
> - PHASER\_IN Phase Lock, page 145
> - PHASER\_IN DQSFOUND Calibration, page 145
> - Write Leveling, page 146
> - Multi-Purpose Register Read Leveling, page 149
> - OCLKDELAYED Calibration, page 150
> - Write Calibration, page 152
> - Read Leveling, page 154
> - PRBS Read Leveling, page 157
> - Dynamic Calibration and Periodic Read Behavior, page 157
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2024.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-57: PHY Overall Initialization and Calibration Sequence
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2025.png)

IO体系结构

PHY控制块

> **[图片提取文字 (image.png)]:**
> ## I/O Architecture
> 
> Each 7 series FPGA I/O bank has dedicated blocks comprising a PHY control block, four PHASER\_IN and PHASER\_OUT blocks, four IN/OUT\_FIFOs, ISERDES, OSERDES, ODDR, IDELAY, and IOBs. A single PHY control block communicates with all four PHASER\_IN and PHASER\_OUT blocks within the I/O bank.
> 
> ## **PHY Control Block**
> 
> The PHY control block is the central control block that manages the flow of data and control information between the FPGA logic and the dedicated PHY. This includes control over the flow of address, command, and data between the IN/OUT\_FIFOs and ISERDES/OSERDES, and control of the PHASER\_IN and PHASER\_OUT blocks. The PHY control block receives control words from the calibration logic or the Memory Controller at the slow frequency (1/4 the frequency of the DDR2 or DDR3 SDRAM clock) PHY\_Clk rate and processes the control words at the DDR2 or DDR3 SDRAM clock rate (CK frequency).
> 
> The calibration logic or the Memory Controller initiates a DDR2 or DDR3 SDRAM command sequence by writing address, command, and data (for write commands) into the IN/OUT\_FIFOs and simultaneously or subsequently writes the PHY control word to the PHY control block. The PHY control word defines a set of actions that the PHY control block does to initiate the execution of a DDR2 or DDR3 SDRAM command.
> 
> The PHY control block provides the control interfaces to the byte group blocks within its I/O bank. When multi-I/O bank implementations are required, each PHY control block within a given I/O bank controls the byte group elements in that bank. This requires that the PHY control blocks stay in phase with their adjacent PHY control blocks. The center PHY control block is configured to be the master controller for a three I/O bank implementation. For two bank implementations, either PHY control block can be designated the master.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2026.png)

PHY控制接口

> **[图片提取文字 (image.png)]:**
> The PHY control interface is used by the calibration logic or the Memory Controller to write PHY control words to the PHY. The signals in this interface are synchronous to the PHY\_Clk and are listed in Table 1-57. This is a basic FIFO style interface. Control words are written into the control word FIFO on the rising edge of PHY\_Clk when PHY\_Ctl\_WrEn is High and PHY\_Ctl\_Full is Low. For multi-I/O bank PHYs, the same control word must be written into each PHY control block for proper operation.
> 
> Table 1-57: PHY Control Interface
> 
> | Signal             | Direction | Description                                                                                                                                                                                               |
> |--------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
> | PHY_Clk            | Input     | This is the PHY interface clock for the control word FIFO. PHY control word signals are captured on the rising edge of this clock.                                                                        |
> | PHY_Ctl_Wr_N       | Input     | This active-Low signal is the write enable signal for the control word FIFO. A control word is written into the control word FIFO on the rising edge of PHY_Clk, when this signal is active.              |
> | PHY_Ctl_Wd[31:0]   | Input     | This is the PHY control word described in Table 1-58.                                                                                                                                                     |
> | PHY_Ctl_Full       | Output    | This active-High output is the full flag for the control word FIFO. It indicates that the FIFO cannot accept anymore control words and blocks writes to the control word FIFO.                            |
> | PHY_Ctl_AlmostFull | Output    | This active-High output is the almost full flag for the control word FIFO. It indicates that the FIFO can accept no more than one additional control word as long as the PHY_Ctl_Full signal is inactive. |
> | PHY_Ctl_Ready      | Output    | This active-High output becomes set when the PHY control block is ready to start receiving commands.                                                                                                      |
> 
> The PHY control word is broken down into several fields, as shown in Table 1-58.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2027.png)

PHY控制字

> **[图片提取文字 (image.png)]:**
> Table 1-58: PHY Control Word
> 
> | 3   | 3 | 2<br>9         | 2 8 | 2<br>7 | 2<br>6      | 2<br>5 | 2 4 | 2 3 | 2 2 | 2<br>1      | 2 0 | 1<br>9 | 1<br>8 | 1<br>7 | 1<br>6       | 1<br>5 | 1<br>4       | 1 3 | 1 2 | 1<br>1  | 1 0 | 9 | 8 | 7              | 6 | 5 | 4 | 3       | 2 | 1 | 0 |
> |-----|---|----------------|-----|--------|-------------|--------|-----|-----|-----|-------------|-----|--------|--------|--------|--------------|--------|--------------|-----|-----|---------|-----|---|---|----------------|---|---|---|---------|---|---|---|
> | A o |   | Event<br>Delay |     |        | CAS<br>Slot |        | Se  | Seq |     | Data Offset |     |        |        |        | Reser<br>ved |        | Low<br>Index |     |     | Aux_Out |     |   |   | Control Offset |   |   |   | PHY Cmd |   |   |   |
> 
> - **PHY Command** This field defines the actions undertaken by the PHY control block to manage command and data flow through the dedicated PHY. The PHY commands are:
>   - Write (Wr 0x01) This command instructs the PHY control block to read the address, command, and data OUT\_FIFOs and transfer the data read from those FIFOs to their associated IOIs.
>   - **Read (Rd 0x03)** This command instructs the PHY control block to read the address, command OUT\_FIFOs, and transfer the data read from those FIFOs to their associated IOIs. In addition, data read from the memory is transferred after its arrival from the data IOIs to the Data IN\_FIFO.
>   - Non-Data (ND 0x04) This command instructs the PHY control block to read the address and command OUT\_FIFOs and transfer the data read from those FIFOs to their associated IOIs.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2028.png)

> **[图片提取文字 (image.png)]:**
> - Event Delay The dedicated PHY has internal counters that require this field to specify the delay values loaded into these counters. The event delay is in units of DDR2 or DDR3 SDRAM clock cycles. The MIG IP core does not use these internal counters; therefore, this field should be all zeros.
> - Activate Precharge The dedicated PHY has internal counters that require this field to specify the type of DDR2 or DDR3 command related to the event delay counter. Valid values are:
>   - 00: No action
>   - 01: Activate
>   - 10: Precharge
>   - 11: Precharge/Activate
> 
> The MIG IP core does not use these internal counters; therefore, this field should be all zeros.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2029.png)

> **[图片提取文字 (image.png)]:**
> - **Control Offset** This field is used to control when the address and command IN/OUT\_FIFOs are read and transferred to the IOIs. The control offset is in units of the DDR2 or DDR3 SDRAM clock cycle.
> - **Auxiliary Output** This field is used to control when the auxiliary output signals (Aux\_Output[3:0]) are used. Auxiliary outputs can be configured to activate during read and write commands. The timing offset and duration are controlled by the attributes described in Table 1-59, page 138. These outputs are not used by the DDR2 and DDR3 interfaces generated by the MIG tool; they are set to 0.
> - Low Index (Bank) The dedicated PHY has internal counters that require this field to specify which of the eight DDR2 or DDR3 SDRAM banks to use for the data command. The MIG IP core does not use these internal counters; therefore, this field should be all zeros.
> - Reserved This field must always be set to 2'b00.
> - **Data Offset** This field is used to control when the data IN/OUT\_FIFOs are read or written based on the PHY command. The data offset is in units of the DDR2 or DDR3 SDRAM clock cycle.
> - **Seq** This field contains a sequence number used in combination with the Sync\_In control signal from the PLL to keep two or more PHY control blocks executing the commands read from their respective control queues in sync. Commands with a given seq value must be executed by the command parser within the PHY control block during the specific phase indicated by the Seq field.
> - CAS Slot The slot number being used by the Memory Controller for write/read (CAS) commands.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2030.png)

PHY控制块行为

> **[图片提取文字 (image.png)]:**
> The PHY control block has several counters that are not enabled because the synchronous mode is used where PHY\_Clk is either 1/4 or 1/2 the frequency of the DDR2 or DDR3 SDRAM clock frequency.
> 
> At every rising edge of PHY\_Clk, a PHY control word is sent to the PHY control block with information for four memory clock cycles worth of commands and a 2-bit Seq count value. The write enable to the control FIFO is always asserted and no operation (NOP) commands are issued between valid commands in the synchronous mode of operation. The Seq count must be increased with every command sequence of four. The Seq field is used to synchronize PHY control blocks across multiple I/O banks.
> 
> control word. The DDR2 SDRAM RESET\_N signal for RDIMM interfaces is directly controlled by the FPGA logic, not the PHY control word. The PHY control block, in conjunction with the PHASER\_OUT, generates the write DQS and the DQ/DQS 3-state control signals during read and write commands.
> 
> The PHY cmd field is set based on whether the sequence of four commands has either a
> 
> The DDR3 SDRAM RESET\_N signal is directly controlled by the FPGA logic, not the PHY
> 
> write, a read, or neither. The PHY cmd field is set to write if there is a write request in the command sequence. It is set to read if there is a read request in the command sequence, and it is set to non-data if there is neither a write nor a read request in the command sequence. A write and a read request cannot be issued within a sequence of four commands. The control offset field in the PHY control word defines when the OUT\_FIFOs is read out and transferred to the IOLOGIC. The data offset defines when the
> 
> data OUT\_FIFOs are read out with respect to the command OUT\_FIFOs being read. For read commands, the data offset is determined during calibration. The PHY control block assumes that valid data associated with a write command is already available in the DQ OUT\_FIFO when it is required to be read out.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2031.png)

## command path

A[11:0]是**地址**，A[15:12]、BA、WE、CAS、RAS等是**控制**，分别设置OSERDER（SDR的并转串），DDR驱动时钟CK由DDR_clk通过ODDR（SDR转DDR）生成；

> **[图片提取文字 (image.png)]:**
> ## **Command Path**
> 
> A command requested by the calibration logic or Memory Controller is sent out as a PHY control word to the PHY control block and a simultaneous input to the address/control/command OUT\_FIFOs. Each of the address/control/command signals must have values for four memory clock cycles because each PHY\_Clk cycle entails four memory clock cycles.
> 
> There are three types of commands:
> 
> - Write commands including write and write with auto precharge. The PHY command values in the PHY control word for both these write commands are the same ( $0 \times 01$ ). The difference is the address value input to the OUT\_FIFO. Address bit A10 is 1 for writes with auto precharge in the address OUT\_FIFOs.
> - Read commands including read and read with auto precharge. The PHY command values in the PHY control word for both these read commands are the same ( $0 \times 11$ ). The difference is the address value input to the OUT\_FIFO. Address bit A10 is 1 for reads with auto precharge in the address OUT\_FIFOs.
> - Non-Data commands including Mode Register Set, Refresh, Precharge, Precharge All Banks, Activate, No Operation, Deselect, ZQ Calibration Long, and ZQ Calibration Short. The PHY command values in the PHY control word for all these commands are the same (0x100). The RAS\_N, CAS\_N, WE\_N, bank address, and address values input to the OUT\_FIFOs associated with these commands differ.
> 
> Figure 1-58 shows the block diagram of the address/control/command path. The OSERDES is used in single data rate (SDR) mode because address/control/commands are SDR signals. A PHY control word is qualified with the PHY\_Ctl\_Wr\_N signal and an entry to the OUT\_FIFOs is qualified with the PHY\_Cmd\_WrEn signal. The FPGA logic need not issue NOP commands during long wait times between valid commands to the PHY control block because the default in the dedicated PHY for address/commands can be set to 0 or 1 as needed.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2032.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-58: Address/Command Path Block Diagram
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2033.png)

command时序

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-59: Address/Command Timing Diagram
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2034.png)

## data path

> **[图片提取文字 (image.png)]:**
> ## Datapath
> 
> completely implemented in dedicated logic with IN/OUT\_FIFOs interfacing the FPGA logic. The IN/OUT FIFOs provide datapath serialization/deserialization in addition to clock domain crossing, thereby allowing the FPGA logic to operate at low frequencies up to 1/4 the frequency of the DDR2 or DDR3 SDRAM clock. Figure 1-60 shows the block diagram of the datapath.
> 
> The datapath comprises the write and read datapaths. The datapath in the 7 series FPGA is
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2035.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-60: Datapath Block Diagram
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2036.png)

> **[图片提取文字 (image.png)]:**
> Each IN/OUT\_FIFO has a storage array of memory elements arranged as 10 groups eight bits wide and eight entries deep. During a write, the OUT FIFO receives eight bits of data for each DQ bit from the calibration logic or Memory Controller and writes the data into the storage array in the PHY Clk clock domain, which is 1/4 the frequency of the DDR2 or DDR3 SDRAM clock.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2037.png)

> **[图片提取文字 (image.png)]:**
> The OUT\_FIFO serializes from eight bits to four bits and outputs the 4-bit data to the OSERDES in the OCLKDIV domain that is half the frequency of the DDR2 or DDR3 SDRAM clock. The OSERDES further serializes the 4-bit data to a serial DDR data stream in the OCLK domain. The PHASER\_OUT clock output OCLK is used to clock DQ bits whereas the OCLK\_DELAYED output is used to clock DQS to achieve the 90° phase offset between DQS and its associated DQ bits during writes. During write leveling, both OCLK and OCLK\_DELAYED are shifted together to align DQS with CK at each DDR2 or DDR3 component. The IN\_FIFO shown in Figure 1-59 receives 4-bit data from each DQ bit ISERDES in a given byte group and writes them into the storage array. The IN\_FIFO is used to further describilize
> 
> byte group and writes them into the storage array. The IN\_FIFO is used to further deserialize the data by writing two of the 4-bit datagrams into each 8-bit memory element. This 8-bit parallel data is output in the PHY\_Clk clock domain which is 1/4 the frequency of the DDR2 or DDR3 SDRAM clock. Each read cycle from the IN\_FIFO contains all the byte data read during a burst length 8 memory read transaction. The data bus width input to the dedicated PHY is 8x that of the DDR2 or DDR3 SDRAM when running the FPGA logic at 1/4 the frequency of the DDR2 or DDR3 SDRAM clock.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2038.png)

读数据时序

> **[图片提取文字 (image.png)]:**
> Each byte group can be read out of the IN\_FIFO on different PHY\_Clk cycles due to fly-by routing and delay differences within each group. Therefore, the IN\_FIFO Not Empty flags for all the byte groups are ANDed together and used as the read enable for all data IN\_FIFOs. Figure 1-61 shows the read data capture timing diagram.
> 
> ![](_page_0_Figure_1.jpeg)
> 
> Figure 1-61: Read Data Capture Timing Diagram
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2039.png)

## MC到PHY

> **[图片提取文字 (image.png)]:**
> ## Memory Controller to PHY Interface
> 
> control block during calibration. After calibration is complete, the init\_calib\_complete signal is asserted and sent to the Memory Controller to indicate that normal operation can begin. To avoid latency increase, the Memory Controller must send commands in the format required by the dedicated PHY block. As a result, the address, command, control, and data buses are multiplexed before being sent to the PHY control block. These buses are driven by the calibration module during the memory initialization and calibration stages and by the Memory Controller during normal operation. Table 1-61 describes the Memory Controller to PHY interface signals. These signals are synchronous to the FPGA logic clock.
> 
> The calibration logic module constructs the PHY control word before sending it to the PHY
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2040.png)

# 内存接口Core提供的接口

内存接口Core中内存控制器直接提供native inter；

native inter经过user inter block封装出user inter；

user inter可被AXI slave inter block封装支持AXI传输；

> **[图片提取文字 (image.png)]:**
> ## Interfacing to the Core
> 
> The Memory Controller can be connected using either the AXI4 slave interface, the UI, or the native interface. The AXI4 slave interface provides an AXI4 memory-mapped compliant slave ideal for connecting to processor subsystems. The AXI4 slave interface converts its transactions to pass them over the UI. The UI resembles a simple FIFO interface and always returns the data in order. The native interface offers higher performance in some situations, but is more challenging to use.
> 
> The native interface contains no buffers and returns data as soon as possible, but the return data might be out of order. The application must reorder the received data internally if the native interface is used and reordering is enabled. The following sections describe timing protocols of each interface and how they should be controlled.
> 
> **Note:** For a multi-ported memory interface or an interface that is sending requests faster than the MIG can consume, putting a packet (store and forward) FIFO on the input side of the user logic side of the crossbar is necessary. This allows it to buffer the requests and grants bursts to come out as soon as it is ready.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2041.png)

## AXI&MC：163

提供AXI接口到user inter的映射

> **[图片提取文字 (image.png)]:**
> ## **AXI4 Slave Interface**
> 
> The AXI4 slave interface follows the AXI4 memory-mapped slave protocol specification as described in the ARM AMBA open specifications. See this specification [Ref 4] for the signaling details of the AXI4 slave interface.
> 
> ## **AXI Addressing**
> 
> The AXI address from the AXI master is a TRUE byte address. The AXI shim converts the address from the AXI master to the memory based on AXI SIZE and memory data width. The LSBs of the AXI byte address are masked to 0, depending on the data width of the memory array. If the memory array is 64 bits (8 bytes) wide, AXI address[2:0] are ignored and treated as 0. If the memory array is 16 bits (2 bytes) wide, AXI address[0] is ignored and treated as 0.
> 
> DDR3 DRAM is accessed in blocks of eight DRAM words for a burst length of 8. The UI data port is as wide as eight DRAM words for 4:1 PHY to Memory Controller (MC) clock ratio mode and four DRAM words for 2:1 PHY to MC clock ratio.
> 
> Table 1-62: AXI Byte Address Masking
> 
> | PHY to MC Clock<br>Ratio | UI Data Width | Memory Interface<br>Data Width | AXI Byte Address [7:0] (LSBs) Masking |
> |--------------------------|---------------|--------------------------------|---------------------------------------|
> | 4:1                      | 64            | 8                              | A[7:0]                                |
> |                          | 128           | 16                             | A[7:1], 1'b0                          |
> |                          | 256           | 32                             | A[7:2], 2'b00                         |
> |                          | 512           | 64                             | A[7:3], 3'b000                        |
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2042.png)

## UI&MC：164

**user inter**是将DDR的Rank-Bank-Row-Column的**高维地址封装成线性地址**，提供2种映射，根据数据排布选择最优控制效率的格式；

> **[图片提取文字 (image.png)]:**
> ## **User Interface**
> 
> Memory
> 
> The mapping between the User Interface address bus and the physical memory row, bank and column can be configured. Depending on how the application data is organized, addressing scheme Bank- Row-Column or Row-Bank-Column can be chosen to optimize controller efficiency. These addressing schemes are shown in Figure 1-72 and Figure 1-73.
> 
> ## A n 4 3 2 1 0
> 
> ![](_page_0_Figure_3.jpeg)
> 
> UG586\_c1\_61\_091410
> 
> Figure 1-72: Memory Address Mapping for Bank-Row-Column Mode in UI Module
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2043.png)

> **[图片提取文字 (image.png)]:**
> ## User Address
> 
> | A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Α | Α | Α | Α | Α | Α |
> |---|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|---|---|---|---|---|---|
> | n |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | - | 4 | 3 | 2 | 1 | 0 |
> 
> ## Memory
> 
> | Rank Row Bank Column |
> |----------------------|
> |----------------------|
> 
> UG586\_c1\_61a\_012411
> 
> Figure 1-73: Memory Address Mapping for Row-Bank-Column Mode in UI Module
> 
> Figure 1-72 and Figure 1-73 show that the address map is controlled by the string parameter MEM\_ADDR\_ORDER. This parameter can take the following values:
> 
> - BANK\_ROW\_COLUMN Address map is as shown in Figure 1-72.
> - ROW\_BANK\_COLUMN Address map is as shown in Figure 1-73.
> - **TG\_TEST** Address map is used for testing purpose only. It enables the address remap to test address access to different portions of the DRAM. It remaps the address as explained in the following examples. The remap is done within the UI portion of the controller.
> 
> **Note:** The row width, column width, and bank width value settings are assumed for the following examples:
> 
> - **Row Width** 15
> - Bank Width 3
> - Column Width 10
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2044.png)

> **[图片提取文字 (image.png)]:**
> **Example (1)** – When the selected option in the MIG GUI is BANK\_ROW\_COLUMN and the address to the controller is mapped accordingly.
> 
> |                         | Original Mapping of the Address Bits |    |     |                  |     |     |     |    |    |    |    |    |    |    |    |    |    |                     |    |            |    |    |    |            |    |    |    |
> |-------------------------|--------------------------------------|----|-----|------------------|-----|-----|-----|----|----|----|----|----|----|----|----|----|----|---------------------|----|------------|----|----|----|------------|----|----|----|
> | BANK<br>Address<br>Bits |                                      |    |     | ROW Address Bits |     |     |     |    |    |    |    |    |    |    |    |    |    | COLUMN Address Bits |    |            |    |    |    |            |    |    |    |
> | 27                      | 26                                   | 25 | 24  | 23               | 22  | 21  | 20  | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9                   | 8  | 7          | 6  | 5  | 4  | 3          | 2  | 1  | 0  |
> | B2                      | B1                                   | В0 | R14 | R13              | R12 | R11 | R10 | R9 | R8 | R7 | R6 | R5 | R4 | R3 | R2 | R1 | R0 | <b>C</b> 9          | C8 | <b>C</b> 7 | C6 | C5 | C4 | <b>C</b> 3 | C2 | C1 | C0 |
> 
> ## Remapped Address with TG\_TEST
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2045.png)

> **[图片提取文字 (image.png)]:**
> |    | Original Mapping of the Address Bits |    |    |    |    |    |    |     |      |      |        |     |    |    |    |    |    |    |    |     |    |     |     |            |      |    |    |
> |----|--------------------------------------|----|----|----|----|----|----|-----|------|------|--------|-----|----|----|----|----|----|----|----|-----|----|-----|-----|------------|------|----|----|
> |    | BAN<br>ddre<br>Bits                  | SS |    |    |    |    |    | ROV | V Ad | dres | s Bits | 5   |    |    |    |    |    |    |    | COL | UM | N A | ddr | ess        | Bits | 5  |    |
> | 27 | 26                                   | 25 | 24 | 23 | 22 | 21 | 20 | 19  | 18   | 17   | 16     | 15  | 14 | 13 | 12 | 11 | 10 | 9  | 8  | 7   | 6  | 5   | 4   | 3          | 2    | 1  | 0  |
> | R0 | <b>C</b> 9                           | C8 | R4 | R3 | B2 | B1 | В0 | R14 | R13  | R12  | R11    | R10 | R9 | R8 | C7 | C6 | C5 | R2 | R1 | R7  | R6 | R5  | C4  | <b>C</b> 3 | C2   | C1 | C0 |
> 
> **Example (2)** – When the selected option in the MIG GUI is ROW\_BANK\_COLUMN and the address to the controller is mapped accordingly.
> 
> | Original Mapping of the Address Bits |     |     |     |     |    |    |    |    |      |      |      |      |      |      |                     |     |                     |            |    |            |    |    |    |            |    |    |    |
> |--------------------------------------|-----|-----|-----|-----|----|----|----|----|------|------|------|------|------|------|---------------------|-----|---------------------|------------|----|------------|----|----|----|------------|----|----|----|
> | ROW Address Bits                     |     |     |     |     |    |    |    |    |      |      |      |      |      | A    | BAN<br>ddre<br>Bits | ess | COLUMN Address Bits |            |    |            |    |    |    |            |    |    |    |
> | 27                                   | 26  | 25  | 24  | 23  | 22 | 21 | 20 | 19 | 18   | 17   | 16   | 15   | 14   | 13   | 12                  | 11  | 10                  | 9          | 8  | 7          | 6  | 5  | 4  | 3          | 2  | 1  | 0  |
> | R14                                  | R13 | R12 | R11 | R10 | R9 | R8 | R7 | R6 | R5   | R4   | R3   | R2   | R1   | R0   | B2                  | В1  | ВО                  | <b>C</b> 9 | C8 | <b>C</b> 7 | C6 | C5 | C4 | <b>C</b> 3 | C2 | C1 | C0 |
> |                                      |     |     |     |     |    |    |    |    |      |      |      |      |      |      |                     |     |                     |            |    |            |    |    |    |            |    |    |    |
> |                                      |     |     |     |     |    |    |    | F  | Rema | appe | d Ad | dres | s wi | th T | G_1                 | EST | •                   |            |    |            |    |    |    |            |    |    |    |
> 
> ## **BANK ROW Address Bits COLUMN Address Bits Address Bits** 25 22 26 24 23 12 21 20 19 17 16 15 13 11 10 2 18 14 8 **C**9 **C8** R12 R11 R10 R9 R2 R1 R6 R5 R0 R4 R3 **B**2 В1 B0 R14 R13 R8 **C7** C6 C4 C3 C1 C0
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2046.png)

## native&MC：172

直接使用MC提供的接口；

> **[图片提取文字 (image.png)]:**
> ## **Native Interface**
> 
> The native interface protocol is shown in Figure 1-85.
> 
> ![](_page_0_Figure_2.jpeg)
> 
> Figure 1-85: Native Interface Protocol
> 
> Requests are presented to the native interface as an address and a command. The address is composed of the bank, row, and column inputs. The command is encoded on the cmd input.
> 
> The address and command are presented to the native interface one state before they are validated with the use\_addr signal. The memory interface indicates that it can accept the request by asserting the accept signal. Requests are confirmed as accepted when use\_addr and accept are both asserted in the same clock cycle. If use\_addr is asserted but accept is not, the request is not accepted and must be repeated. This behavior is shown in Figure 1-86.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2047.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-86: Native Interface Flow Control
> 
> In Figure 1-86, requests 1 and 2 are accepted normally. The first time request 3 is presented, accept is driven Low, and the request is not accepted. The user design retries request 3, which is accepted on the next attempt. Request 4 is subsequently accepted on the first attempt.
> 
> The data\_buf\_addr bus must be supplied with requests. This bus is an address pointer into a buffer that exists in the user design. It tells the core where to locate data when processing write commands and where to place data when processing read commands. When the core processes a command, the core echoes data\_buf\_addr back to the user design by wr\_data\_addr for write commands and rd\_data\_addr for read commands. This behavior is shown in Figure 1-87. Write data must be supplied in the same clock cycle that wr\_data\_en is asserted.
> 
> ![](_page_0_Figure_4.jpeg)
> 
> Figure 1-87: Command Processing
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2048.png)

## Physical Layer Inter（no MC）：174

不使用MC而自行满足DDR要求的信号和时序约束；

> **[图片提取文字 (image.png)]:**
> ## Physical Layer Interface (Non-Memory Controller Design)
> 
> The MIG Physical Layer, or PHY, can be used without the Memory Controller. The PHY files are located in the user\_design/rtl/phy directory generated by the MIG tool. Also needed are the infrastructure files located in user\_design/rtl/clocking. The MIG Memory Controller can be used as an example of how to interface to the PHY. The user\_design/rtl/ip\_top/mem\_intfc.v file shows a sample instantiation of the Memory Controller and the PHY.
> 
> The PHY provides a physical interface to an external DDR2 or DDR3 SDRAM. The PHY generates signal timing and sequencing required to interface to the memory device. It contains clock-, address-, and control- generation logic, write and read datapaths, and state logic for initializing the SDRAM after power-up. In addition, the PHY contains calibration logic to perform timing training of the read and write datapaths to account for system static and dynamic delays. At the end of calibration the PHY asserts the init\_calib\_complete signal output to the Memory Controller. The assertion of this signal indicates that the Memory Controller can begin normal memory transactions.
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2049.png)

> **[图片提取文字 (image.png)]:**
> ![](_page_0_Figure_0.jpeg)
> 
> Figure 1-88: PHY Interface Example
![image.png](FPGA%E4%B8%AD%E5%86%85%E5%AD%98%E6%8E%A5%E5%8F%A3/image%2050.png)