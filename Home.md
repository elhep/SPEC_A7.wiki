Welcome to the SPEC_A7 wiki!

The SPEC-A7 is versatile low cost White Rabbit node. It can operate in following scenarios:

- stand alone unit enclosed in aluminium box with basic functionality (just PPS, 10MHz and trigger outputs) - low cost version
- stand alone unit enclosed in aluminium box with extended functionality (additional 10MHz-6GHz RF output, Grand Master functionality)
- stand alone unit enclosed in aluminium box with management interface (via RJ45 and SFP; embedded Linux)
- as a network card with PTM support; SPEC-A7 works as standard Linux Network Interface Controller (NIC)
- as a mezzanine for Sinara reference clock card ([Wenzel_ref](https://github.com/sinara-hw/Wenzel_ref)
)
Module features:
- dual SFP - WR node, WR Grand Master, WR switch mode
- PPS, 10MHz/TRIG outputs in default configuration
- PPS, 10MHz inputs in extended configuration
- programmable 10MHz-6GHz RF output
- PPS and  TRIG outputs with low jitter option - FPGA output is re-synced to main VCXO and external delay line is used for fine tuning
- Time of a Day (TOD) IN/OUT available using mmcx to SMA pigtails
- Linux NIC with Precision Time Measurement (PTM) support over PCI Express
- firmware compatible with CUTE-A7 (full pin-to-pin compatibility) - no NIC support
- dedicated firmware written using Litex with NIC and PTM functionality
- power supply - via PCI Express connector and DC Jack barrel connector - 6..12V DC
- passive cooling
- 64Mbit PSRAM
- USB-C interface providing access to JTAG, serial console, I2C


Management mezzanine features:
- Linux SOM (imx93) running services line VPN, routing between WR and external RJ45/SFP interfaces, SNMP
- Management interfaces via RJ45 (10/100/1000) and SFP(100/1000)
- remote board management and monitoring




NIC version
![](https://private-user-images.githubusercontent.com/4325054/338520704-f1990e33-8e23-416d-8ac3-0d13dd6b5f3e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTgwOTgxNTUsIm5iZiI6MTcxODA5Nzg1NSwicGF0aCI6Ii80MzI1MDU0LzMzODUyMDcwNC1mMTk5MGUzMy04ZTIzLTQxNmQtOGFjMy0wZDEzZGQ2YjVmM2UucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDYxMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA2MTFUMDkyNDE1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZjhiZTRhYzAyZWM4NjI4OGU0ZWYwZTkwZjU2ZjMyYTQyZGM4Yzk2MDdmNzdiNzY0ODgyNTE1OTkxZjQ5ZDc5OCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.DZok_IGuKvelOiSphi7xtSv79M3x_t8fve-yOMbMLxI)

Stand-alone version with management module
![](https://private-user-images.githubusercontent.com/4325054/338529631-90a8e7e2-30b9-459e-876f-85c11760e837.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTgwOTk0NDksIm5iZiI6MTcxODA5OTE0OSwicGF0aCI6Ii80MzI1MDU0LzMzODUyOTYzMS05MGE4ZTdlMi0zMGI5LTQ1OWUtODc2Zi04NWMxMTc2MGU4MzcucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDYxMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA2MTFUMDk0NTQ5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZjQzY2FmYmQxYzY5N2QxODBjNzU1ZDY4NjMyNTk3MzZlYTc5YmJjYWFmMWY1ZjgxMWY0MGZjYzI2YWRiNTk2NiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.x5khjVWoCvMKH_AX55gHhCD5j5OPBc_spaW89HfyBF8)

