## A TNC from yesterday, in a microcontroller from today
Packet radio has a unique charm: it transmits digital messages over analog radios, producing sounds more reminiscent of an old telephone modem than Wi-Fi. Back in the 1980s, the Heathkit HK-21 Pocket Packet already offered this capability in a compact format. The Pocket Pico now revives this idea with a Raspberry Pi Pico, a dedicated board, and a 3D-printed case.

The Pocket Pico does more than simply replicate the device's general function. It emulates a Z80 processor within the microcontroller to run the HK-21's firmware. In other words, some of the experience and controls of the historical machine are preserved, while the surrounding hardware becomes much more accessible to reproduce.

## The Pico also acts as a modem
A TNC acts as an intermediary between the computer and the radio: it transforms digital data into transmissible audio signals and performs the reverse operation at the receiver. Here, the Raspberry Pi Pico handles this task in software using Bell 202 tones at 1200 baud. This setup therefore eliminates the need for a specialized modem.

The Pocket Pico offers a radio connection, a USB serial port, and a 3.3V TTL serial port. A series of microswitches allows users to choose where to assign the console and the KISS mode. The latter is important: it's the interface that allows the hardware to communicate with more modern packet radio software.

The four status LEDs—transmission, carrier detection, connection, and status—also directly echo the original hardware. This isn't just decorative nostalgia: on a standalone radio, seeing immediately whether the link is active remains very useful.

## More comprehensive than a simple APRS setup
APRS, a radio beacon and data system very popular among amateur radio operators, is well supported. But the Pocket Pico's appeal doesn't stop there. It boasts support for AX.25 Level 2 in connected mode, enabling communication with other stations, nodes, and electronic bulletins.

The small system even incorporates a PBBS, a Personal Bulletin Board System . Other stations can therefore connect to it and leave a message, just like in the days of BBSs—but via radio. It's a delightfully anachronistic feature, yet perfectly consistent with the project's architecture. The repository provides the printed circuit board and package files.
The three-clause BSD license allows ample room to study, modify, and redistribute the work, under its usual terms.

This type of project serves as a reminder that an old technology isn't necessarily dead: it can become more understandable when its operation is contained within a microcontroller and a few components. It's also an excellent opportunity to explore protocols, digital audio, and radio infrastructures independent of the mobile network.
