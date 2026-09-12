# Assembly

> Use the board and wiring diagrams in `/diagrams`. Replace placeholders below with the correct filenames once you confirm them.

## Parts
- **Controller:** ESP32 module (e.g., WROOM/WROVER/C5 per your build)
- **LED panels/strips:** addressable LEDs (e.g., WS2812B) for the clock/shelf
- **Sensors:** temperature/humidity (DHTxx/SHTxx), microphone (I2S INMP441), light sensor (photoresistor) if used
- **Power:** 5V supply sized for LED count + MCU, optional battery module
- **Misc:** level shifters (if needed), connectors, standoffs, enclosure

## Wiring
1. **5V / GND** — star distribution, adequate gauge for LED current.
2. **LED DIN** — connect MCU GPIO to data‑in of first LED segment; keep short; add 330Ω series if long.
3. **Sensors** — connect per diagram (I2C or single‑wire), observe pull‑ups where required.
4. **Microphone (I2S)** — connect **SD**, **WS**, **SCK** to designated GPIO.
5. **Shelf Lights** — dedicated LED channel (separate GPIO) if applicable.

![Wiring — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_wiring.png)

## First Boot
1. Flash the firmware (PlatformIO) or use **OTA** after the first wired flash.
2. Power up; connect to the device AP or your LAN (see `index.html` hints).
3. Visit the web UI (dashboard) → confirm LEDs render and sensors read.

## Safety & Tips
- Inject power at multiple LED points for long runs.
- Set **Max Brightness** before testing animations.
- Keep microphone/I2S wiring short and away from LED power lines.
