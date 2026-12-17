# ACOM 2000A Controller for DXLog.net

Linear Amplifier Control by YO3HEX: a DXLog.net custom form that controls up to two
ACOM 2000A amplifiers (one per radio) over a serial port.

## Features

- Power the amplifier on (via the RTS and/or DTR line) and off. Switch between STANDBY and OPERATE.
- Live forward and reflected power meters with peak marker, plus the band, the amplifier state and the warm-up countdown.
- Two optional reading tiles (e.g. SWR, plate current) and an optional air temperature tile.
- Fault, cooling-down and connection status shown in the status bar.
- Auto-connect when DXLog starts, and a protocol log window for troubleshooting.
- Separate windows and settings for Radio 1 and Radio 2.

## Installation

1. Close DXLog.
2. Copy `DXLogAcomController.dll` to `CustomForms` directory (please follow DXLog instructions on how to install custom dll for custom forms).
3. Start DXLog.

## How to use

1. In DXLog's custom forms list, open **ACOM Amplifier 1** (Radio 1) or **ACOM Amplifier 2** (Radio 2).
2. Click the gear button (or right-click the window, then **Amplifier setup...**). Choose the COM port and
   the power-on method, and pick which readings to show.
3. Click the connect button. Once connected, use **ON**/**OFF** and **STANDBY**/**OPERATE** to operate the amplifier. In case the linear amplifier is powered off after 5 seconds the user will be prompted to power on the linear amplifier if he desire.

Settings are saved in `%APPDATA%\DXLog.net\CustomForms\AcomAmplifiers.ini`.

