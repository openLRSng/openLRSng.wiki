If you are using a transmitter or receiver with built-in USB, simply plug in the USB port to your computer and ensure the correct drivers have been installed. Drivers are listed at the bottom of this document. For all other hardware, connect your USB-Serial adapter to the computer and ensure the drivers have installed. Driver installation for USB-serial adapters is outside the scope of this manual but links to drivers for the most popular adapters are at the bottom of this document. Find the COM-port associated with the USB-serial adapter.

The following connections must be made to the USB-Serial adapter:
* Ground
* TX
* RX
* DTR

The device will also require a power connection. Transmitters may be powered by the radio as normal, and receiver may be powered by a BEC on the servo pins as normal. If your USB-serial adapter provides 3.3 volts, you may connect that to the power pin on the programming header instead. (Note that Hawkeye transmitters must be powered by the radio)

Please note that if you connect 5 volts to the programming header on 100mW transmitters / receivers that you will instantly destroy the hardware.

Always ensure a suitable antenna is attached, even when connecting a receiver.