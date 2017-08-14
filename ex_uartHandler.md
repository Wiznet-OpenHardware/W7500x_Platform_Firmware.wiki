To **more easily control extra UART**
<br>

#### Public Functions
```c
void initExUart(uint32_t baud);
/* W7500x의 UART2(Simple UART)를 초기화하는 함수 */
```
```c
int32_t writeExUartData(uint8_t *send_buf, uint16_t length);
/* UART2를 사용하여 데이터 전송하는 함수 */
```
```c
int32_t readExUartData(uint8_t *recv_buf, uint16_t length);
/* UART2로 수신된 데이터를 읽어오는 함수 */
```
```c
int32_t getExUartReceivedDataSize(void);
/* UART2로 수신된 데이터 유무와 그 데이터의 크기를 반환해주는 함수 */
```
```c
void handleExUartIRQ(void);
/* UART2의 기본 IRQ 핸들러. 데이터를 읽어 링버퍼에 저장 */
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