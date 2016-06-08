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
* SDK: C99, applications: C and C++

### Tools to Use
* use doxygen
* use a build system: buildpp, SCons, make, ...
* manage multiple configurations, applications, MCUs, boards, ...
* use tests: unit, integration, functional
* use a test harness: cpputest, ...
* use static analysis: [list of tools](https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis#C.2C_C.2B.2B)
