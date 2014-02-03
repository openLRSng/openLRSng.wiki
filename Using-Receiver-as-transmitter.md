As all openLRS receivers are capable of transmission they can be used as 100mW transmitters.

### Connections
9ch modules (Hawkeye/Flytron/OrangeRX)

    output1 - passive buzzer (~speaker, multi freq support)
    output2 - unused
    output3 - active buzzer (single freq)
    output4 - bind button (between signal and ground)
    output5 - PPM input
    output6 - RED led (between signal and ground, duplicates onboard LED)
    output7 - GREEN led (between signal and ground, duplicates onboard LED)
    output8 - unused
    output9 - unused

4/6ch modules (DTF-UHF)

    output1 - PPM input
    output2 - bind button (between signal and ground)
    output3 - passive buzzer (~speaker, multi freq support)
    output4 - active buzzer (single freq)
    output5 - RED led (between signal and ground, duplicates onboard LED)
    output6 - GREEN led (between signal and ground, duplicates onboard LED)

## Power considerations
As the receivers have fairly small voltage regulator it is not recommended to power them with more than 6V or so. Use a BEC to preregulate voltage to 5/6V before feeding to RX module (via servo connectors)

## Connecting buzzers
As the outputs have resistors on them it is necessary to have a transistor driver to be able to drive buzzers/speaker.
