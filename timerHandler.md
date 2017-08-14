To **more easily control the timer**
<br>

#### Public Functions
```c
int32_t initTimer(uint8_t timer_ch);
void handleTimerZeroIRQ(void);

uint32_t getDeviceUptimeHour(void);
uint8_t  getDeviceUptimeMin(void);
uint8_t  getDeviceUptimeSec(void);
uint16_t getDeviceUptimeMsec(void);
```

#### Public Structures
```c
```

#### Public Enum
```c
typedef enum{
    TIMER_CH0_0 = 0,
    TIMER_CH0_1 = 1,
    TIMER_CH1_0 = 2,
    TIMER_CH1_1 = 3
}TimerChannel;
```

#### Private Functions
```c
```

#### Private Structures
```c
typedef struct
{
        DUALTIMER_TypeDef* Register;
        DUALTIMER_InitTypDef Definition;
        IRQn_Type IRQNum;
}HW_TimerStructure;
```