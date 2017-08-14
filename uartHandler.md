To **more easily control the uart**
<br>

#### Public Functions
```c
int32_t initUart(uint8_t uart_ch, uint32_t baud, uint8_t data_bit, uint8_t parity, uint8_t stop_bit, uint8_t flow_control);
int32_t updateUartSetting(uint8_t uart_ch);

int32_t setUartBaudrateToStructure(uint8_t uart_ch, uint8_t baud);
int32_t setUartTxRxMode(uint8_t uart_ch, uint8_t tx_enable, uint8_t rx_enable);
int32_t setUartInterfaceToStructure(uint8_t uart_ch, uint8_t interface);
int32_t setUartDatabitsToStructure(uint8_t uart_ch, uint8_t data_bits);
int32_t setUartParityToStructure(uint8_t uart_ch, uint8_t parity);
int32_t setUartStopbitsToStructure(uint8_t uart_ch, uint8_t stop_bits);
int32_t setUartFlowcontrolToStructure(uint8_t uart_ch, uint8_t flow_control);

int32_t getUartReceivedDataSize(uint8_t uart_ch);
int32_t writeUartData(uint8_t uart_ch, uint8_t *send_buf, uint16_t length);
int32_t readUartData(uint8_t uart_ch, uint8_t *recv_buf, uint16_t length);
int32_t flushUartRxBuffer(uint8_t uart_ch);

void handleUartZeroIRQ(void);
void handleUartOneIRQ(void);

int32_t initUartRTSpin(uint8_t uart_ch);
int32_t getUartFlowcontrolState(uint8_t uart_ch, uint8_t flow_ctrl);
int32_t getUartRS485SelectPinState(uint8_t uart_ch);
int32_t setUartRS485RTSpinToHigh(uint8_t uart_ch);
int32_t setUartRS485RTSpinToLow(uint8_t uart_ch);
int32_t getUartCTSpinState(uint8_t uart_ch);
int32_t setUartRTSpinToHigh(uint8_t uart_ch);
int32_t setUartRTSpinToLow(uint8_t uart_ch);
```

#### Public Structures
```c

```

#### Public Enum
```c
typedef enum
{
    UART_CH0 = 0, UART_CH1 = 1
} UartChannel;

typedef enum
{
    WORD_LEN5 = 5, WORD_LEN6 = 6, WORD_LEN7 = 7, WORD_LEN8 = 8
} UartWordLength;

typedef enum
{
    PARITY_NONE = 0, PARITY_ODD = 1, PARITY_EVEN = 2
} UartParity;

typedef enum
{
    STOP_BIT1 = 1, STOP_BIT2 = 2
} UartStopbit;

typedef enum
{
    FLOW_NONE = 0, FLOW_XON_XOFF = 1, FLOW_RTS_CTS = 2
} UartFlowControl;
```

#### Private Functions
```c
void delayMsForUart(uint32_t millisecond);
```

#### Private Structures
```c
typedef struct
{
    UART_TypeDef* Register;
    UART_InitTypeDef Definition;
    IRQn_Type IRQNum;
    uint8_t uart_interface;
    uint8_t enable;
} HW_UartStructure;
```