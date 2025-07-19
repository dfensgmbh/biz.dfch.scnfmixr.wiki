The audio recorder currently has the following features:

* Parallel recording of a single bus to up to 2 USB storage devices.
* USB devices can be whitelisted based on USB vendor id or vendor id and product id.
* File name creation based on this pattern `<name>---<yyyy-MM-dd>---<HH-mm-ss>---<bus>.flac`
  * identifier: `name`; an 8-digit id; eg. *12345678*
  * date: `yyyy-MM-dd`; year, month, day; eg. *1927-03-23*
  * time: `HH-mm-ss`; time hours (24h format), minutes, seconds; eg. *22:38:34*
  * bus: `MX\d`; the bus number being recorded; eg. *MX3*
* Audio format FLAC (compression level 5), this leads to roughly `274MB` per hour for a 2 channel recording.
* `24` bit, at `48000Hz`

The recording capability is provided via [`jack_capture`](https://github.com/kmatheussen/jack_capture) stand-alone binary.

For mixing capabilities, see [[AudioMixer]].