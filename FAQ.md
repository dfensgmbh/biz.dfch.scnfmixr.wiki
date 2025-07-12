# Show all active sound cards

To show all active ALSA sound cards in the system, type in the following command: `cat /proc/asound/cards`.
## Example

```
admin@raspberrypi:~ $ cat /proc/asound/cards

 0 [vc4hdmi0       ]: vc4-hdmi - vc4-hdmi-0
                      vc4-hdmi-0
 1 [vc4hdmi1       ]: vc4-hdmi - vc4-hdmi-1
                      vc4-hdmi-1
 2 [E30T           ]: USB-Audio - EPOS EXPAND 30T
                      EPOS EPOS EXPAND 30T at usb-xhci-hcd.0-1, full speed
```

# Show stream information for ALSA sound card

To show stream information for a specific ALSA sound card, type in the following command: `cat /proc/asound/card2/stream0`  (where **2** is the index of the ALSA sound card).

## Example
```
admin@raspberrypi:~ $ cat /proc/asound/card2/stream0

EPOS EPOS EXPAND 30T at usb-xhci-hcd.0-1, full speed : USB Audio

Playback:
  Status: Stop
  Interface 1
    Altset 1
    Format: S16_LE
    Channels: 2
    Endpoint: 0x03 (3 OUT) (NONE)
    Rates: 48000
    Bits: 16
    Channel map: FL FR

Capture:
  Status: Stop
  Interface 2
    Altset 1
    Format: S16_LE
    Channels: 1
    Endpoint: 0x83 (3 IN) (NONE)
    Rates: 16000
    Bits: 16
    Channel map: MONO
```

# Show active USB informations

To show all active USB informations entre the following command `lsUSB`.

## Example
```
admin@raspberrypi:~ $ lsusb
Bus 004 Device 004: ID 2d9b:8064 iStorage datAshur PRO2
Bus 004 Device 003: ID 2d9b:8064 iStorage datAshur PRO2
Bus 004 Device 002: ID 2109:0817 VIA Labs, Inc. USB3.0 Hub
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 003: ID 093a:2510 Pixart Imaging, Inc. Optical Mouse
Bus 003 Device 004: ID 276d:ffe3 Homertech USB Keyboard
Bus 003 Device 002: ID 2109:2817 VIA Labs, Inc. USB2.0 Hub
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 0d8c:0014 C-Media Electronics, Inc. Audio Adapter (Unitek Y-247A)
Bus 001 Device 002: ID 1395:0384 DSEA A/S EPOS EXPAND 30T
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

