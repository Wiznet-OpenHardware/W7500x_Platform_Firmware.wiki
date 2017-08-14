To **more easily control extra UART**
<br>

#### Public Functions
```c
void initExUart(uint32_t baud);

int32_t writeExUartData(uint8_t *send_buf, uint16_t length);
int32_t readExUartData(uint8_t *recv_buf, uint16_t length);
int32_t getExUartReceivedDataSize(void);

void handleExUartIRQ(void);
```

#### Public Structures
```c

```

#### Public Enum
```c

```

#### Private Functions
```c

```

#### Private Structures
```c

```