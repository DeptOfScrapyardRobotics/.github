# Dept. of Scrapyard Robotics

**Chip drivers for PHP: displays, sensors, inputs and LEDs, driven over I2C, SPI, UART and plain pins.**

Each repository here drives one chip or one family of chips through the [ScrapyardIO framework](https://github.com/ScrapyardIO/framework). A driver knows the chip's registers and timing; ScrapyardIO and an adapter carry the bytes, so the same driver works on a Raspberry Pi's own bus and on a USB board plugged into a laptop.

## Using a driver

In a [Venusian](https://github.com/VenusianPHP) application with ScrapyardIO and an [adapter](https://github.com/microscrap) installed:

```shell
composer require dept-of-scrapyard-robotics/ssd1306
```

Each driver's README covers wiring and configuration, and several have fuller guides in the [documentation](https://venusian.projectsaturnstudios.com/docs/ecosystem/dept-of-scrapyard-robotics/ssd1306/overview).

## The drivers

**Line** is the ScrapyardIO release line a driver is written against. A driver needs that line of the framework.

**Displays**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [SSD1306](https://github.com/DeptOfScrapyardRobotics/SSD1306) | Monochrome OLED | I2C, SPI | `dept-of-scrapyard-robotics/ssd1306` | 0.12 |
| [ST77xx](https://github.com/DeptOfScrapyardRobotics/ST77xx) | TFT LCD family | SPI | `dept-of-scrapyard-robotics/st77xx` | 0.12 |
| [GC9A01](https://github.com/DeptOfScrapyardRobotics/GC9A01) | Round TFT LCD | SPI | `dept-of-scrapyard-robotics/gc9a01` | 0.12 |
| [SH1106](https://github.com/DeptOfScrapyardRobotics/SH1106) | Monochrome OLED | I2C | `dept-of-scrapyard-robotics/sh1106` | 0.10 |
| [SSD1680](https://github.com/DeptOfScrapyardRobotics/SSD1680) | eInk | SPI | `dept-of-scrapyard-robotics/ssd1680` | 0.10 |
| [JD79661](https://github.com/DeptOfScrapyardRobotics/JD79661) | ePaper | SPI | `dept-of-scrapyard-robotics/jd79661` | 0.10 |
| [Spectra 6](https://github.com/DeptOfScrapyardRobotics/Spectra6) | Colour ePaper | SPI | `dept-of-scrapyard-robotics/spectra6` | 0.10 |

**Motion and magnetism**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [ADXL34x](https://github.com/DeptOfScrapyardRobotics/ADXL34x) | Accelerometer family | I2C, SPI | `dept-of-scrapyard-robotics/adxl34x` | 0.12 |
| [LIS3DH, LIS3DSH](https://github.com/DeptOfScrapyardRobotics/LIS3Dx) | Accelerometers | I2C, SPI | `dept-of-scrapyard-robotics/lis3dx` | 0.7 |
| [MSA301, MSA311](https://github.com/DeptOfScrapyardRobotics/MSA311) | Accelerometers | I2C | `dept-of-scrapyard-robotics/msa311` | 0.7 |
| [LIS3MDL](https://github.com/DeptOfScrapyardRobotics/lis3mdl) | Magnetometer | I2C, SPI | `dept-of-scrapyard-robotics/lis3mdl` | 0.7 |
| [TLV493D](https://github.com/DeptOfScrapyardRobotics/tlv493d) | 3-axis magnetometer | I2C | `dept-of-scrapyard-robotics/tlv493d` | 0.7 |

**Environment and light**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [AHT family](https://github.com/DeptOfScrapyardRobotics/AHTx0) | Temperature and humidity | I2C | `dept-of-scrapyard-robotics/ahtx0` | 0.12 |
| [Bosch BMP](https://github.com/DeptOfScrapyardRobotics/BMP) | Barometric pressure | I2C | `dept-of-scrapyard-robotics/bmp` | 0.7 |
| [VEML7700](https://github.com/DeptOfScrapyardRobotics/VEML7700) | Ambient light | I2C | `dept-of-scrapyard-robotics/veml7000` | 0.4 |

**Distance and position**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [GPS modules](https://github.com/DeptOfScrapyardRobotics/gps) | Generic serial GPS | UART | `dept-of-scrapyard-robotics/gps` | 0.12 |
| [VL6180X](https://github.com/DeptOfScrapyardRobotics/VL6180X) | Time-of-flight | I2C | `dept-of-scrapyard-robotics/vl6180x` | 0.10 |
| [VL53L0X](https://github.com/DeptOfScrapyardRobotics/VL53Lxx) | Time-of-flight | I2C | `dept-of-scrapyard-robotics/vl53lxx` | 0.7 |
| [HC-SR04](https://github.com/DeptOfScrapyardRobotics/HC-SR04) | Ultrasonic | Digital pins | `dept-of-scrapyard-robotics/hc-sr04` | 0.6 |
| [TF-Luna](https://github.com/DeptOfScrapyardRobotics/TF-Luna) | Single-point LiDAR | UART, I2C | `dept-of-scrapyard-robotics/tf-luna` | 0.6 |

**Input**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [Adafruit Mini I2C Gamepad](https://github.com/DeptOfScrapyardRobotics/seesaw-mini-gamepad) | Gamepad | I2C | `dept-of-scrapyard-robotics/seesaw-mini-gamepad` | 0.10 |
| [Wii, NES and SNES Classic controllers](https://github.com/DeptOfScrapyardRobotics/wii-connector) | Controllers and nunchucks | I2C | `dept-of-scrapyard-robotics/wii-connector` | 0.10 |
| [Adafruit NeoSlider](https://github.com/DeptOfScrapyardRobotics/seesaw-neo-slider) | Slide potentiometer | I2C | `dept-of-scrapyard-robotics/seesaw-neo-slider` | 0.7 |

**LEDs**

| Chip | Kind | Bus | Package | Line |
|---|---|---|---|---|
| [WS281x, SK6812](https://github.com/DeptOfScrapyardRobotics/ws281x) | Addressable LEDs | SPI | `dept-of-scrapyard-robotics/ws281x` | 0.7 |

## Writing one

A driver is a small package: [writing a chip driver](https://venusian.projectsaturnstudios.com/docs/scrapyard-io/digging-deeper/writing-a-chip-driver) walks through it, and any `0.12` driver above is a working example.

## Where this sits

```
php-io-extensions             ext-posi, ext-chardev, ext-gpiod, ext-drm, ext-ftdi: 1:1 kernel and library calls
  → microscrap                scrapyard-linux and scrapyard-ftdi: the drivers for real hardware
    → ScrapyardIO             the framework: protocol managers, transports, circuits
      → DeptOfScrapyardRobotics   chip drivers
```

## Part of VenusianScrapyard

VenusianScrapyard is one PHP ecosystem for building software that isn't a website: desktop applications, games, embedded devices and AI tooling. It is spread over several organizations, each holding one layer.

**Framework**

- [VenusianPHP](https://github.com/VenusianPHP): the framework, its visual output, widget, web server and game engine packages, the installer and build tooling, and the docs
- [venusian-voyager](https://github.com/venusian-voyager): the framework's components, one read-only repository each
- [venusian-surface](https://github.com/venusian-surface): the visual output components, one read-only repository each
- [venusian-mariner](https://github.com/venusian-mariner): the web server's components, one read-only repository each
- [jovian-packages](https://github.com/jovian-packages): drivers that plug windowing toolkits, rendering engines, fonts, audio and video into the framework

**Hardware**

- [ScrapyardIO](https://github.com/ScrapyardIO): the GPIO framework: I2C, SPI, UART, digital pins and PWM behind one API
- [general-purpose-io](https://github.com/general-purpose-io): the GPIO framework's components, as `gpio/*` packages
- [microscrap](https://github.com/microscrap): adapters that connect the GPIO framework to real hardware
- [DeptOfScrapyardRobotics](https://github.com/DeptOfScrapyardRobotics): chip drivers for displays, sensors, inputs and LEDs ← you are here

**AI**

- [superconductor-mcp](https://github.com/superconductor-mcp): Model Context Protocol servers and clients for Venusian applications
- [superconductor-fabricate](https://github.com/superconductor-fabricate): Superconductor's components, one read-only repository each

**Native extensions**

- [php-io-extensions](https://github.com/php-io-extensions): PHP extensions that bind C libraries and kernel interfaces 1:1, usable with or without the framework

**Applications**

- [venusian-scrapyard-presents](https://github.com/venusian-scrapyard-presents): applications built with all of the above: Stargazer, Tetriminos and MCP Inspector

Documentation for all of it is at [venusian.projectsaturnstudios.com/docs](https://venusian.projectsaturnstudios.com/docs).
