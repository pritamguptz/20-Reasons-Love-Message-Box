# 20 Reasons Why I Love You – Interactive Electronic Message Box

An interactive Arduino-based electronic gift project that displays 20 special messages using two displays, four push buttons and a buzzer.

The project combines embedded systems, display interfacing, SPI and I2C communication, and memory-efficient programming. The complete design is developed and tested in Proteus 8 Professional.

## Project Description

The 20 Reasons Love Message Box is an interactive electronic device designed to display predefined messages through a simple button-controlled interface.

The system uses an Arduino UNO as the main controller. An SSD1306 OLED and an ST7789 TFT display operate simultaneously to present information in different formats.

Users can navigate through 20 messages, select a random message, or open a special message screen. A buzzer provides audio feedback whenever a button is pressed.

## Key Features

- 20 predefined messages stored in program memory.
- Dual-display operation.
- SSD1306 OLED display (128×64).
- ST7789 TFT colour display (170×320).
- Four-button navigation system.
- Random message selection.
- Special message mode.
- Buzzer feedback.
- SRAM-conscious firmware design.
- Proteus 8 simulation.
<hr>
## 💌 20 Special Messages

| No. | Message |
|:---:|---|
| 01 | You make me smile. |
| 02 | You complete my world. |
| 03 | You are my favourite. |
| 04 | Your smile is magic. |
| 05 | You are my sunshine. |
| 06 | My heart chooses you. |
| 07 | You make life special. |
| 08 | Life is better with you. |
| 09 | You are my happiness. |
| 10 | Love feels natural. |
| 11 | You make me happy. |
| 12 | You make life beautiful. |
| 13 | You understand me. |
| 14 | You are always special. |
| 15 | You are my best part. |
| 16 | Our story is beautiful. |
| 17 | You are my safe place. |
| 18 | You inspire my dreams. |
| 19 | You bring me joy. |
| 20 | I choose you every day. |
<hr>
## 📸 Project Preview

![20 Reasons Love Message Box](https://raw.githubusercontent.com/pritamguptz/20-Reasons-Love-Message-Box/main/Screenshot%202026-12-28%20at%2018.23.50.png)

## Hardware Components

| Component | Specification |
|---|---|
| Microcontroller | Arduino UNO ATmega328P |
| OLED | SSD1306 128×64 I2C |
| TFT | ST7789 170×320 SPI |
| Push Buttons | 4 |
| Buzzer | 1 |
| Simulation Software | Proteus 8 Professional |

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| OLED SDA | A4 |
| OLED SCL | A5 |
| TFT SCK | D13 |
| TFT MOSI | D11 |
| TFT CS | D10 |
| TFT DC | D8 |
| TFT RST | D7 |
| NEXT Button | D2 |
| PREVIOUS Button | D3 |
| RANDOM Button | D4 |
| SPECIAL Button | D5 |
| Buzzer | D6 |

## Working Principle

1. The Arduino UNO initializes both displays.
2. The welcome screen appears on the OLED and TFT.
3. The user interacts with the system using four push buttons.
4. The controller retrieves the selected message from Flash memory.
5. Both displays update with the selected message.
6. The buzzer generates an audio notification.

## Button Operations

| Button | Operation |
|---|---|
| NEXT | Move to the next message |
| PREVIOUS | Move to the previous message |
| RANDOM | Display a randomly selected message |
| SPECIAL | Display the special message |

## Software Requirements

- Arduino IDE
- Proteus 8 Professional
- Adafruit GFX Library
- Adafruit SSD1306 Library
- Adafruit ST7735 and ST7789 Library

## Memory Optimisation

The Arduino UNO ATmega328P provides 2 KB SRAM.

To manage the limited memory:

- Message strings are stored in Flash using `PROGMEM`.
- A small message buffer is used.
- The TFT is updated through direct drawing operations.
- A full-screen TFT framebuffer is avoided.
- Dynamic `String` objects are avoided.

The SSD1306 display uses its 1 KB framebuffer, so total SRAM usage must be checked during compilation.

## Project Development

The project is developed incrementally:

- Arduino UNO controller setup.
- OLED display testing.
- Four-button input testing.
- Buzzer integration.
- ST7789 TFT display integration.
- Dual-display firmware development.
- Proteus simulation and verification.

## Future Scope

- WS2812 8×8 RGB LED matrix integration.
- Animated graphical effects.
- Custom message editing.
- Additional display themes.
- Physical hardware implementation.

## Author

**Pritam Kumar**

## Project Status

Dual-display and button-controlled message functionality developed and tested in Proteus 8 Professional.
