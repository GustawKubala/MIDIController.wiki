# ADC
To read from the ADC we followed and then modified the official demo by Diligent, which features driving LEDs based on voltage levels on ADC channels.

ADC test results:
![04_ADC](https://user-images.githubusercontent.com/115942416/216229184-798995d1-8994-4cbd-9a35-7e5254c3891b.png)

## Configuration of the ADC:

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

# Event Handler
Event handler (found in `event_handler.v`) takes currently selected channel and velocity (which is essentially processed data from ADC), compares previously recorded velocity for a given channel and builds MIDI frames based on that information.

Simulated event handler:
![03_event_handler](https://user-images.githubusercontent.com/115942416/216217955-68b30230-25ab-444e-aca6-d47b842bf462.png)

At each rising edge of the clock (`clk`), the module checks if the value of sel_in has changed, if it did, input velocity is compared with a velocity buffer for that `sel_in` value. 
If the previous value was 0 and the current is different than 0, a `NOTE ON` MIDI frame is prepared and sent through frame_out, if the previous value was different from 0 and the current value is 0, a `NOTE OFF` frame is prepared and sent, otherwise the module just waits for the next `sel_in` change.

# FIFO
First In First Out Buffer (found in `FIFO.v`) serves as a buffer between the event handler and the PISO shift register, because sending 24 bit wide words through a serial output takes significantly more clock cycles than writing that same word to memeory.

Simulated FIFO:
![02_FIFO_behav](https://user-images.githubusercontent.com/115942416/216219658-f319d8aa-64e3-4a0a-896f-bfa682db2735.png)

At each rising edge of the clock, if the `write` signal is high, the state of the `din` input is saved to memory and the `write pointer` is incremented, if the `read` signal is high, the data at the current `read pointer` is written to the `dout` output and the `read pointer` is incremented, the module has `full` and `empty` singnals to handle situations when the entire memory is respectively full and empty.

# PISO
PISO shift register serves to turn 24 bit words into a stream of bits that can be sent through a serial output.

Simulated PISO:
![01_PISO_behav](https://user-images.githubusercontent.com/115942416/216219870-ad1f632f-0b65-42c9-8a6c-fc06e9cc8bb7.png)

PISO module checks the most significant bit of it's `din` input, since each MIDI frame starts with `1`. If it encounters a `1`, the ability to receive more data is disabled by driving the `ready` signal low and the shift register outputs serial data to the `dout` output.
