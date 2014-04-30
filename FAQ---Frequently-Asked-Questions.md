# Software topics

# Hardware topics
## Generic
## HawkEye Deluxe TX
### What is the use of the "Serial" port on the bottom of the Deluxe Tx ? and how is it used ?
The serial port can be used for telemetry or for inputting serial RC protocol such as SBUS/SpektrumSAT/SUMD.

### What is the use of the "I2C" port on the bottom of the Deluxe Tx ? and how is it used ?
This is cuurently unused, however in future updates this can be used to connect two channel analog joystick (directly) or a I2C sensor for headtracking purposes.
### Where is the schematics of the hamkeye hardware ?
The hawkeye schematics/board designs are not available via us, however the HawkEye deluxeTX is pretty much exactly same as the DTF-UHF deluxeTX https://github.com/DTFUHF/DTFUHF-1W-Deluxe
### Where is the ports and leds exhaustive description of their functions and meanings of the tx ?
LEDs https://github.com/openLRSng/openLRSng/wiki/Basic-functions-guide#led-information
Ports, see above.
### What it the corresponding emitting power (in watts) of the 0 to 7 levels that can be configured in the chrome configurator ?
This varies a bit but 5 = ~500mW, 6 = ~600mW,  7= ~800mW. It is not recommended to use powerlevels 0-4 as they may be unreliable on 1W modules.
### What is the advised way to power the Tx unit : is it sufficient to have the three "GND-BATT-PPM" wire connected to the Taranis external connector or not ?
Yes, Taranis is able to give adequate power to the unit. The unit has internal DCDC converter and may consume upto around 3W (telemetry off, max power). This is about 250mA at 12V.