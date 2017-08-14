To **more easily control GPIO**
<br>

#### Public Functions
```c
int32_t initGpioPin(uint8_t port, uint8_t pin, uint8_t direction, uint8_t mode);
int32_t setGpioPin(uint8_t port, uint8_t pin, uint8_t one_bit);
int32_t getGpioPinInputState(uint8_t port, uint8_t pin);
int32_t getGpioPinOutputState(uint8_t port, uint8_t pin);
```

#### Public Structures
```c

```

#### Public Enum
```c
typedef enum
{
    INPUT = 0, OUTPUT = 1
} GpioDirection;

typedef enum
{
    LOW = 0, HIGH = 1
} GpioState;

typedef enum
{
    PORT_A = 0, PORT_B = 1, PORT_C = 2
} GpioPortNum;

typedef enum
{
    PULL_DOWN = 0, PULL_UP = 1
} GpioPullDownUp;
```

#### Private Functions
```c

```

#### Private Structures
```c

```