The SoC used by the evcrf-v2 is this:

![esp32-pico-d4-pinout](https://github.com/iordic/EvilCrowRF-V2/assets/18122773/ac960ecf-d313-4946-b4c6-c7e894e8cd23)

And according to the code and hardware observation these are the pins by use:

| GPIO | Use                 | Description                                | 
|:----:|:--------------------|:-------------------------------------------|
|   0  | Seems unused        | At ecrfv2 it has a track                   |
|   2  | **GDO0** - Module 1 | CC1101 pin to transmit (tx)                |
|   4  | **GDO2** - Module 1 | CC1101 pin to receive (rx)                 |
|   5  | **CS** - Module 1   | Chip selection on CC1101                   |
|  12  | **MISO** - HSPI     | SPI bus for CC1101 & NRF24 modules         |
|  13  | **MOSI** - HSPI     | SPI bus for CC1101 & NRF24 modules         |
|  14  | **CLK** - HSPI      | Clock - SPI bus for CC1101 & NRF24 modules |
|  15  | **CS** - NRF24L01   | Chip selection on NRF24                    |
|  16  | Not used            | Can't be used, only for embedded flash     |
|  17  | Not used            | Can't be used, only for embedded flash     |
|  18  | **CLK** - microSD   | VSPI bus is used for SD card only          |
|  19  | **MISO** - microSD  | VSPI bus is used for SD card only          |
|  21  | Free                |                                            |
|  22  | **CS** - microSD    | Chip selection on SD card                  |
|  23  | **MOSI** - microSD  | VSPI bus is used for SD card only          |
|  25  | **GDO0** - Module 2 | CC1101 pin to transmit (tx)                |
|  26  | **GDO2** - Module 2 | CC1101 pin to receive (rx)                 |
|  27  | **CS** - Module 2   | Chip selection on CC1101                   |
|  32  | Led                 | Board soldered led                         |
|  33  | **CE** - NRF24L01   | Chip enable on NRF24                       |
|  34  | Button 1            |                                            |
|  35  | Button 2            |                                            |


Some people wants to add something to the device like displays or sensors. if you see the table above, almost every
gpio are in use.

## Modifications
⚠️ **All of these modifications requires (ninja) soldering skills.** Removing components might require hot-air station and a lot of care.
### 1. Add another HSPI module

You can use **gpio 21** to act as Chip Select with HSPI (used by other modules). There are displays that
uses spi instead of i2c and could be a good choice.

Soldering to gpio21 could be a bit complicated:

![imagen](https://github.com/iordic/EvilCrowRF-V2/assets/18122773/3782b7b5-6434-4682-adab-c55b2da0a76f)

Then, you'll have to solder wires to HSPI pins. You can use the cc1101 pads to make it easy. Here you have a guide:

![imagen](https://github.com/iordic/EvilCrowRF-V2/assets/18122773/32379f54-0ac5-4462-bef5-0fe4fe867a61)

### 2. Create I2C port
Assuming that you have only **gpio 21** you maybe need to unsolder another components first, since i2c needs two wires (sda & scl).

ESP32 use i2c on pins 21 & 22. While they are in use, ESP32 can use another two gpios for i2c by declaring at code.
Assuming that, you have this options:

* Desolder NRF24 and use extra GPIOs 15 and 33. Current firmware is not using this module, neither other popular firmwares.
  But future is uncertain...
* Desolder LED1 and attach a wire to this pad:

![imagen](https://github.com/iordic/EvilCrowRF-V2/assets/18122773/0cb8b43a-6160-475e-a8f4-5c155e447282)

* Desolder any of the 2 buttons and its resistor. Attach a wire to one of these pads:

![imagen](https://github.com/iordic/EvilCrowRF-V2/assets/18122773/b51c5212-dbb9-4513-af42-2dc2d39abd58)
  
⚠️ Not recommended desoldering button 2: oficial firmware's code turns esp32 to deep sleep when it's pressed at boot time. The two
   buttons have pull-up resistors, removing these it's seen as you are pushing the buttons.


