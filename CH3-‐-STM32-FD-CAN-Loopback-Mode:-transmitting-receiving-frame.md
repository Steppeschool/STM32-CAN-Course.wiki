We can generate the code after configuring the FD CAN and proceed to the next section of the tutorial: transmitting and receiving the frame. 

First, within MX_FDCAN1_Init(), I define a masking filter:
```c
  filter_config.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
  filter_config.FilterID1 = 0x77;
  filter_config.FilterID2 = 0x77;
  filter_config.FilterIndex = 0;
  filter_config.FilterType = FDCAN_FILTER_MASK;
  filter_config.IdType = FDCAN_STANDARD_ID;
```

Also, we have a struct to define the transmitting frame. Please pay attention that the ID of the transmitting frame should match the one we defined in the filter. 
```c
  Tx_header.Identifier = 0x77;
  Tx_header.IdType = FDCAN_STANDARD_ID; // Satndard 11-bit ID
  Tx_header.TxFrameType = FDCAN_DATA_FRAME; // Data Frame
  Tx_header.DataLength = FDCAN_DLC_BYTES_12; // 12 bytes to send
  Tx_header.ErrorStateIndicator = FDCAN_ESI_ACTIVE;
  Tx_header.BitRateSwitch = FDCAN_BRS_OFF; // no bitrate switch
  Tx_header.FDFormat = FDCAN_FD_CAN; // FD CAN
  Tx_header.TxEventFifoControl = FDCAN_NO_TX_EVENTS;
  Tx_header.MessageMarker = 0;
```

Check [**the Code Snippet**](https://github.com/Steppeschool/STM32-CAN-Course/blob/main/firmware/STM32_CANTEST/Core/Src/main.c#L230-L251) to obtain the full code

Within the main function, we start the CAN and enable the RX interrupt:

```c
// main function
 if(HAL_FDCAN_Start(&hfdcan1)!= HAL_OK)
  {
	  Error_Handler();
  }
  if (HAL_FDCAN_ActivateNotification(&hfdcan1, FDCAN_IT_RX_FIFO0_NEW_MESSAGE, 0) != HAL_OK)
  {
    /* Notification Error */
    Error_Handler();
  }

```

After, I periodically send some dummy data through the CAN Interface:
```c
  while (1)
  {
	  for (int i=0; i<12; i++)
	  {
	   Tx[i]++;
	  }

	  if (HAL_FDCAN_AddMessageToTxFifoQ(&hfdcan1, &Tx_header, Tx)!= HAL_OK)
	  {
	   Error_Handler();
	  }
	  HAL_Delay (1000);

    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```
Finally, I define the callback function and receive data:

```c
void HAL_FDCAN_RxFifo0Callback(FDCAN_HandleTypeDef *hfdcan, uint32_t RxFifo0ITs)
{
  FDCAN_RxHeaderTypeDef   RxHeader;
  if((RxFifo0ITs & FDCAN_IT_RX_FIFO0_NEW_MESSAGE) != RESET)
  {
    /* Retrieve Rx messages from RX FIFO0 */
    if (HAL_FDCAN_GetRxMessage(hfdcan, FDCAN_RX_FIFO0, &RxHeader, Rx) != HAL_OK)
    {
    /* Reception Error */
    Error_Handler();
    }
    if (HAL_FDCAN_ActivateNotification(hfdcan, FDCAN_IT_RX_FIFO0_NEW_MESSAGE, 0) != HAL_OK)
    {
      /* Notification Error */
      Error_Handler();
    }
  }
}

Also, do not forget to define some auxiliary variables:
```c
uint8_t  Tx[10];
uint8_t  Rx[10];

static FDCAN_TxHeaderTypeDef   Tx_header;
```