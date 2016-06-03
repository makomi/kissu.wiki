## General Project Ideas

### Goals
* as simple and easy to understand as possible
* well documented
* grow this into a useful SDK and then into an RTOS

### Technical Goals
* gain and offset calibration capability
* use hardware abstraction
* make it possible to run/ simulate applications on the development machine
* version information via UART at startup
* command line interface via UART
  * output current configuration
  * set configuration parameters
* bootloader for encrypted firmware images

### Tools to Use
* use doxygen
* use a build system: buildpp, SCons, make, ...
* manage multiple configurations, applications, MCUs, boards, ...
* use tests: unit, integration, functional
* use a test harness: cpputest, ...
* use static analysis: [list of tools](https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis#C.2C_C.2B.2B)


## Application: `adc-tiny`
### Description
The "Wattuino Nanite 841" board comes with an ATtiny841 and is extremely small.
The first application will be to use it as a cheap external ADC:
It will convert analog voltage signals to raw digital ADC values and transmit them via SPI to a Raspberry Pi.

### Requirements
Configuration:
* select active ADC channels: 1..12 (12)
* set ADC resolution: 10..14 bit (12)
* ...?

### Data Sheets
ATtiny841: ...


## Roadmap
### v0.1 SDK: basic decisions
- [ ] define and document adc-tiny requirements
- [ ] hardware abstraction details
  - [ ] folder structure
  - [ ] interfaces
- [ ] build system
- [ ] configuration management

### v0.2 SDK: basic setup
- [ ] setup build system
- [ ] folder structure
- [ ] minimal hardware abstraction implementation

### v0.3 SDK: implementation of basic drivers
- [ ] UART (great for debugging)
- [ ] ADC
- [ ] SPI
- [ ] timer?

### v1.0 adc-tiny: minimal functionality
- [ ] hardcoded configuration (set at compile time)
- [ ] ... more details as soon as the requirements are set
