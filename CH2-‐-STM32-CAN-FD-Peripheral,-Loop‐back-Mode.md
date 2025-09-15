After passing the tedious theoretical part of the CAN journey, we finally cover the practical aspects of the CAN Interface. In this part of the tutorial, we will configure the CAN Peripheral and test it using a mode called loop-back. 

First, we need to create a new project and open the .IOC file of the project. Within Connectivity, choose the CAN Interface. I am sure you can handle all these steps. Otherwise, I will highly recommend the STM32 Programming Course for beginners:

[STM32 Programgin Course](https://www.steppeschool.com/courses/stm32-programming-course)
## STM32 CAN Operating Modes

If you open the parameter setting, you notice that there are several operating modes of the CAN Interface: **Normal, Restricted Operation, Bud Monitoring, External Loopback, and Internal Loopback.**
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757883935/stm32_can_operating_modes_vee0br.jpg" alt="STM32 CAN Operating Modes" width="700">
</p>

**Normal Mode,** as its name suggests, is the standard communication mode, in which CAN can transmit and receive data. 

In **Restricted Operation mode**, on the other hand, the MCU can only receive the remote frames. It has other peculiarities:

* It can acknowledge valid frames.

* It does not send data frames, remote frames, active error frames, or overload frames.

* In case of error or overload conditions, it does not send dominant bits.

* Instead, it waits for a bus-idle condition to resynchronize with CAN communication.

* Restricted Operation Mode is automatically entered when the Tx handler cannot read data from the message RAM in time.

To leave this mode, the software must clear the ASM bit of the FDCAN_CCCR register.

This mode can be used in applications that adapt to different CAN bit rates. The application tests different bit rates. It leaves Restricted Operation Mode once a valid frame is received.

The Figure below explains the Bus Monitoring Mode clearly. This mode is useful in analyzing the bus without affecting it. Since Tx and Rx lines are connected internally, it can also be used to monitor its own frames without really transmitting them.   
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757884029/stm32_bus_monitoring_mode_ivuqpp.jpg" alt="STM32 BUS Monitoring Mode" width="700">
</p>

Finally, we have External and internal loop-back nodes, which we primarily use for testing. In external loop-back mode, the FDCAN treats its own transmitted messages as received messages and stores them (if they pass acceptance filtering) into Rx FIFOs. This mode is provided for hardware self-test. To be independent from external stimulation, the FDCAN ignores acknowledged errors (recessive bit sampled in the acknowledge slot of a data/remote frame) in loop-back mode.

Internal loop-back mode can be used for a “hot self-test”, meaning the FDCAN can be tested without affecting a running CAN system connected to the FDCAN_TX and FDCAN_RX pins. In this mode, the FDCAN_RX pin is disconnected from the FDCAN and FDCAN_TX pin is held recessive

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757884030/stm32_can_loopback_mode_iks81g.jpg" alt="STM32 Loop-back Modes" width="700">
</p>

In this tutorial, we will use the Internal Loop-back Mode because we can test the CAN Interface without additional hardware. 

## STM32 FDCAN Bit Timings

The next on the to-do list is configuring the CAN Clock and bit timings. 

Let's look at the clock Configuration of the STM32G491 in my project. In your case, it could be slightly different. Pay attention to the PLLQ output, whose frequency value is 40 MHz. 
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757971584/stm32_fdcan_clock_etsysh.jpg" alt="STM32, clock configuration" width="700">
</p>

If you scroll a bit, you will find a field to choose the CAN Peripheral Clock Source. I chose PLLQ as the clock input. 

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757971483/stm32_fdcan_bit_timings2_nvkpzn.jpg" alt="STM32m choosing the CAN Clock" width="400">
</p>

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757971483/stm32_fdcan_bit_timings2_nvkpzn.jpg" alt="STM32m choosing the CAN Clock" width="400">
</p>

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757971152/stm32_fdcan_bit_timings_l60amj.jpg" alt="STM32 Loop-back Modes" width="400">
</p>

