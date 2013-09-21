How to get into the transmitter settings menu
---------------------------------------------

1. Start the Google Chrome configurator.

2. Connect your transmitter to the computer as shown in the [Connection Guide](Connection-Guide).

3. The configurator should auto-connect to the transmitter and open the settings page.

How to get into the receiver settings menu
------------------------------------------

Note that RX settings are done wirelessly. Your receiver does not need to be connected to the computer to adjust settings. No PWM or PWM will be output by the RX while in configuration mode.

1. Connect to the transmitter as above and ensure you are in the transmitter settings tab.

2. Click on the RX settings tab. Apply power to the RX during the timeout period. This can be done by applying power as normal to the airplane or helicopter.

3. The configurator should auto-connect to the receiver and open the settings page.

Transmitter settings
--------------------
These settings are set on the transmitter and sent to the receiver during bind. You must rebind after changing any of these settings.
<dl>
<dt>RFM Type</dt>
<dd>Select the frequency of the RF module on your device. Most units are 433.</dd>
<dt>Operating frequency</dt>
<dd>The lowest frequency of the frequency range you are transmitting.</dd>
<dt>RF Power</dt>
<dd>The output power setting of the transmitter. 0 is the lowest and 7 is the highest. The receiver will use the same power setting if telemetry is enabled.</dd>
<dt>Channel spacing</dt>
<dd>The amount of frequency between each channel.</dd>
<dt>Serial baudrate</dt>
<dd>The connection speed of the serial link if you are using the transparent serial link. This is only the connection speed, which will depend on the devices that you are connecting to. The rate that data can be sent will probably be much lower.</dd>
<dt>Data rate</dt>
<dd>The rate that data is sent between the transmitter and receiver. Lower numbers mean slightly improved range at the cost of servo refresh rate.</dd>
<dt>Enable telemetry</dt>
<dd>Enable the telemetry link from the receiver. The transmitter will beep if the receiver experiences packet loss. Also, the transparent serial bridge will be available. The FrSky option will enable FrSky telemetry output on the transmitter for connection to OpenTX or FLD-02.</dd>

<dt>Bind code</dt>
<dd>The randomly-generated ID of your transmitter. If this reads DEADFEED, you need to randomize the information on your transmitter. Valid characters are hexadecimal (0-9, A-F)</dd>
<dt>RC output configuration (channels)</dt>
<dd>Select the number of channels that will be sent to the receiver. This is also the number of channels that will appear on the receiver’s PPM output. Additional channels sent to the transmitter will be ignored. Example: if the transmitter is set to 8 channels, and you controller is set to 12 channels, only the first 8 channels will be sent to the receiver. The “Switch” channels are channels with very low resolution - only 4 positions; however they take 1/5th of the time to transmit, increasing the number of useful channels for a certain refresh rate.</dd>
<dt>Number of hop channels</dt>
<dd>This will allow you to set the number of hopping channels.</dd>
<dt>Maximum desired frequency</dt>
<dd>Set the maximum frequency you want to transmit on. All the hopping channels will be placed below this frequency.</dd>
</dl>