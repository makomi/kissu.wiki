**v0.0 SDK: basic decisions**
- [X] license: [LGPL v2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)
- [ ] build system: [GNU Make](https://www.gnu.org/software/make/), GNU Build System aka Autotools, CMake, buildpp, SCons, ...
- [ ] configuration management
- [X] coding standard: [C99](http://www.open-std.org/jtc1/sc22/WG14/www/docs/n1256.pdf)
- [X] [return values](Coding-Conventions#return-values)
- [ ] define [adc-tiny](App%3A-adc-tiny) requirements
- [ ] architecture
  - [ ] hardware abstraction: folder structure, interfaces
  - [ ] modules
- [ ] README file

**v0.1 SDK: basic setup**
- [ ] setup basic architecture
- [ ] setup build system
- [ ] basic GPIO driver
- [ ] basic timer
- [ ] hello world: blinking LED

**v0.2 SDK: implementation of basic drivers**
- [ ] UART (great for debugging)
- [ ] ADC
- [ ] SPI
- [ ] basic unit and functional tests

**v1.0 `adc-tiny` application: minimal functionality**
- [ ] hardcoded configuration (set at compile time)
- [ ] ... more details as soon as the requirements are set

