# About the project
MIDIController was created as an university project for a Design Laboratory class. Based on the Zybo 7000, which was used to read analog inputs form a custom made keyboard that simulated a piano key action and send MIDI frames based on the inputs.

# Goal of the project
The aim of the project was to synthesize and implement a MIDI Controller capable of sending simple MIDI messages based on the readout of the ADC built in on the Zybo 7000 board.

# Block diagram
![DLblokowy](https://user-images.githubusercontent.com/115942416/216234902-66af9b10-4204-4ac1-8956-a207a0fee4cc.png)

# What is MIDI?
MIDI stands for Musical Instrument Digital Interface. It allows music instruments, computers and hardware to communicate. MIDI does not transmit sound, but instead transmits messages that carry the note's value, velocity which in most applications stand for how hard that note was pressed/released and by sychronizing the transmitter and receiver, it also carries information about when the particular key was pressed or released.. Then the device that received the information can play music or process that information in some other way.

For our purposes we are treating MIDI as a message system and not a transmission protocol (since the same MIDI information can be sent using protocols different than MIDI such as UART, for which trasmission speeds and encapsulation differ). And based on the input from our custom made PCB, we want to build and send MIDI frames carrying NOTE ON and NOTE OFF messages. 


