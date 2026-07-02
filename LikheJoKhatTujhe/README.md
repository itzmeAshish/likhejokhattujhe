# Likhe Jo Khat Tujhe — OLED Animation (Arduino + SSD1306)

A **150-frame bitmap animation** that plays on a 0.96" 128×64 **SSD1306 OLED** display, driven by an **Arduino Uno**. The animation is set to the classic Bollywood song *"Likhe Jo Khat Tujhe"* and is ready to flash straight from the Arduino IDE. The animation data and playback sketch were generated with the [OLED Display Animation Maker](https://www.oledanimationmaker.com/).

> ### ▶️ Create / Edit Your Own Version Online
>
> **Open the free OLED animation tool:** [oledanimationmaker.com](https://www.oledanimationmaker.com/)
>
> Upload your video or GIF, preview it live on a virtual SSD1306 screen, tweak frames & FPS, and **regenerate Arduino code** in your browser — no install needed.

> Looking for more OLED song animations? See the [main project README](../README.md) and [Meri Tarah Tu Aahein Bhare](../MeriTarahTuAheinBhare/README.md).

## Demo

The folder ships with a reference video of the animation running on real hardware:

`assets/Day 11 of (my old song list)🍂✨.mp4`

## Hardware

| Component | Details |
|-----------|---------|
| Board | Arduino Uno (also works on Nano / Mega) |
| Display | 0.96" 128×64 SSD1306 OLED, I²C |
| I²C address | `0x3C` |

### Wiring (I²C)

| OLED Pin | Arduino Uno Pin |
|----------|-----------------|
| VCC | 5V |
| GND | GND |
| SCL | A5 |
| SDA | A4 |

> If your display uses a different I²C address (some are `0x3D`), update `SCREEN_ADDR` in `main/main.ino`.

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- Libraries (install via **Library Manager**):
  - `Adafruit GFX Library`
  - `Adafruit SSD1306`
  - `Adafruit BusIO` (installed automatically as a dependency)

## How to Use

1. **Clone / download** this repository.
2. Open `main/main.ino` in the Arduino IDE.
3. Install the libraries listed above.
4. Select your board: **Tools → Board → Arduino Uno**.
5. Select the correct **Port** under **Tools → Port**.
6. Wire the OLED to the board as shown in the table above.
7. Click **Upload**.
8. The animation starts automatically and loops forever.

## How It Works

- Each of the 150 frames is stored as a `1024`-byte bitmap in `PROGMEM` (`128 × 64 / 8 = 1024` bytes per frame).
- `setup()` initializes the SSD1306 over I²C.
- `loop()` advances one frame every **180 ms** (~5.5 FPS), drawing it with `display.drawBitmap()` and cycling back to frame 0 at the end.

```cpp
const uint8_t numFrames = 150;
if (millis() - lastMs >= 180) {        // ~5.5 FPS
  lastMs = millis();
  display.clearDisplay();
  display.drawBitmap(0, 0, frames[frameIdx], 128, 64, SSD1306_WHITE);
  display.display();
  frameIdx = (frameIdx + 1) % numFrames;
}
```

### Tweaks

- **Speed:** change the `180` value (lower = faster).
- **Orientation:** change `display.setRotation(0)` to `1`/`2`/`3`.

> ⚠️ **Note on memory:** 150 frames × 1024 bytes ≈ 150 KB of flash. The Arduino Uno (ATmega328P) only has **32 KB** of flash, so the full animation will **not** fit on a stock Uno. For all 150 frames use an **Arduino Mega 2560** (256 KB) or an **ESP8266/ESP32**. On an Uno, reduce the frame count or downscale the artwork.

## Credits

- **Song / inspiration:** *"Likhe Jo Khat Tujhe"* — classic Bollywood romantic song.
- **Animation data & base sketch:** generated with **[OLED Display Animation Maker](https://www.oledanimationmaker.com/)** by Ashish.
- **Display driver:** **Adafruit SSD1306** + **Adafruit GFX** libraries — © Adafruit Industries.
- **Project author:** repository owner / maker of this DIY OLED animation build.

## License

This project is released under the MIT License. The Adafruit libraries retain their own respective licenses.

---

## Tags / Keywords

`arduino` `arduino-uno` `arduino-mega` `esp8266` `esp32` `nodemcu` `ssd1306` `oled` `oled-display`
`0.96-inch-oled` `128x64-oled` `i2c-oled` `adafruit-gfx` `adafruit-ssd1306` `oled-animation`
`bitmap-animation` `progmem` `arduino-ide` `diy-electronics` `embedded` `microcontroller`
`oled-animation-maker` `arduino-project` `oled-art` `pixel-animation` `display-animation`
`likhe-jo-khat-tujhe` `old-bollywood-songs` `classic-hindi-songs` `bollywood-song-oled`
`lyrics-display` `arduino-music-display` `viral-reels` `instagram-reels` `foryou` `viral-video`
`diy-gadget` `hobby-electronics` `video-to-oled` `gif-to-oled-arduino` `ssd1306-animation`
