# Configuration

Open **Settings** (`settings.html`). Below are the sections and recommended defaults. Any label names should match the web page.

> Placeholder screenshots are referenced to `/diagrams`. Replace names with the actual image files later.

---

## Time
- **Time Source:** NTP (on/off)
- **Time Zone:** Olson ID (e.g., America/Los_Angeles)
- **Format:** 12/24‑hour
- **Sync Interval:** minutes
- **Display Style:** solid / blinking separator / smoothing
![Time Settings — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_time.png)

## Date
- **Format:** `MM/DD`, `DD/MM`, or locale‑aware
- **Day of Week:** show/hide
- **Color/Theme:** pick or link to profile
![Date Settings — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_date.png)

## Temperature
- **Sensor Type:** DHT11/DHT22/SHTxx/etc.
- **Units:** °C / °F
- **Calibration Offset:** ± value
- **Averaging:** samples for smoothing
![Temperature — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_temp.png)

## Humidity
- **Calibration Offset:** ± RH
- **Averaging:** samples
![Humidity — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_humidity.png)

## Scrolling Text
- **Message:** text input (supports ASCII/UTF‑8 as implemented)
- **Repeat:** loop count / continuous
- **Speed:** slow → fast
- **Color:** static / gradient preset
- **Activation:** toggle or schedule (see Schedules)
![Scroller — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_scroller.png)

## Timer Mode
- **Type:** Count‑down / Count‑up
- **Start/Stop/Reset** buttons
- **Preset Durations:** optional list
- **Visual Style:** digits, progress ring, buzzer/beep toggle
![Timer — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_timer.png)

## Scoreboard Mode
- **Home/Away Scores:** + / − controls
- **Period/Quarter:** increment
- **Reset:** clear all
- **Buzzer:** on finish/trigger
![Scoreboard — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_scoreboard.png)

## Lightshow Mode
- **Pattern:** snake, matrix, rainbow, etc.
- **Brightness:** 0–100% (and a **Max Brightness** cap)
- **Speed:** animation rate
- **Palette:** preset
![Lightshow — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_lightshow.png)

## Sound Meter Mode
- **Mic Source:** I2S device
- **Gain:** input scaling
- **Decay:** visual falloff
- **Peak Hold:** on/off
![Sound Meter — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_soundmeter.png)

## Spectrum Analyzer Mode
- **FFT Size:** e.g., 1024
- **Bands:** mapping array (e.g., 14‑segment)
- **Smoothing:** exponential or moving average
- **Floor/Ceiling:** dB scale
![Spectrum — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_spectrum.png)

## Song Upload & Formats
- **Upload Page/Section:** choose file(s)
- **Supported:** e.g., RTTL for tones, simple CSV/JSON pattern files, or raw PCM (document what you implemented)
- **Max Size:** depends on flash/LittleFS
- **List / Delete:** file manager table
> If you support **RTTL** or **VCD/PCM**, note the sample rate and naming rules.

![Song Upload — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_songs.png)

## Tide Station
- **Station ID:** (e.g., NOAA station number)
- **Units:** ft/m
- **Update Interval:** minutes
- **Display Mode:** arrow/graph/level
![Tides — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_tides.png)

## Web Weather
- **Provider/API Key:** paste key
- **Location:** city/lat‑lon/zip
- **Update Interval:** minutes
- **Render:** icon set / text
![Weather — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_weather.png)

## Rain Forecast
- **Source:** e.g., minute‑precip API
- **Buckets:** 14‑LED ring (0–60 min)
- **Threshold:** % to light a segment
- **Colors:** clear → heavy
![Rain — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_rain.png)

## Shelf Lights
- **Enable:** on/off
- **Channel/GPIO:** which LED channel
- **Brightness & Color:** presets
- **Follow Mode:** mirror main animations or independent
![Shelf Lights — placeholder](https://raw.githubusercontent.com/MacGyverr/ShelfClock-v2/main/diagrams/PLACEHOLDER_shelf-lights.png)

## Global
- **Brightness Curve / Night Dimmer:** photoresistor or schedule
- **Max Current Limit:** to protect PSU
- **Startup Mode:** which mode after boot
- **Save / Reboot** buttons
