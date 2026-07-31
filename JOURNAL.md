## July 30th: Began with wiring the power and doing usbc + crystal oscillator of RP2040
So I will start making a custom devboard using RP2040 in Kicad, making the schematic along with wiring the PCB. 
I went through a bunch of datasheets, reading on how to wire these components together and along with adding several new capacitors/reistors into the deisgn for loading, damping, decoupling etc. This is the schematic so far:
![image](https://cdn.hackclub.com/019fb590-3002-7b28-b157-f5bc67b4bfa3/paste-1785457552851.png)
### Lapse Link: https://lapse.hackclub.com/timelapse/X2uoYyGT8D2M

## July 31th: Finished the schematic and begun PCB
I finished wiring the schematic, adding flash memory, along with the pin headers following the same format as the raspberry pi pico. I also needed an LDO to convert the 5V from the USB Receptacle to 3.3V. Problem, the components for the LDO, and the flash memory are very big so I'll find replacement components. 
![image](https://cdn.hackclub.com/019fb97f-86d4-7d6e-9b6d-75221ee5c533/paste-1785523569947.png)
### Lapse Link: 