### 목적
W7500x_Platform_Firmware 는 기존 펌웨어의 **종속성 제거 및 코딩 스타일 적용**을 통해,
유저 및 본사 개발자들의 **개발에 대한 편의성 제공 및 유지/보수의 효율을 극대화**를 도모한다.

<br>

### 펌웨어 구조 규칙
아래는 해당 펌웨어 구조의 기본 뼈대이며, 화살표 방향에 따라 종속성을 최소화한다.

![Firmware Structure](https://user-images.githubusercontent.com/18085958/29264099-b5678c62-8116-11e7-82a7-98417995a0ca.png)

위 이미지를 참조하여 펌웨어를 작성할 시 아래의 규칙을 준수한다
- **하위 레이어에서 상위 레이어 코드의 호출을 금지**한다
  즉, library에서 application의 내용을 호출해서는 안된다.
  다만, 임베디드 펌웨어 특성상 어쩔 수 없는 경우에만 일부 허용한다.

- **코딩스타일을 준수**한다
  코딩스타일은 [WIZnet C Coding Style Guide](https://forum.wiznet.io/t/Rule-WIZnet-C-Coding-Style-Guide/3259)를 따르며, 특히 네이밍 부분에 대해서는 엄격히 준수한다.