# Troubleshooting

### Nothing on LEDs
- Confirm **5V/GND** polarity and injection points.
- Lower **Max Brightness** and try a simple pattern.
- Check GPIO mapping in firmware.

### Schedules don’t show / JS error
- Ensure only **one** copy of the API/`<script>` is included on `scheduler.html`.
- Hard refresh (Ctrl+F5). Look for `Identifier 'Api' has already been declared` in console.

### Mic / Spectrum not working
- Verify I2S pins match hardware.
- Reduce LED noise near mic wiring.

### Weather/Tide empty
- Check **API key** and station ID.
- See logs/serial for HTTP errors.

### OTA fails
- File too large for partition / LittleFS space.
- Do a wired flash, then OTA once firmware and FS are aligned.

---

If you add or rename settings in `settings.html`, mirror them here in the wiki so users don’t hunt through code.
