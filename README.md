# MagTag Weather Station: offline PM2.5 and BME280 monitor

A standalone **CircuitPython weather station for the Adafruit MagTag**. It shows
fine-dust air quality (PM2.5), temperature, humidity and air pressure on the MagTag's
296 × 128 e-paper display, and keeps seven days of history.

It works offline. It needs no computer, Wi-Fi, cloud account or passwords once it has its own power.

<a href="display-preview.png"><img src="display-preview.png" width="420" alt="Twelve preview screens in two columns: the home screen with large temperature and PM2.5 numbers, graphs, measurements, device status, a previous session, and an alert"></a>

*Preview of the screens, made on a computer with invented readings. It is not a photo, and the small text is only close to the real font. Select it to see it full size.*

> [!NOTE]
> The air quality index (AQI), forecast and battery figures are estimates. They are not official air quality alerts or medical warnings, and nothing here protects a battery from running too low.

## What you need

- **Adafruit MagTag**
- **BME280** sensor for temperature, humidity and pressure, with an I²C connection
- **PM2.5 sensor** that works with `adafruit_pm25.i2c`
- **Power:** a battery or another independent supply. The battery estimate is set up for a 2200 mAh, 3.7 V ICR 18650 cell
- **CircuitPython 7.1.1,** the tested version

## Wiring

Both sensors share the MagTag's I²C bus, which is on its STEMMA QT connector. Connect them with the power off.

| MagTag STEMMA QT | Both sensors |
| --- | --- |
| **GND** | GND |
| **3.3 V** | Power input |
| **SDA** | SDA |
| **SCL** | SCL |

Check that your PM2.5 board accepts 3.3 V before you connect it. The BME280 can use address `0x77` or `0x76`; the program tries both.

For batteries and chargers, read [battery operation and limitations](docs/battery.md) first.

## Installation

1. Install CircuitPython on the MagTag. If you already have a working 7.1.1 setup, keep its `lib/` folder.
2. From the matching [Adafruit library bundle](https://github.com/adafruit/Adafruit_CircuitPython_Bundle), copy these into `lib/`, with everything they depend on: `adafruit_magtag`, `adafruit_bme280`, `adafruit_pm25`, `adafruit_display_text` and `adafruit_bitmap_font`. Compiled libraries must match your CircuitPython version. They are not included here.
3. Set your elevation in [weather_config.py](weather_config.py). The supplied `ELEVATION_M`, 1609 m, is for the original site, and a wrong value makes the pressure reading wrong. You can set sensor calibration there too.
4. Copy `code.py`, `boot.py`, every `weather_*.py` file and the `fonts/` folder to the `CIRCUITPY` drive.
5. Eject the drive safely, then press reset without holding any button. The station starts logging.

**To change files later, hold D while you press reset.** In normal use the MagTag saves its own data, so your computer sees a read-only drive.

The [deployment helper](docs/operation.md#deployment-helper) can back up the board, copy the files and verify them for you.

## Buttons

| Button | Tap | Hold for 1.2 seconds |
| --- | --- | --- |
| **A** | Open graphs, or next measurement | |
| **B** | Open graphs, or next time range | |
| **C** | LED brightness (off to start with) | Switch °F and °C |
| **D** | Next page | Home |

## If something goes wrong

| What you see | What to do |
| --- | --- |
| **The drive is read-only** | Hold D while you press reset |
| **`SETTINGS ERROR`** | Fix the listed values in `weather_config.py`, in editing mode |
| **`--` instead of a reading** | Check that sensor's cable. The station tries again every 30 seconds, and the Diagnostics page counts the errors |
| **AQI shows `WAIT`** | Wait. It needs two usable hours out of the last three completed hours |
| **AQI shows `OFF`** | The PM2.5 sensor has no current reading. Check its cable |
| **It keeps restarting** | Open `last-crash.txt` on the drive. It holds the last error |
| **Old readings moved to "Previous session"** | This is normal after a reset, because the clock restarts too |

## What it does

- **Home screen:** large temperature and PM2.5 numbers, two twelve-hour trends, humidity,
  dew point, pressure, estimated AQI, the age of each sensor's reading, and power status.
  Voltage is on the Measurements page.
- **Seven-day history:** a reading every minute, and six graph ranges from 1 hour to 1 week.
  Missing data stays visible as gaps, and short peaks are kept.
- **Weather figures:** five-minute PM2.5 average, three-hour pressure change, and a
  simple pressure forecast (the Zambretti method).
- **Estimated NowCast AQI:** uses completed hours and checks that enough readings exist.
  It works without a set clock.
- **Battery estimate:** an approximate percentage and a cautious guess at the time left.
- **Alerts:** a high-contrast banner that you can see with the LEDs off.
- **Safe storage:** two alternating save files with CRC32 checks, so an interrupted save
  doesn't lose the previous one. Display preferences are saved too.
- **Recovery:** each sensor retries by itself, a watchdog restarts a stuck program, a crash
  leaves a short report, and a display that stays busy or keeps failing triggers a restart.

[Operation and deployment](docs/operation.md) explains the settings, display codes and alert levels.

## Validation and development

**444 desktop tests passed for v4.2.2.** Earlier hardware checks included 63 on-board
calculation checks. A 21-day software replay covers outages, buffer wrap, alerts and
restart recovery. An on-board test saved and restored all 10,080 samples; the longest
save step measured 0.732 seconds.

Battery life, unplugged use and sensor accuracy have not been measured. See the
[validation notes](docs/validation.md) for scope and limits.

```sh
python -m pip install -r requirements-dev.txt
python tools/validate.py
python tools/replay_weather.py --days 21 --output replay-results.json
```

Use Python 3.10+ for the desktop tools. Device source keeps to Python 3.7 syntax.

See the [changelog](CHANGELOG.md) for what changed in each version.

## License

[MIT license](LICENSE). The unmodified League Spartan bitmap fonts keep their separate
[SIL Open Font License](fonts/leaguespartan.license).
