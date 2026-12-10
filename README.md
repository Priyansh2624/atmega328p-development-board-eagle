# ATmega328P development board in Autodesk EAGLE

A two-layer, through-hole PCB built around the DIP-28 ATmega328P. The design brings 17 microcontroller I/O pins to three expansion headers and includes a 7805-based power supply, an external crystal footprint, a reset pushbutton, three GPIO-controlled LEDs, and a six-pin AVR programming header.

![ATmega328P PCB layout](docs/images/layout.png)

## Circuit operation

| Section | How it works |
| --- | --- |
| Input and regulation | SL1 feeds a bridge formed by four 1N4004 diodes. C1 (1 mF, or 1000 µF) filters the rectified rail before IC1, a 7805T nominal 5 V regulator. SL2 exposes VCC on pin 1 and ground on pin 2. LED1 and R1 indicate the presence of the regulated rail. |
| Microcontroller supply | U1 pins 7 (VCC), 20 (AVCC), and 21 (AREF) share VCC. Pins 8 and 22 connect to ground. The direct AREF connection matters when selecting an ADC reference. |
| Clock and reset | Y1 connects between XTAL1 and XTAL2. C2 and C3 connect the crystal terminals to ground. Pressing S1 grounds RESET, which is also available at ISP1. |
| User LEDs | Each GPIO drives a series resistor and LED to ground. PD5 drives LED2 through R3, PD6 drives LED4 through R2, and PD7 drives LED3 through R4. A high output lights the corresponding LED. |
| Programming | ISP1 carries MISO, MOSI, SCK, RESET, VCC, and GND. The three SPI signals also appear on SL5, so attached peripherals share those lines during programming. |

![ATmega328P board schematic](docs/images/schematic.png)

## Connector pinout

Pin numbers follow the EAGLE pads. MCU signals are given in connector pin order.

| Connector | Pins in order | Purpose |
| --- | --- | --- |
| SL1 | 1 and 2 to bridge inputs | Power input |
| SL2 | 1 VCC, 2 GND | Regulated rail |
| SL3 | 1 PC0, 2 PC1, 3 PC2, 4 PC3, 5 PC4, 6 PC5 | Six ADC-capable inputs (ADC0–ADC5) |
| SL4 | 1 PD0, 2 PD1, 3 PD2, 4 PD3, 5 PD4 | Digital I/O, including UART RX and TX on pins 1 and 2 |
| SL5 | 1 PB0, 2 PB1, 3 PB2, 4 PB3/MOSI, 5 PB4/MISO, 6 PB5/SCK | Digital I/O and SPI |
| ISP1 | 1 MISO, 2 VCC, 3 SCK, 4 MOSI, 5 RESET, 6 GND | AVR in-system programming |

## Layout

The rectangular Dimension-layer outline measures **115.57 × 92.71 mm** between edge centerlines. Traces use the top and bottom copper layers, and the board file defines a GND polygon. The rectifier and regulator occupy the upper section of the layout. The MCU, clock, programming header, and user I/O occupy the lower section.

## Repository contents

| File | Purpose |
| --- | --- |
| [hardware/atmega328p.sch](hardware/atmega328p.sch) | Editable schematic |
| [hardware/atmega328p.brd](hardware/atmega328p.brd) | Editable PCB layout |
| [hardware/components.csv](hardware/components.csv) | Component references, recorded values, footprint names, and source libraries extracted from the board |
| [docs/images](docs/images) | Original schematic and layout previews |

## Opening the design

The source files record Autodesk EAGLE 9.6.2. Keep the schematic and board together under the same base filename. Open the schematic in EAGLE and switch to the board to inspect placement and routing. Use the **Show** command on a signal such as MOSI to trace it from U1 to both ISP1 and SL5.

## Design status

This repository documents the schematic and layout. Fabrication outputs, firmware, ERC/DRC reports, and bench measurements were unavailable in the source archive.

Before assembly, select values for R1–R4 and a frequency for Y1. The source leaves those fields blank. Both crystal load capacitors are labeled **0.1 µF**. Verify their values against the chosen crystal’s load specification. Check local supply decoupling at U1 and the regulator capacitor requirements as part of the hardware review. The component CSV preserves the original design values and footprints.

## Author

Priyansh Sarkar
