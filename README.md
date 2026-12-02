# 🎵 Arduino OLED Music Box

A customizable, battery-powered digital music box built as my first embedded systems project. It combines an **Arduino Uno**, a **1.28-inch OLED display**, a **DFPlayer Mini**, a **MicroSD card module**, and a **3W speaker** inside a custom enclosure designed in SolidWorks.

The interface is structured to be easily adapted for different themes or occasions. The current sketch includes an example birthday UI I made for a friend, featuring a 25-frame startup animation, celebration screens, and animated hearts.

---

## 📸 Showcase

| Front View | Angled View | Lid |
| :---: | :---: | :---: |
| ![Front View](showcase/front.png) | ![Angled View](showcase/angled.png) | ![Lid](showcase/lid.png) |

---

## ✨ Features

* **Customizable UI:** Names, messages, calendar dates, and `PROGMEM` bitmap icons/animations can be modified directly in the sketch.
* **Birthday Theme Example:** Includes a 25-frame intro animation, sequential greeting screens, and a looping heart animation around the recipient's name.
* **Physical Controls:** 5 tactile buttons for Volume Up, Volume Down, Next Song, Prev Song and Play/Pause.
* **Portable Design:** Runs on an external battery with a built-in 3W speaker and a custom-fitted enclosure.

---

## 🛠️ Hardware Components

* **Microcontroller:** Arduino Uno
* **Audio Module:** DFPlayer Mini
* **Storage:** MicroSD Card Module & MicroSD Card
* **Speaker:** 3W Speaker
* **Display:** 1.28-inch OLED Display (128x64, I2C)
* **Controls:** 3x Push Buttons
* **Power:** External Battery

### Pinout

| Component | Arduino Uno Pin | Notes |
| :--- | :--- | :--- |
| **DFPlayer Mini (RX / TX)** | `D10` / `D11` | via `SoftwareSerial` |
| **OLED Display (SDA / SCL)** | `A4` / `A5` | I2C |
| **Volume Up Button** | `D4` | `INPUT_PULLUP` |
| **Volume Down Button** | `D5` | `INPUT_PULLUP` |
| **Play / Pause Button** | `D6` | `INPUT_PULLUP` |

---

## 📦 Required Libraries

Install these libraries via the Arduino IDE Library Manager before compiling:

* `SoftwareSerial` (built-in)
* `DFRobotDFPlayerMini`
* `U8glib`

---

## 🎨 Customizing the Interface

1. **Name:** Change the `const char* name` variable at the top of the sketch to update the displayed name across all screens.
2. **Messages & Date:** Edit the strings in `setup()` (`"iyiki"`, `"dogdun"`) and the calendar day (`"10"`) to fit your occasion.
3. **Bitmaps & Animations:** Replace the `BM`–`BM26` arrays and the `kalp`, `konfet`, and `takvim` bitmaps with your own 1-bit monochrome bitmap arrays.
4. **Audio Tracks:** Load your `.mp3` files onto the MicroSD card formatted as `0001.mp3`, `0002.mp3`, etc.
