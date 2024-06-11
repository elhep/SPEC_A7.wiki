Welcome to the SPEC_A7 wiki!

The SPEC-A7 is versatile low cost White Rabbit node. It can operate in following scenarios:

- stand alone unit enclosed in aluminium box with basic functionality (just PPS, 10MHz and trigger outputs) - low cost version
- stand alone unit enclosed in aluminium box with extended functionality (additional 10MHz-6GHz RF output, Grand Master functionality)
- stand alone unit enclosed in aluminium box with management interface (via RJ45 and SFP; embedded Linux)
- as a network card with PTM support; SPEC-A7 works as standard Linux Network Interface Controller (NIC)
- as a mezzanine for Sinara reference clock card ([Wenzel_ref](https://github.com/sinara-hw/Wenzel_ref))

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
![](https://private-user-images.githubusercontent.com/4325054/338561041-17ebce12-f5c6-4f86-a47b-8409aa523bfe.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTgxMDUyMjksIm5iZiI6MTcxODEwNDkyOSwicGF0aCI6Ii80MzI1MDU0LzMzODU2MTA0MS0xN2ViY2UxMi1mNWM2LTRmODYtYTQ3Yi04NDA5YWE1MjNiZmUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDYxMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA2MTFUMTEyMjA5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MDlhNGM2YTY3ZmMyN2VjNzNjMzYwMTM5NDE0MmE3N2Q0MjcyZGMxNGQzMDQ5ZWQ1MmM0NWM5ZGIyMTJmYjQwNyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.l3tASUIg0wQIaxU6fb2NuRI0pMDBv9F9Mqmktu-Q-q8)

Rack-mount quad SPEC-A7
![](https://private-user-images.githubusercontent.com/4325054/338554378-00d38ee1-b0a1-4221-af30-ce6633eee509.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTgxMDM3OTEsIm5iZiI6MTcxODEwMzQ5MSwicGF0aCI6Ii80MzI1MDU0LzMzODU1NDM3OC0wMGQzOGVlMS1iMGExLTQyMjEtYWYzMC1jZTY2MzNlZWU1MDkucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDYxMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA2MTFUMTA1ODExWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NmZiYWQ3ZmQyMmE4YTNlNDFkOGIzOGM4YTdkODNlZjZlYzAzZjIwNzI4MDQ2OWNmNjlkMzk4ZTkxMDNkYTFiZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.pPQGcbgao_hkV8m_s9a3kSdeeVG5z0wKchrqNh4Ses0)