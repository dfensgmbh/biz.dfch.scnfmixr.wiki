The `AudioMixer` supports

* 3 USB class-compliant audio devices
  * LCL, local audio device, up to 2 channels, up to 48000Hz
  * EX1, external audio device 1, up to 2 channels, up to 48000Hz
  * EX2, external audio device 2, up to 2 channels, up to 48000Hz

* 3 input signal chains, featuring:
  * HPF, lo-cut filter

* 3 "DRY" mix-minus busses
  * MX0-DRY: stereo routing from EX1 and EX2 to LCL
  * MX1-DRY: stereo routing from LCL and EX2 to EX1
  * MX2-DRY: stereo routing from LCL and EX1 to EX2

* 3 "WET" mix-minus busses
  * MX0-WET: stereo routing from EX1 and EX2 to LCL
  * MX1-WET: stereo routing from LCL and EX2 to EX1
  * MX2-WET: stereo routing from LCL and EX1 to EX2

  (Currently, not user selectable.)

* 1 stereo track master bus
  Accepting input from either bus.

* 1 12-channel track iso bus
  Combining all 3 audio inputs (stereo, DRY and WET)

The mixing capability is provided via [`ecasound`](https://github.com/kaivehmanen/ecasound/) stand-alone binary. The integration of audio devices is impleented via [`Zita-ajbridge`](https://kokkinizita.linuxaudio.org/linuxaudio/zita-ajbridge-doc/quickguide.html) as stand-alone binary.

For recording capabilities, see [[AudioRecorder]].