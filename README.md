# Arduino 7-Segment Up-Down Counter (0-9-0) 🔢

[![Arduino](https://img.shields.io/badge/Platform-Arduino-00979D.svg)](https://www.arduino.cc/)

A practical Arduino project that drives a 7-segment display to create an automated up-and-down counter. The display counts from 0 up to 9 and then reverses the sequence to count back down to 0, repeating infinitely.

---

## 🚀 Features

- **Bidirectional Counting:** Automatically switches between incrementing and decrementing.
- **Direct Segment Control:** Maps each number (0-9) to specific segment pins using a robust `switch-case` logic.
- **Timing Control:** Updates the count every second (1000ms delay).
- **Simulation Included:** Includes a Proteus project file for hardware-free testing and verification.

---

## 📂 Project Structure

- `4-a counter (0-9 then 9-0) on a 7-segment.ino`: The Arduino source code.
- `4-a counter (0-9 then 9-0) on a 7-segment.pdsprj`: Proteus simulation file.

---

## ⚙️ Circuit Setup

The segments (a through g) of the 7-segment display are connected to the following Arduino digital pins:
- **a:** Pin 2
- **b:** Pin 3
- **c:** Pin 4
- **d:** Pin 5
- **e:** Pin 6
- **f:** Pin 7
- **g:** Pin 8

---

## ⚙️ How to Use

1. **Hardware:** Connect a 7-segment display to your Arduino according to the pin mapping above and upload the `.ino` file.
2. **Simulation:** Launch the `.pdsprj` file in Proteus to see the counter in action virtually.
3. **Experiment:** Modify the `delay(1000)` value in the `loop()` function to change the counting speed.

---

## 📝 Code Logic
The script maintains a `currentNumber` and a `direction` variable. In each loop iteration, it calls `displayNumber()`, waits for one second, and then updates the number. If the number reaches the boundaries (0 or 9), the `direction` is multiplied by -1, causing the counter to reverse.
