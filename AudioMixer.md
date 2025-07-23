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

# Audio objects

## Hierarchy

### Direct dependencies

```
+-------------------------+
| IConnectablePointOrSet |
+-------------------------+
           ↑     ↑     ↑
           |     |     |
           |     |     +------------------+
           |     |                        |
           |     +-------------------+    |
           |                         |    |
+--------------------+     +--------------------+
| IConnectableSource |     | IConnectableSink   |
+--------------------+     +--------------------+
           ↑                         ↑
           |                         |
+--------------------------+  +--------------------------+
| IConnectableSourcePoint  |  | IConnectableSinkPoint    |
+--------------------------+  +--------------------------+
           ↑                         ↑
           |                         |
           +-----------+-------------+
                       |
              +----------------+
              |  ISignalPath   |
              +----------------+
                       ↑
                       |
       +----------------------------------+
       | IConnectablePointOrSet (again)   |
       +----------------------------------+
```

```
* IConnectablePointOrSet
  imports
    * ISignalPath

ISignalPath
  imports
    * IConnectableSourcePoint, IConnectableSinkPoint

IConnectableSourcePoint
  imports
    * IConnectablePoint, IConnectableSource
IConnectableSinkPoint
  imports
    * IConnectablePoint, IConnectableSink

IConnectablePoint
  imports
    * IConnectablePointOrSet

IConnectableSource
  imports
    * IConnectablePointOrSet
IConnectableSink
  imports
    * IConnectablePointOrSet
```

### Denormalised

All "audio" (or better signal processing) objects derive from `IConnectablePointOrSet` and connect via `ISignalPath`. Here is a quick overview of the hierarchy:

* `IConnectablePointOrSet`
* `IConnectablePoint`
  * `IConnectableSourcePoint`
  * `IConnectableSinkPoint`
  * `ISourcePoint`
  * `ISinkPoint`
  * `ISourceOrSinkPoint`
    * `ISourcePoint`
      * `ITerminalSourcePoint`
      * `IBusSourcePoint`
    * `ISinkPoint`
      * `ITerminalSinkPoint`
      * `IBusSinkPoint`
    * `ITerminalSourceOrSinkPoint`
      * `ITerminalSourcePoint`
      * `ITerminalSinkPoint`
    * `IBusSourceOrSinkPoint`
      * `IBusSourcePoint`
      * `IBusSinkPoint`
* `IConnectablePointSet`
  * `IConnectableSourcePointSet`
  * `IConnectableSinkPointSet`
  * `ISourceOrSinkDevice`
    * `ISourceDevice`
    * `ISinkDevice`
    * `ITerminalSourceOrSinkDevice`
      * `ITerminalSourceDevice`
      * `ITerminalSinkDevice`
    * `IChannel`
      * `MonoChannel`
      * `Stereohannel`
  * `ISourceDevice`
    * `IDevice`
      * `IBusDevice`
      * `ITerminalDevice`
    * `ITerminalSourceDevice`
      * `ITerminalDevice`
  * `ISinkDevice`
    * `IDevice`
      * `ITerminalDevice`
      * `IBusDevice`
    * `ITerminalSinkDevice`
      * `ITerminalDevice`


For recording capabilities, see [[AudioRecorder]].