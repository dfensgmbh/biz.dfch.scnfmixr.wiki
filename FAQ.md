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
