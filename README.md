![Matrix keypad • Embedded systems](./cover.svg)

**ESP32 · 2 × 3 matrix · Arduino Keypad library**

Six switches share five GPIO lines. The sketch scans two rows and three columns, then reports the selected character over serial.

[Keypad source](Souce_code_2x3_matrix) · [Hardware photo](WhatsApp%20Image%202025-01-17%20at%2015.14.49_6335d6be.jpg) · [Second view](WhatsApp%20Image%202025-01-17%20at%2015.16.27_7cc776d4.jpg)

## Key map

| Row | GPIO 12 | GPIO 4 | GPIO 13 |
|---|:---:|:---:|:---:|
| GPIO 15 | 1 | 2 | 3 |
| GPIO 2 | 4 | 5 | 6 |

Copy the extensionless source into an Arduino sketch, install the Keypad library and select the matching ESP32 board. Open Serial Monitor at **9600 baud**. Press the keys in row order and check for 1 through 6. If a column is reversed, compare the wiring with `colPins`.

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
