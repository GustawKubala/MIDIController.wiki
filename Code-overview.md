
# Event Handler
Event handler (found in event_handler.v) takes currently selected channel and velocity (which is essentially processed data from ADC), compares previously recorded velocity for a given channel and builds MIDI frames based on that information.

Simulated event handler:
![03_event_handler](https://user-images.githubusercontent.com/115942416/216217955-68b30230-25ab-444e-aca6-d47b842bf462.png)

# FIFO
First In First Out Buffer (found in FIFO.v) serves as a buffer between the event handler and the PISO shift register, because sending 24 bit wide words through a serial output takes significantly more clock cycles than writing that same word to memeory.

Simulated FIFO:
![02_FIFO_behav](https://user-images.githubusercontent.com/115942416/216219658-f319d8aa-64e3-4a0a-896f-bfa682db2735.png)

# PISO
PISO shift register serves to turn 24 bit words into a stream of bits that can be sent through a serial output.

Simulated PISO:
![01_PISO_behav](https://user-images.githubusercontent.com/115942416/216219870-ad1f632f-0b65-42c9-8a6c-fc06e9cc8bb7.png)
