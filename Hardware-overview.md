# Zynq-7000
Zybo Zynq 7000 is a development board based on the Xilinx Zynq-7000 All Programmable System-on-Chip (APSoC) device. The device combines an ARM Cortex-A9 processor with programmable logic. The board includes various peripherals such as USB, Ethernet, SD card, and audio codec, which can be controlled by both the processor and the programmable logic.

# ADC
XADC Zybo zynq 7000 for MIDIController

For our project, we used XADC to convert analog signals to digital signals. We created our XADC based on the Zybo XADC Demo from the official Digilent website.
The main ADC input is connected to a potentiometer that the terminals are connected between 0V and 1V. Thus when the potentiometer is rotated, we can change the voltage from 0V to 1V. 

# ADC Transfer Functions
We are using the unipolar operating mode of ADC transfer functions. The ADCs have a 16-bit conversion result. There is 12-bit data correspond to the 12 MSBs in the 16-bit status register . The other four bit can be used to minimize quantization effects or improve the resolution by averaging or filtering. However, we don’t use it in our project. The ADC in Zybo zynq 7000 have an analog input range from 0V to 1V. When we have a zero code, there is 0V on the inputs and when there is 1V on the input, we have the maximum of the scale. The coding of the output from the ADC in unipolar mode is that every integer corresponds to LSB value, so one LSB is 1V/2^12 = 244 µV. For example, 6 LSB would be 1.464 mV.

# The configuration of ADC:

We are connected to the following ports:
- DADDR[6:0] - Output data bus for the DRP
- DCLK - Clock input for the DRP
- DEN -  Enable signal for the DRP
- DI[15:0] – Input Data bus for DRP
- DWE – Write enable for the DRP
- VAUXP[3:0] – four positive auxiliary analog input
- VAUXN[3:0] – four negative auxiliary analog input
- DO[15:0] – Output data bus for the DRP
- VP – Positive analog input
- VN – Negative analog input
- EOC – End of conversion signal. This signal transition to active-High at the end of an ADC conversion when the measurement is written to the status register.
- CHANNEL[4:0] – Channel selection outputs.
- DRDY – Data ready signal for the DRP

# Custom made board
To model a MIDI keyboard, we've decided to make an array of 10 keys based on the following schematic
![Bez nazwy](https://user-images.githubusercontent.com/115942416/216228201-b457b1fb-00d5-4deb-849a-792b30e01e1a.png)

We are able to set the velocity parameter by changing the resistance on the potentiometer and simulate `NOTE ON` and `NOTE OFF` events by flipping the switch on and off. Since the ADC takes input between 0 and 1v and we are powering our board with 3,3V taken directly from the Zybo board, the 22k resistor in series with the potentiometer lowers the voltage range on the potentiometer (which has a range of 0-10k) down to a range we can use.



















