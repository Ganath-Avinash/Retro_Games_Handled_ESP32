# ESP32 Retro Games

**A pocket game console with one button: an ESP32, a 0.96-inch OLED screen and three small games.**

<p>
<img width="260" alt="The console, photo 1" src="https://github.com/user-attachments/assets/aa87bd1b-3641-4806-9da5-38672fdfd748" />
<img width="260" alt="The console, photo 2" src="https://github.com/user-attachments/assets/835baaf4-4e31-473d-9585-1494855fd690" />
<img width="260" alt="The console, photo 3" src="https://github.com/user-attachments/assets/906c3837-fc27-456d-a116-e4004955e64d" />
</p>

## On the menu

| Item | What it is |
|---|---|
| Dino Run | Jump over cacti and birds |
| Flappy Bird | Tap to stay in the air and pass the pipes |
| Stack Tower | Drop each block on the one below |
| Pesamale | A line-art animation, not a game |

High scores last until the power goes off.

## Controls

One button does everything. In the menu, a **short press** moves to the next item and a **long press** (0.6 s) opens it. In a game, press to play, and hold to go back to the menu.

## Parts and wiring

| Part | ESP32 pin |
|---|---|
| SSD1306 OLED, 128×64, I2C address `0x3C` | SDA on GPIO 21, SCL on GPIO 22 |
| Push button (to ground) | GPIO 4 |
| LED | GPIO 5 |

## Upload it

1. Install the Arduino IDE with ESP32 board support.
2. Install the **Adafruit GFX** and **Adafruit SSD1306** libraries.
3. Open [`Codes/retro.ino`](Codes/retro.ino), choose your board and port, and upload.

Everything is in one file. The games run at about 30 frames a second, and button presses are filtered so one press counts once.

## Licence

[MIT](LICENSE)

Made by [Ganath Avinash](https://github.com/Ganath-Avinash).
