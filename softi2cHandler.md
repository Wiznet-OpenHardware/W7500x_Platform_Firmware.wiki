To **more easily control the i2c device using GPIO**
<br>

#### Public Functions
```c
void initSoftI2C(void);
void startSoftI2C(void);
void stopSoftI2C(void);
uint8_t waitSoftI2CAck(void);
void sendSoftI2CAck(void);
void sendSoftI2CNack(void);
void sendSoftI2CByte(uint8_t txd);
uint8_t readSoftI2CByte(unsigned char ack);
```

#### Public Structures
```c

```

#### Public Enum
```c

```

#### Private Functions
```c
void setSCLPinToHigh(void);
void setSCLPinToLow(void);
void setSDAPinToHigh(void);
void setSDAPinToLow(void);
void delayUsForSoftI2C(uint16_t microsecond);
```

#### Private Structures
```c
typedef struct{
        GPIO_TypeDef* scl_port;
        uint16_t scl_pin;
        GPIO_TypeDef* sda_port;
        uint16_t sda_pin;
}HW_GpioI2CStructure;
```