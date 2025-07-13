# The Problem
The scnfmixr is built as a stand-alone, not-connected device. It has no wireless or network capabilities - only audio and storage devices are accepted. Furthermore, the scnfmixr does not have a battery-powered clock (and even if it had it, this would eventually run out of sync). Therefore, there is no means to have a reliable time source in the system. This will affect SMPTE and timestamp information on the recordings.

# The Solution

## Option A - Manual Input

The user is requested to enter date and time upon every system start.

## Option B - LTC Sync

With this option, the scnfmixr will parse LTC (SMPTE Linear Timecode) via one of its audio interfaces. Indeally, coming from one of the phones, that will be very likely to have an accurate time set.

```
sudo apt-get -y install jacklib-jack2-dev
sudo apt-get -y install libsndfile-dev
sudo apt-get -y install libltc-dev
git clone https://github.com/x42/libltc.git
cd ltc-tools
make
make install
```

This has been tested on Raspberry Pi OS bookworm `6.12.25-rpt-rpi-2712`.

### Reading LTC

`jltcdump` will parse LTC from aJACK port directly (eg. `jltcdump -F genltc:ltc`). It will then dump continuously LTC information:

```
00250713   11:00:51:02 |  2176509  2178428   | 1752397641.042908784  1752397641.082887771 | -18.9dB
00250713   11:00:51:03 |  2178429  2180348   | 1752397641.082908631  1752397641.122885378 | -18.9dB
00250713   11:00:51:04 |  2180349  2182268   | 1752397641.122906799  1752397641.162885822 | -18.9dB
00250713   11:00:51:05 |  2182269  2184188   | 1752397641.162906924  1752397641.202885812 | -18.9dB
00250713   11:00:51:06 |  2184189  2186108   | 1752397641.202906643  1752397641.242889311 | -18.9dB
00250713   11:00:51:07 |  2186109  2188028   | 1752397641.242894494  1752397641.282898184 | -18.9dB
00250713   11:00:51:08 |  2188029  2189948   | 1752397641.282908312  1752397641.322885727 | -18.9dB
00250713   11:00:51:09 |  2189949  2191868   | 1752397641.322908448  1752397641.362886061 | -18.9dB
00250713   11:00:51:10 |  2191869  2193788   | 1752397641.362908145  1752397641.402886508 | -18.9dB
00250713   11:00:51:11 |  2193789  2195708   | 1752397641.402907940  1752397641.442885741 | -18.9dB
```

Note: this dump has been parsed from `jltcgen`(via `genltc:ltc`). For unknown reasons, the year of the parsed date looks like `0025` instead of `2025`. `jltcgen` however, reports this date:

```
$ jltcgen  -l -t 11:00:00:25

cfg LTC:   13/07/25 (DD/MM/YY) 11:00:01:00 +0000
start LTC: 13/07/25 (DD/MM/YY) 11:00:01:00 +0000
```

### Installation

Installation via `make install` will install like this:

```
$ make install

install -d /usr/local/bin
install -m755 jltcdump /usr/local/bin
install -m755 jltcgen /usr/local/bin
install -m755 ltcdump /usr/local/bin
install -m755 ltcgen /usr/local/bin
install -m755 jltc2mtc /usr/local/bin
install -m755 jltctrigger /usr/local/bin
install -m755 jltcntp /usr/local/bin
install -d /usr/local/share/man/man1
install -m644 jltcdump.1 /usr/local/share/man/man1
install -m644 jltcgen.1 /usr/local/share/man/man1
install -m644 ltcdump.1 /usr/local/share/man/man1
install -m644 ltcgen.1 /usr/local/share/man/man1
install -m644 jltc2mtc.1 /usr/local/share/man/man1
install -m644 jltctrigger.1 /usr/local/share/man/man1
install -m644 jltcntp.1 /usr/local/share/man/man1
```

### Version

```
jltcgen 0.7.0

Copyright (C) 2012 Robin Gareus <robin@gareus.org>
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

```
jltcdump version 0.7.0

