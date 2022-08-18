The Fokoos Smart is, when it comes to hardware and software, fairly similar to the Fokoos Odin-5 F3 printer. They are both:
- FDM printers
- i3-style bedslingers
- Almost the same case construction
- The same aluminum extrusion profiles are used
- V-rollers for the X- and Z-axis
- Two lead screws for the Z-axis
- Ribbon connectors between mainboard and the extruder
- Marlin 2 firmware

The main differences are that the Smart has:
- An MK8 nozzle instead of the Volcano
- Custom Fokoos mainboard instead of [Makerbase Robin Nano v1.2](https://github.com/makerbase-mks/MKS-Robin-Nano-V1.X)
- STM32F4 instead of a STM32F1 microprocessor (?)
- TMC2209 UART drivers instead of TMC2208 Standalone
- A separate microprocessor with a camera, wifi and LED for remote control, OTA and timelapses/video
- One stepper motor for the Z-axis with a syncing belt instead of two steppers

Common to these printers are the following subjects:
- [[Odin/Getting Started]]
- [[Odin/Troubleshooting]]
- [[Odin/Hardware]]
- [[Odin/Software]]