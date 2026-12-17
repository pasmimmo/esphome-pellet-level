# 🛠️ Troubleshooting & Maintenance

## 1. `Optical Sensor Fault` Active or `Hopper Status` Shows `Sensor Fault`
* **Cause**: Fine wood dust film covering the VL53L0X optical aperture on the underside of the IP55 junction box, or a loose I2C connection causing 10+ consecutive raw `NaN` readings.
* **Fix**: Wipe the sensor window gently with a dry cotton swab or microfiber cloth during routine stove cleaning, then press **`Measure Pellet Level Now`** in Home Assistant. The fault clears automatically on the first valid reading.

## 2. `Hopper Status` Shows `Calibration Error`
* **Cause**: `Full Tank Distance (100%)` is greater than or equal to `Empty Tank Distance (0%)`.
* **Fix**: Ensure `Full Tank Distance` is strictly smaller than `Empty Tank Distance`, or use the **`Set Current as Full (100%)`** / **`Set Current as Empty (0%)`** buttons.

## 3. Distance Reading Shown in Feet (`ft`) Instead of Meters (`m`)
* **Fix**: The firmware removes `device_class: distance` to prevent Home Assistant from auto-converting units. If Home Assistant cached `ft` from an older install, open the `Pellet Distance` entity in Home Assistant -> **Gear Icon ⚙️** -> **Unit of measurement** -> select **`m`** (or **`cm`**).

## 4. Changing Home Wi-Fi Router Without Opening the Junction Box
* If the Wemos D1 Mini cannot reach your Wi-Fi network for 60 seconds, it automatically broadcasts a fallback hotspot named **`D1 Livello Pellet Hotspot`** (password: `d1-livello-pellet`).
* Connect with your phone to configure the new Wi-Fi credentials via the Captive Portal without opening the stove enclosure!

## 5. Remote OTA Recovery Without Opening the Enclosure
* If a custom update behaves unexpectedly, trigger **`Restart (Safe Mode)`** from Home Assistant to boot directly into ESPHome Safe Mode and flash a known-good OTA image.

