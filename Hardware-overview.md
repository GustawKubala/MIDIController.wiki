# Zynq-7000

# ADC
XADC Zybo zynq 7000 for MIDIController

For our project, we used XADC to convert analog signals to digital signals. We created our XADC based on the Zybo XADC Demo from the official Digilent website.
The main ADC input is connected to a potentiometer that the terminals are connected between 0V and 1V. Thus when the potentiometer is rotated, we can change the voltage from 0V to 1V. 
The configuration of ADC:
We are connected to the following ports:
•	DADDR[6:0] - Output data bus for the DRP
•	DCLK - Clock input for the DRP
•	DEN -  Enable signal for the DRP
•	DI[15:0] – Input Data bus for DRP
•	DWE – Write enable for the DRP
•	VAUXP[3:0] – four positive auxiliary analog input
•	VAUXN[3:0] – four negative auxiliary analog input
•	DO[15:0] – Output data bus for the DRP
•	VP – Positive analog input
•	VN – Negative analog input
•	EOC – End of conversion signal. This signal transition to active-High at the end of an ADC conversion when the measurement is written to the status register.
•	CHANNEL[4:0] – Channel selection outputs.
•	DRDY – Data ready signal for the DRP

