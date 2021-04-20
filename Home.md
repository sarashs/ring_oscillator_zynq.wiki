This document provides complete description of various aspects of this design for researchers who want to reproduce and/or alter it in any way. The following aspects of the hardware and driver are covered:

- [Circuit modules (IPs)](https://github.com/sarashs/ring_oscillator_zynq/wiki/Circuit-Modules)
  - Ring Oscillator (RO) IP
  - Bias Temperature Instability sensor (BTI) IP
  - Heater IP 
- [Software and examples](https://github.com/sarashs/ring_oscillator_zynq/wiki/Software-and-examples)
  - TestChip class
  - Measurement and sampling
  - Heating and temperature control
- [Utility codes](https://github.com/sarashs/ring_oscillator_zynq/wiki/Utility-Code)

Users who just want to embed this design on a chip and use it can skip to software and examples and start their experiments and measurements. Others (I assume most) who want to alter the design should read through the next pages.

This design uses [PYNQ](http://www.pynq.io/) platform and resources. Consult their [documentation](https://pynq.readthedocs.io/) before going any further. As per their most recent documentation, you will need a **bitstream file** `.bit` and a **hardware handout file** `.hwh` both of which are given in our repo `RO.bit/.hwh`