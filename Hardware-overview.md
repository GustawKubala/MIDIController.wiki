# Zynq-7000

# ADC
XADC Zybo zynq 7000 for MIDIController

For our project, we used XADC to convert analog signals to digital signals. We created our XADC based on the Zybo XADC Demo from the official Digilent website.
The main ADC input is connected to a potentiometer that the terminals are connected between 0V and 1V. Thus when the potentiometer is rotated, we can change the voltage from 0V to 1V. 

# ADC Transfer Functions
We are using the unipolar operating mode of ADC transfer functions. The ADCs have a 16-bit conversion result. There is 12-bit data correspond to the 12 MSBs in the 16-bit status register . The other four bit can be used to minimize quantization effects or improve the resolution by averaging or filtering. However, we don’t use it in our project. The ADC in Zybo zynq 7000 have an analog input range from 0V to 1V. When we have a zero code, there is 0V on the inputs and when there is 1V on the input, we have the maximum of the scale. The coding of the output from the ADC in unipolar mode is that every integer corresponds to LSB value, so one LSB is 1V/2^12 = 244 µV. For example, 6 LSB would be 1.464 mV.
