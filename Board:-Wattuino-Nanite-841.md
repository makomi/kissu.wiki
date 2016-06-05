| Board | Supplier | MCU | Radio | Family | Vendor |
|-------|----------|-----|-------|--------|--------|
| Wattuino Nanite 841| [Watterott](http://www.watterott.com/en/Wattuino-Nanite841) | ATtiny841 | n/a | [tinyAVR](Family%3A-tinyAVR) | Atmel |


### Hardware
![Wattuino Nanite841](https://github.com/watterott/wattuino/raw/master/hardware/Wattuino-Nanite841_v10.jpg)

* MCU
  * Atmel AVR ATtiny841
  * 8 MHz via internal clock
* PCB
  * designer: [Tim Böscke](https://github.com/cpldcpu/)
  * size: 24.13mm x 10.16mm
  * 14-pin DIP that is pin-compatible with the ATtiny841 14-pin SOIC package
  * Micro-USB connector for programming and communication
* USB Bootloader
  * [Micronucleus](https://github.com/micronucleus/micronucleus)
  * compatible with [Arduino IDE](https://github.com/watterott/wattuino/tree/master/software/Arduino#watterott-board-support-package) (bootloader started via reset button)
* shop: [Wattuino Nanite 841](http://www.watterott.com/en/Wattuino-Nanite841)
* source: [watterott/wattuino](https://github.com/watterott/wattuino)

### MCU
| MCU 		| ATtiny841 |
|:------------- |:--------------------- |
| Family	| tinyAVR |
| Vendor	| Atmel |
| Flash		| 8KB |
| EEPROM	| 512B |
| RAM		| 512B |
| Frequency	| 1MHz .. 16MHz |
| FPU		| no |
| Timers	| 3 (1x 8bit, 2x 16bit)	|
| ADCs		| 1x 10bit: 5 int. and 12 ext. channels |
| UARTs		| 2 |
| SPIs		| 1 |
| I2Cs		| 1 |
| Vcc		| 1.7V .. 5.5V			|
| Datasheet 	| [complete](http://www.atmel.com/Images/Atmel-8495-8-bit-AVR-Microcontrollers-ATtiny441-ATtiny841_Datasheet.pdf), [summary](http://www.atmel.com/Images/Atmel-8495-8-bit-AVR-Microcontrollers-ATtiny441-ATtiny841_Datasheet-Summary.pdf) |
| Reference Manual | ... |
| Programming Manual | ... |
| Board Manual	| ... |

### Pin Mapping
...

### User Interface
no LEDs or buttons besides the reset button