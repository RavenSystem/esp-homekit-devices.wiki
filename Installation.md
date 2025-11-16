# Requisites

To use HAA firmware, it is necessary a [compatible chip](https://www.espressif.com/en/products/socs), enough flash storage, and download needed **FullHAABoot** file from [Official HAA Repo](https://github.com/RavenSystem/haa/releases/latest):

| Chip Type                                                          | Crystal Freq | Storage | File
|:-------------------------------------------------------------------|:------------:|:-------:|:-------
| [ESP8266](https://www.espressif.com/en/products/socs/esp8266)      | 26MHz | 1MB | [fullhaaboot.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot.bin)
| [ESP32](https://www.espressif.com/en/products/socs/esp32)          | 40MHz | 2MB | [fullhaaboot_esp32.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32.bin)
| [ESP32 1-Core](https://www.espressif.com/en/products/socs/esp32)   | 40MHz | 2MB | [fullhaaboot_esp32_1.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32_1.bin)
| [ESP32 C2](https://www.espressif.com/en/products/socs/esp32-c2)    | 40MHz | 2MB | [fullhaaboot_esp32c2.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c2.bin)
| [ESP32 C2](https://www.espressif.com/en/products/socs/esp32-c2)    | 26MHz | 2MB | [fullhaaboot_esp32c2_26.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c2_26.bin)
| [ESP32 C3](https://www.espressif.com/en/products/socs/esp32-c3)    | 40MHz | 2MB | [fullhaaboot_ep32c3.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c3.bin)
| [ESP32 C5](https://www.espressif.com/en/products/socs/esp32-c5)    | 40MHz | 2MB | [fullhaaboot_ep32c5.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c5.bin)
| [ESP32 C6](https://www.espressif.com/en/products/socs/esp32-c6)    | 40MHz | 2MB | [fullhaaboot_esp32c6.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c6.bin)
| [ESP32 C61](https://www.espressif.com/en/products/socs/esp32-c61)  | 40MHz | 2MB | [fullhaaboot_ep32c61.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c61.bin)
| [ESP32 S2](https://www.espressif.com/en/products/socs/esp32-s2)    | 40MHz | 2MB | [fullhaaboot_esp32s2.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32s2.bin)
| [ESP32 S3](https://www.espressif.com/en/products/socs/esp32-s3)    | 40MHz | 2MB | [fullhaaboot_esp32s3.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32s3.bin)

[ESP Chips Comparative Table](esp-chips)

In order to install it, [ESPTool](https://github.com/espressif/esptool) must be installed in your system. [Installation on macOS](install-esptool-on-macos)

# Installing HAA

**[Alternative Third-Party Installation Tools](#third-party-installation-tools)**

1. Connect your device to your FTDI adapter in flash-mode, connecting GPIO-0 (ESP8266, ESP32, ESP32-S) or GPIO-9 (ESP32-C) to GND or holding down device button while connecting if it uses GPIO-0 or GPIO-9.

- TX -> RX
- RX -> TX
- VCC -> 3V3
- GND -> GND
- GPIO-0/9 -> GND

2. If the chip is unknown, use this ESPTool command to know the chip and the right file to flash:

```shell
python3 -m esptool flash_id
```

| Command result | File
|:---------------|:---------------
| `Detecting chip type... ESP8266` | [fullhaaboot.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot.bin)
| `Detecting chip type... ESP32` and `Features: ... Dual Core ...` | [fullhaaboot_esp32.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32.bin)
| `Detecting chip type... ESP32` and `Features: ... Single Core ...` | [fullhaaboot_esp32_1.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32_1.bin)
| `Detecting chip type... ESP32-C2` and `Crystal is 40MHz` | [fullhaaboot_esp32c2.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c2.bin)
| `Detecting chip type... ESP32-C2` and `Crystal is 26MHz` | [fullhaaboot_esp32c2_26.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c2_26.bin)
| `Detecting chip type... ESP32-C3` | [fullhaaboot_ep32c3.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c3.bin)
| `Detecting chip type... ESP32-C6` | [fullhaaboot_esp32c6.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32c6.bin)
| `Detecting chip type... ESP32-S2` | [fullhaaboot_esp32s2.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32s2.bin)
| `Detecting chip type... ESP32-S3` | [fullhaaboot_esp32s3.bin](https://github.com/RavenSystem/haa/releases/latest/download/fullhaaboot_esp32s3.bin)

3. (Optional) Create a backup of the current device firmware:

```shell
python3 -m esptool read_flash 0x0 0xN00000 backup.bin
```

Where `N` is the device flash size, in MB (Megabytes).

4. Use ESPTool to flash it in your device:

- For ESP8266 chips:
    Flash the new firmware with SPI DOUT mode (most compatible):

    ```shell
    python3 -m esptool erase_flash
    python3 -m esptool -b 115200 --before=default_reset --after=hard_reset write_flash -fs 1MB -fm dout 0x0 fullhaaboot.bin
    ```

- For ESP32, ESP32-C and ESP32-S chips:
    Use right chip type file.

    ```shell
    python3 -m esptool erase_flash
    python3 -m esptool -b 460800 --before=default_reset --after=hard_reset write_flash -fs 2MB -fm dio 0x0 fullhaaboot_esp32....bin
    ```

**Tip:** in macOS, instead writing the filename `fullhaaboot...bin`, you can drag and drop the file from Finder to Terminal window.

5. You must configure WiFi network, and you can configure your MEPLHAA Script.
**At this step, Some devices need additional power to work, and must be
connected to mains instead USB adapter.**
To configure WiFi settings, device generates its own WiFi in AP mode. You must
connect to it in order to setup your WiFi network. Simply take your iOS device,
go to Setting -> WiFi, and search a SSID with **HAA-** followed of last MAC
address, connect to it, and wait a few seconds until connects.

6. One your device is connected to HAA Wifi, open a web browser (Safari) and type:

```shell
http://192.168.4.1:4567
```

A setup web page appears showing you all configuration options. Configure them 
as your needs and click Save. Remember to configure [SPI Flash mode](setup-mode#spi-flash-mode). 

6. To finish initial setup, click Save button and wait about 10 minutes until
process finish (While installation is working, device doesn't show anything,
and buttons don't work). After that, if you configured a MEPLHAA Script, you will be able to add your accessory to your
HomeKit ecosystem using Home App; if there is not script, device will boot in setup mode.

**_Note:_** _If installation fails, you must start all process again from step 2._

Accessing [Setup mode](setup-mode), you will be able to change configuration or even update 
firmware OTA.

For security reasons, HAA OTA Installer can only install oficial signed firmwares to prevent 
unwanted installations of malicious or hacked files. 

![HAA BOOT Config image](https://raw.githubusercontent.com/RavenSystem/ravensystem-media/master/setup_orange.png)

# Using a custom server for OTA updates

By default, HAA OTA uses GitHub servers to update firmware. If you want, you can
run your own HTTP web server to store and apply HAA updates Over-The-Air and avoid
external connections.

To do it, you must access to web UI Setup and set following info:
- Update Server: Hostname or IP address of your server, followed of path. Ex: mynas/haa_updates
Last lash must **not** be pressent.
- Port: Port used by server. Default: 443.
- HTTPS: If checked, server must use HTTPS with SSL or TLS protocol. Default: yes.

Don't worry about using a non-SSL web server, because all necessary files are signed and
verified by hardcoded public key of firmware.

In your server, you must load all files from:
https://github.com/RavenSystem/haa/releases

# Installing a specific version

Tuning custom server options, it is possible to install a specified version of HAA.

- Update Server: `github.com/RavenSystem/haa/releases/download/<version>`
- Port: `443`
- HTTPS: `Checked`

Where `<version>` is number in format `a.b.c`

Older versions could be incompatible with actual, then you should save a copy of MEPLHAA script
before installing.

# Installing BETA versions

Go to [HAA Beta releases site](https://github.com/RavenSystem/haabeta) and follow instructions 
about how to configure custom server to use BETA versions channel.

# Third-Party Installation Tools

Following software can be use to install HAA firmware. They are developed and
supported by their respective authors. If you have any suggestion or issue,
feel free to contact them in their GitHub repositories.
- [Official Flash Tools for MS Windows](https://www.espressif.com/en/support/download/other-tools)
- [vglucas' HomeKitFlasher Tool (MS Windows)](https://github.com/vglucas/HomeKitFlasher)
- [NodeMCU PyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher)
- [Tuya-Convert OTA Version](https://github.com/ct-Open-Source/tuya-convert/wiki)
- [Sonoff DIY mode](https://github.com/RavenSystem/esp-homekit-devices/issues/1434#issuecomment-849478261)
- **Shelly New Plus, Mini, Pro, Gen3 and Gen4 Devices** (ESP32 & ESP32-C) OTA Version:
  - Install directly HAA using [mgos32toHAA](https://github.com/RavenSystem/mgos32toHAA)
    - [Video with all details](https://www.youtube.com/watch?v=06YHkRkwJE4)
- **Shelly Old Devices** (ESP8266) OTA Version:
  - Install directly HAA using [mgostoHAA](https://github.com/RavenSystem/mgostoHAA)
- **Tasmota to HAA**: Open device IP address in a web browser, go to `Firmware Upgrade` -> `Upgrade by file upload`, and use this file:
  - ESP8266 [tasmota2haa.bin.gz](https://github.com/RavenSystem/haa/releases/latest/download/tasmota2haa.bin.gz) (Keep it compressed)
  - ESP32, ESP32C & ESP32S:
    - You need 2 files: `haaboot_esp32...bin` and `otamain_esp32...bin` from [HAA releases](https://github.com/RavenSystem/haa/releases/latest). Open device IP address in a web browser, go to `Firmware Upgrade -> Upgrade by file upload`, and use first `haaboot_esp32...bin`. If Tasmota firmware is loaded again after reboot, use `otamain_esp32...bin` instead.
    - If Tasmota runs in SafeBoot mode, open device IP address in a web browser, go to `Firmware Upgrade -> Upgrade by file upload`, and use `haaboot_esp32...bin` file. When you do a fresh install of HAA using OTA, remember to do a complete power cycle to reboot all additional hardware of device.

### IMPORTANT: 
Revert to original firmware using OTA is NOT possible from HAA because the lack of reflash boot sector feature and the unavailable free space to code the needed functions. A wired connection is needed.

## Flash Parameters

If you are using a [Third-Party Installation Tool](#third-party-installation-tools), it is important that you use these parameters in order to flash device right:

- ESP8266:

| Parameter    | Value
|:-------------|:----------
| Baudrate     | 115200
| Flash Size   | 1MB (8Mbit)
| Flash Mode   | DOUT (See [SPI Flash Modes Database](flash-modes-database))
| SPI Speed    | 80MHz or 40MHz
| Crystal Freq.| 26MHz
| File         | fullhaaboot.bin at `0x0`

- ESP32, ESP32-C and ESP32-S:

| Parameter    | Value
|:-------------|:----------
| Baudrate     | 460800
| Flash Size   | 2MB (16Mbit)
| Flash Mode   | DIO is the most common (See [SPI Flash Modes Database](flash-modes-database))
| SPI Speed    | 80MHz or 40MHz
| Crystal Freq.| 40MHz or 26MHz (See [Requisites](#requisites))
| File         | fullhaaboot_esp32... type at `0x0`

# HomeKit setup

Once you configure your MEPLHAA script in Home Accessory Architect firmware using
its [Setup Mode](setup-mode), you will can pair your
device with HomeKit.

In your iOS device, open Home App and follow normal steps to add a new accessory.

**QR-Code:**

![HAA](https://raw.githubusercontent.com/RavenSystem/ravensystem-media/master/haa_qrcode.png)

**Normal Code:**

![Pairing code image](https://i.imgur.com/C2FdT39.jpg)

```shell
0218-2017
```

Pairing setup takes about 30 seconds.

**_Note:_** _If pairing fails, you can un-power your device, re-power it, and
start HomeKit setup again (WiFi settings keep configured)._

# Capture Logs

If you want to see UART output to get logs, you can use `screen` command under macOS
and GNU/Linux after connecting your device to computer (non 230VAC):

If you only want to watch the output of the debug logs then use the following
command:

``` shell
screen /dev/<your_device> 115200
```

To capture the debug logs into a text file for further analysis then
use the following command. The logs will be recorded into a file named
`screenlog.0`.

```shell
screen -L /dev/<your_device> 115200
```

To exit screen mode type: `Ctl-a`, `Ctl-k`, and answer 'y'.

## HAA OTA Logs

When device is installing or updating, you can capture logs from HAA OTA directly from your network with this command under macOS and GNU/Linux:

<!-- spellchecker: disable -->
```shell
nc -kulnw0 45678
```
<!-- spellchecker: enable -->
