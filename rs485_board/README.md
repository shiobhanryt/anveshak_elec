# RS-485 Transceiver Board (SN65HVD82)

## SCREENSHOTS
![Schematic](images/schematic.png)
![PCB layout](images/PCB_layout.png)
![3D view](images/3d.png)
![3D view](images/3d_1.png)

## DATASHEET

Pins

1- R: sends data from bus to MCU <br>
2- RE: turns the receiver on or off <br>
3- DE: turns the transmitter on or off <br>
4- D: takes data from MCU to send to bus <br>
5- GND: ground <br>
6- A: non inverting bus pin (driver output/receiver input) <br>
7- B: inverting bus pin (driver output/receiver input) <br>
8- VCC: power supply <br>

Allowed supply voltage range of VCC: 4.5V to 5.5V

Is DE active high or low? Is RE?: DE is active high and RE is active low

Decoupling capacitor: value, and where it goes: 100 nF and it goes as close as possible to VCC pin 8 and GND

Termination resistor value used on an RS-485 bus: for proper RS-485 cable- 120 ohms, CAT-5 cable- 100 ohms

Package name and body size: SOIC(8) and 4.90 mm × 3.91 mm

Land pattern: pad size- 1.55 mm x 0.6 mm
              pitch- 1.27 mm
              row spacing- 5.4 mm



## THINK ABOUT THESE

1. DE is active high and RE is active low so when we set the control pin HIGH transmitter will be ON and receiver OFF and similarly on setting it LOW transmitter will be OFF and reciever ON

2. The builtin receiver failsafe will force R pin to output a HIGH so MCU wont read random noise

3. No it is not safe since it can damage the pin. We can use a schottky diode and pull up resistor to make it 3.3 V

4. Decoupling capacitors will behave as fast local battery just next to the chip to smooth out the supply fluctuations and supply burst of currents when the chip is switching states

