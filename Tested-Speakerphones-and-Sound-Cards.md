This page contains information about tested speakerphones and sound cards.

# Speakerphones

We tested several speakerphones and headsets, which you will find below.

## EPOS EPOS EXPAND 30T

```
1395:0384 DSEA A/S EPOS EXPAND 30T
```

### Result

* Card detection OK: `E30T`.
* Playback OK.
* Capture OK.
* Default capture level seems very high and leads to slight distortion (at `50cm` distance).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/epos_expand_30t.py)


## EPOS EPOS EXPAND 40T

```
1395:0386 DSEA A/S EPOS EXPAND 40T
```

### Result
* Card detection OK: `E40T`.
* Playback OK.
* Capture OK.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/epos_expand_40t.py)



## GN Netcom A/S Jabra EVOLVE 20 SE MS

```
0b0e:0302 GN Netcom Jabra EVOLVE 20 SE MS
```

### Result

* Card detection OK: `MS`.
* Playback OK.
* Capture OK.
* Default capture level seems very high and leads to slight distortion (at `50cm` distance).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/jabra_evolve_20.py)



## Jabra SPEAK 510 USB (0420)

```
0b0e:0420 GN Netcom Jabra SPEAK 510
```

### Result

* Card detection OK: `USB`.
* Playback OK.
* Capture OK.
* Default capture level seems very high and leads to slight distortion (at `50cm` distance).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/jabra_speak_510_0420.py)


## Jabra SPEAK 510 USB (0422)

```
0b0e:0422 GN Netcom Jabra SPEAK 510 USB
```

### Result

* Card detection OK: `USB`.
* Playback OK.
* Capture OK.
* Default capture level seems very high and leads to slight distortion (at `50cm` distance).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/jabra_speak_510_0422.py)


## Jabra Speak2 75

```
0b0e:24f1 GN Netcom Jabra Speak2 75
```

### Result

* Card detection OK: `J75`.
* Playback OK.
* Capture OK.
* Default capture level seems very high and leads to slight distortion (at `50cm` distance).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/jabra_speak2_J75.py)

## Audio-Technica Corp. ATH-M50xSTS-USB

```
0909:005d Audio-Technica Corp. ATH-M50xSTS-USB
```

# Sound Cards

We tested several sound cards, which you will find below.

## Sound Devices MixPre-3 II

```
tbd, Sound Devices, LLC MixPre-3 II
```

### Result

* Card detection OK: `II`.
* Playback OK.
* Capture OK.
* Supports up to `96000Hz`.
* The device will switch to `96k` mode when powered on and connected to a Pi 4 or 5 that starts up. This will lead to a reboot of the device and disable NoiseAssist.
* This is the 2020 version (which is not built any more). Newer version has not been tested.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/sound_devices_mixpre3ii.py)


## Sound Devices MixPre-6 II

```
tbd, Sound Devices, LLC MixPre-6 II
```

### Result

* Card detection OK: `II`.
* Playback OK.
* Capture OK.
* Supports up to `96000Hz`.
* The device will switch to `96k` mode when powered on and connected to a Pi 4 or 5 that starts up. This will lead to a reboot of the device and disable NoiseAssist.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/sound_devices_mixpre6ii.py)


## Sabrent C-Media Electronics Inc. USB Audio Device

```
tbd, C-Media Electronics Inc. USB PnP Sound Device
```

### Result

* Card detection OK: `??`.
* Playback OK.
* Capture OK.
* Note: there is another adapter also identifiying as "C-Media Electronics Inc." which is a completely different brand and model (but probably uses the same chipset internally).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/sabrent.py)


## RaidSonic Technology ICY BOX IB-AC527

```
tbd, C-Media Electronics Inc. USB PnP Sound Device
```

### Result

* Card detection OK: `??`.
* Playback OK.
* Capture OK.
* Note: there is another adapter also identifiying as "C-Media Electronics Inc." which is a completely different brand and model (but probably uses the same chipset internally).
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/icybox_ib_ac527.py)


## UGREEN A2

```
0d8c:0014 C-Media Electronics, Inc. Audio Adapter (Unitek Y-247A)
```

### Result

* Card detection OK: `Device`.
* Playback OK.
* Capture OK.
* Note: there is another adapter also identifiying as "C-Media Electronics Inc." which is a completely different brand and model (but probably uses the same chipset internally). This one identifies itself additionally as `Unitek Y-247A`.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/ugreen_a2.py)


## Antlion Audio Antlion USB adapter

```
0d8c:002c C-Media Electronics, Inc. Antlion USB adapter
```

### Result

* Card detection OK: `adapter`.
* Playback OK.
* Capture OK.
* Note: there is another adapter also identifiying as "C-Media Electronics Inc." which is a completely different brand and model (but probably uses the same chipset internally). This one identifies itself additionally as `Antlion`.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/antlion_audio.py)


## Ugreen KTMicro KT USB

```
????:???? KTMicro KT USB Audio
```

### Result

* Card detection OK: `???`.
* Playback OK.
* Capture OK.
* Note: This device is only active, if there is a TRRS cable plugged into it during initialisation. Depending on the cable used (TRS, TRRS) it will only identify itself as a playback or capture device.
* [Stream0 info](../blob/dev/tests/alsa_usb/alsa_stream0/ugreen_ktmicro.py)
