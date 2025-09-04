CAN stands for the Controller Area Network. 
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757018215/classical_interfaces_r5sdyb.jpg" alt="Classical Interfaces" width="700">
</p>

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1757018214/can_interface_jnsclf.jpg" alt="CAN Interface" width="700">
</p>


The figure below demonstrates the frame format of the CAN Network. We have:
 - **SOF**: Start of frame (0, 1 bit)
 - **Identifier**: 11-bit identifier for arbitration
 - **RTR**: Remote Transmission Request,0 - data frame, 1 - data request
 - **IDE**: Identifier Extension, 0 - Standard, 1 - Extended
 - **R0**: reserved
 - **DLC**: Data Length Code, 3 bits 
 - **DATA**: Actual Data, 0-8 bytes
 - **CRC** : Cyclic Redundancy Check
 - **ACK** : Acknowledgment
 - **EOF**: End Of frame, 7 bits
 - **IFS**: Interframe Space, 3 bits

<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1756932930/classical_can_frame_format_nlczae.jpg" alt="Classical CAN Frame Format" width="700">
</p>
<em>Classical CAN Frame Format</em>

The figure below illustrates the frame format of the Extended CAN. Along with the elements from the Classical CAN, it also includes the following parts:
 - SRR or RRS: Substitute Remote Request, used instead of Extended RTR, always 0
 - Identifier 2: extra 18 bits
 - R1: Reserved (1 bit) 
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1756932930/extended_CAN_Frame_format_vjjobz.jpg" alt="Extanded CAN Frame Format" width="700">
</p>
<em>Extended CAN Frame Format</em>

The Figure below shows the frame format of the Flexible Data-Rate (FD) CAN. It has additional bit elements:
 - **FDF**: Flexible Data Format, always recessive (1) in CAN FD Frame.
 - **BRS**: Bit Rate Switch, 0 (dominant) - same bitrate, 1(recessive) - faster data rate in data fields
 - **ESI**: Error state Indicator, 0 - error passive, 1 - error active 
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1756932931/fd_can_frame_format_s9bpzs.jpg" alt="Extanded CAN Frame Format" width="700">
</p>
<em>Extended CAN Frame Format</em>