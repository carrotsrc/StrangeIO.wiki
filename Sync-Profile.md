The **sync profiles** are reflections of the state of either a unit, the line the unit is connected to or the state of the entire rack. The profile details are minimal, as much as needed to maintain a functioning rack. Various metrics and details in the profiles are updated when the rack runs through a [[sync cycle|Rack-Cycle]]

# Details

A profile consists of:
* **latency** -- periods of latency
* **channels** -- number of channels for the audio stream
* **fs** -- the sample rate in Hz
* **bpm** -- number of beats per minute of the track
* **drift** -- +/- percentage drift caused by resampling (normalised)
* **jumps** -- number of units down the line
* **state** -- active state of the unit/line/rack

#### Unit Profile

The individual details that unit maintains. A [[dispatch|Dispatch-Unit]] will handle the sample frequency and the size of the hardware period, while a [[mainline|Mainline-Unit]] will maintain the number of channels. Some units may require bigger periods than others, so they register the size of the period they need in their unit profile. The unit profile is used in line syncs for upstream units; specific details can be applied to the global profile as well, depending on the unit.

#### Line Profile

The details of the individual line, the combination of all the units downstream from the current unit. It reflects line based period sizes, the number of units downstream and perhaps the drift caused by downstream resampling. It will also show whether the line itself is active.

#### Global Profile

This reflect the state of the entire rack, global details which are set at init like the sampling frequency or the number of channels. The global profile will also state whether the entire rack is active or now.