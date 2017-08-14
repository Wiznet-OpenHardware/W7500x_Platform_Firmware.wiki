To **more easily control the i2c device using GPIO**
<br>

#### Public Functions
```c
void eraseFlashSector(uint32_t sector_addr);
void eraseFlashBlock(uint32_t block_addr);
uint32_t writeDataToFlashDataSector(uint32_t addr, uint8_t *data, uint32_t data_len);
uint32_t readDataFromFlash(uint32_t addr, uint8_t *data, uint32_t data_len);

void DO_IAP(uint32_t id, uint32_t dst_addr, uint8_t* src_addr, uint32_t size);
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