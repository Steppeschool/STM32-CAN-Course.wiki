CAN stands for the Controller Area Network. 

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
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1756846690/stm32_standard_can_frame_format_ktflrt.jpg" alt="Classical CAN Frame Format" width="700">
</p>
<em>Classical CAN Frame Format</em>

The figure below illustrates the frame format of the Extended CAN. Along with the elements from the Classical CAN, it also includes the following parts:
 - SRR: Substitute Remote Request, used instead of Extended RTR
 - Identifier 2: extra 18 bits
<p align="center">
<img src="https://res.cloudinary.com/dtomwj847/image/upload/v1756846690/stm32_extended_can_frame_format_j2bpx9.jpg" alt="Extanded CAN Frame Format" width="700">
</p>
<em>Extended CAN Frame Format</em>
