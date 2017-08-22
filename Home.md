### Purpose
W7500x_Platform_Firmware provides ease of development for users and developers and maximizes maintenance efficiency through removal of dependency of old firmware and application of coding style.

<br>

### Firmware Structure Rules
Below is the basic skeleton of the firmware structure, minimizing the dependency according to the arrow direction.

The starting point of the arrow is the calling side. (In other words, the one with the arrow is called)

That is, the calling side is dependent on the called side.

![Firmware Structure](https://user-images.githubusercontent.com/18085958/29264099-b5678c62-8116-11e7-82a7-98417995a0ca.png)

Refer to the above image and follow the rules below when writing the firmware
- **Do not call upper layer code from lower layer.**
  In other words, you should not call the contents of the application from the library.
  However, due to the characteristic of the embedded firmware, Some allow.

- **Follow the coding style.**
  The coding style follows [WIZnet C Coding Style Guide](https://forum.wiznet.io/t/Rule-WIZnet-C-Coding-Style-Guide/3259), and strictly follows the rules especially for the naming part.