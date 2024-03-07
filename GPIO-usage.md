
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

