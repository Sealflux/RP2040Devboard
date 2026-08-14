# RP2040Devboard
## Built for Horizons Polaris Hack Club
## Description
A custom devboard built around the raspberry pi 2040 MCU. This project was due to me just wanting to have a try at building a dev board, I didn't realize how goddamn tedious/difficult it is... :D
## Features
- RP2040 Microcontroller: Dual-core ARM Cortex-M0+ processor running at up to 133MHz
- Quad SPI 
- 16MB of onboard flash storage
- USB-C Powered
- Tactile push button for resetting
## Hardware
- RP2040 MCU
- Flash Memory
- Crystal Oscillator
- Lots and lots of capacitors and resistors

## Bill of Materials (BOM)

| Designator | Part | Qty | Cost (each) | Total | Link | LCSC # |
|------------|------|:---:|------------|-------|------|--------|
| C1,C2,C3,C4,C5,C6,C7,C8,C10,C11,C17 | 100nF Capacitor | 11 |$0.0086|$0.0946| https://www.lcsc.com/product-detail/C60474.html | C60474 |
| C9,C12 | 1µF Capacitor | 2 |$0.0225|$0.045| https://www.lcsc.com/product-detail/C29936.html | C29936 |
| C13,C14 | 10µF Capacitor | 2 |$0.0411|$0.0822| https://www.lcsc.com/product-detail/C85713.html | C85713 |
| C15,C16 | 12pF Capacitor | 2 |$0.0038|$0.0076 | https://www.lcsc.com/product-detail/C106201.html | C106201 |
| J1 | USB-C Receptacle USB2.0 14P | 1 |$0.1709|$0.1709| https://www.lcsc.com/product-detail/C165948.html | C165948/A |
| J2,J3 | Pin Header 1x20 | 2 |Generic, Use any you want, probably under $1|N/A| N/A | N/A |
| J4 | Pin Header 1x03 | 1 |Generic, Use any you want, probably under $1|N/A| N/A | N/A |
| R1,R2 | 5.1kΩ Resistor | 2 |$0.0027|$0.0054| https://www.lcsc.com/product-detail/C2907014.html | C2907014 |
| R3,R4 | 27Ω Resistor | 2 |$0.0044|$0.0088| https://www.lcsc.com/product-detail/C25190.html | C25190 |
| R5,R6 | 1kΩ Resistor | 2 |$0.0042|$0.0084| https://www.lcsc.com/product-detail/C2907002.html | C2907002 |
| R7 | 10kΩ Resistor | 1 |$0.0059|$0.0059| https://www.lcsc.com/product-detail/C60490.html | C60490 |
| SW1 | OMRON B3U-1000P Tactile Push Button  | 1 |$0.1869|$0.1869| https://www.lcsc.com/product-detail/C231329.html | C231329 |
| U1 | RP2040 Microcontroller | 1 |$0.9930|$0.9930| https://www.lcsc.com/product-detail/C2040.html | C2040 |
| U2 | LDO Siproin H7233-1 | 1 |$0.1102|$0.1102 | https://www.lcsc.com/product-detail/C277859.html | C277859 |
| U3 | ABM8-272-T3 Crystal Oscillator | 1 |$0.2959|$0.2959| https://www.lcsc.com/product-detail/C20625731.html | C20625731 |
| U4 | W25Q16JVUXIQ Flash Memory| 1 |$1.6481|$1.6481| https://www.lcsc.com/product-detail/C2843335.html | C2843335 |
| PCB | PCB Board | 5 |Depends on your location|Depends on your location | https://www.jlcpcb.com | N/A |
| Shipping | N/A | 1 |Depends on your location |Depends on your location | N/A | N/A |
| **Total Costs** | N/A | 1 | N/A | **$3.6632** | **<WITHOUT SHIPPING!** | N/A |


## Steps To Reproduce
1. Download the gerbers.zip from production
2. Order the PCB from whatever manufacturer you want
3. Order the BOM
4. Solder all the components onto the PCB
5. Flash onto any code
6. Test the board
7. Enjoy :D

## Schematic
![image](https://cdn.hackclub.com/019fbb1f-583c-7444-8449-f26e9b13dab7/paste-1785550821128.png)

## PCB
![image](https://cdn.hackclub.com/019fbb1e-d769-78aa-87f8-458386e4f723/paste-1785550788144.png)

## PCBA
![image](https://cdn.hackclub.com/019fbb1e-8159-7e0b-ab14-8d94fd7567c7/paste-1785550766148.png)