Copyright (C) GPL 2006,2012 Robin Gareus <robin@gareus.org>
```

### Timecode Generator

#### LTCGenerator

* Free version only supports current time (but not **date** via "user bits", which makes it not usable for this use case).
* Frame rate has to be selected (default: `23.976`).
* Popup notifies the user only current date and time can be selected (must be dismissed with "OK2).
* [LTC-Generator](https://apps.apple.com/gb/app/ltc-generator/id1467829287?platform=iphone)

```
00000000   02:46:59:06 | 11407909 11409909   | 1752405251.473298416  1752405251.514965979 | -3.9dB
00000000   02:46:59:07 | 11409910 11411907   | 1752405251.514987085  1752405251.556590389 | -8.9dB
00000000   02:46:59:08 | 11411908 11413911   | 1752405251.556609293  1752405251.598342836 | -3.7dB
00000000   02:46:59:09 | 11413912 11415912   | 1752405251.598349112  1752405251.640036326 | -3.6dB
00000000   02:46:59:10 | 11415913 11417914   | 1752405251.640050224  1752405251.681735163 | -4.0dB
00000000   02:46:59:11 | 11417915 11419915   | 1752405251.681755439  1752405251.723426107 | -5.0dB
#DISCONTINUITY
00808422   10:11:35:00 | 11420037 11421877   | 1752405251.725954134  1752405251.764305684 | -0.8dB
00808d40   10:11:01:02 | 11422099 11423878   | 1752405251.768925981  1752405251.805986642 | -0.7dB
00000028   02:46:58:28 | 11424082 11425915   | 1752405251.810234853  1752405251.848426110 | -8.7dB
00000000   02:46:59:11 | 11425968 11427919   | 1752405251.849521218  1752405251.890176994 | -3.4dB
00000000   02:46:59:16 | 11427920 11429917   | 1752405251.890187404  1752405251.931805437 | -9.1dB
```

#### Timecode Gen
* Version in CH store: `5 CHF`
* Version only supports current time (but not **date** via "user bits", which makes it not usable for this use case).
* Has not yet been tested.
* [Timecode Gen](https://apps.apple.com/gb/app/timecode-gen/id6498150459?platform=iphone)

#### Protern Clock: LTC Generator Version 1.3, Build 18

* Version in CH store: `10 CHF`
* Version only supports UTC time
* Version includes (vis "user bits") Date and Century (instead of time zone, but can be swapped)
* Frame Rate: 24 fps, 25 fps, 29.97 fps or 30 fps
* Sample Rate: 44'100 Hz or 48'000 Hz
* Correction: None or Atomic (+37 secs)
* Channel: left, right or both
* Level: The application's output level is always -18 dBFS. The output level has to be ajusted with the iPhone's volume control buttons
* [Protern Clock: LTC Generator](https://apps.apple.com/us/app/protern-clock-ltc-generator/id6444395457)

```
20250713   13:48:24:28 | 10215850 10217452   | 1752414672.366239669  1752414672.399612468 | -19.2dB
20250713   13:48:24:29 | 10217453 10219051   | 1752414672.399634263  1752414672.432932362 | -18.3dB
20250713   13:48:25:00 | 10219052 10220651   | 1752414672.432946917  1752414672.466261537 | -17.8dB
20250713   13:48:25:01 | 10220652 10222252   | 1752414672.466282629  1752414672.499620204 | -17.2dB
20250713   13:48:25:02 | 10222253 10223848   | 1752414672.499630115  1752414672.532865439 | -22.1dB
20250713   13:48:25:03 | 10223849 10225448   | 1752414672.532876379  1752414672.566189623 | -22.6dB
20250713   13:48:25:04 | 10225449 10227048   | 1752414672.566210101  1752414672.599525769 | -21.7dB
20250713   13:48:25:05 | 10227049 10228648   | 1752414672.599547805  1752414672.632852311 | -20.2dB
20250713   13:48:25:06 | 10228649 10230251   | 1752414672.632875562  1752414672.666258489 | -19.8dB
20250713   13:48:25:07 | 10230252 10231851   | 1752414672.666280591  1752414672.699579306 | -19.2dB
20250713   13:48:25:08 | 10231852 10233451   | 1752414672.699607517  1752414672.732938423 | -18.9dB
20250713   13:48:25:09 | 10233452 10235051   | 1752414672.732950867  1752414672.766240895 | -19.8dB
20250713   13:48:25:10 | 10235052 10236648   | 1752414672.766270945  1752414672.799515482 | -20.5dB
20250713   13:48:25:11 | 10236649 10238248   | 1752414672.799536307  1752414672.832855416 | -20.2dB
```

