To **more easily access the wztoe register** and **supplement socket.h and wizchip_conf.h**

<br>

#### Public Functions

```c
void setTOETimerTickTo100US(void);
/* WZTOE의 타이머 틱을 100microsecond로 해주어야 함.
 함수 내에서 systemclock을 확인하여 100us로 계산하여 레지스터에 입력 */
```
```c
int32_t getSocketStatus(uint8_t sock_num);
/* 소켓의 현재 상태를 알고 싶을 때 사용
 반환되는 값은 같은 파일의 SocketStatus enum에 정의되어 있음 */
```
```c
int32_t setSocketRetryTimeMsAndCount(uint8_t sock_num, uint32_t millisecond, uint8_t cnt);
/* 소켓별로 TCP Retry Time 과 Retry Count 횟수를 지정할 때 사용
 전체 소켓에 대한 RTR, RCR보다 적용 순위가 높음. 지정하지 않는다면 전체 RTR, RCR의 값을 따르며, 기본 값은 2000ms, 8이다 */
```
```c
int32_t setSocketTCPKeepAliveTime(uint8_t sock_num, uint16_t keep_alive_time);
/* TCP 소켓에 Keep alive packet을 전송할 시간을 설정. 입력된 값에 *5 적용됨 */
```
```c
wiz_NetInfo* getLocalNetInfoPointer (void);
/* wizchip_conf.h에 정의된 네트워크 정보 구조체를 해당 파일에서 전역으로 선언해둔 상태에서
 해당 구조체의 포인터를 반환해주는 함수 (외부에서 사용하기 위함) */
```
```c
int32_t getSocketDestinationNetInfo(uint8_t sock_num, SockDestinationNetInfo* p_SockDestNetInfo);
/* 해당 파일에서 정의된(SockDestinationNetInfo) 소켓의 목적지에 대한 네트워크 정보를 유저가 준 인자(argument)에 복사함 */
```

<br>

#### Public Structures
```c
typedef struct
{
   uint8_t mac[6];
   uint8_t ip[4];
   uint16_t port;
} SockDestinationNetInfo;
```
<br>

#### Public Enum
```c
typedef enum{
 SOCK_STATUS_CLOSED = 0,
 SOCK_STATUS_INIT = 1,
 SOCK_STATUS_LISTEN = 2,
 SOCK_STATUS_SYNSENT = 3,
 SOCK_STATUS_SYNRECV = 4,
 SOCK_STATUS_ESTABLISHED = 5,
 SOCK_STATUS_FIN_WAIT = 6,
 SOCK_STATUS_CLOSING = 7,
 SOCK_STATUS_TIME_WAIT = 8,
 SOCK_STATUS_CLOSE_WAIT = 9,
 SOCK_STATUS_LAST_ACK = 10,
 SOCK_STATUS_UDP = 11,
 SOCK_STATUS_IPRAW = 12,
 SOCK_STATUS_MACRAW = 13,
 SOCK_STATUS_PPPOE = 14
}SocketStatus;
```