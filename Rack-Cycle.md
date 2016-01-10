The rack performs a cycle every period, whenever there is a trigger for more samples to be sent to the sound card buffer.

The cycle consists of:
* AC
* Sync
   * Upstream
   * Global
   * Line/Downstream

# Details

## AC

This is the active downstream push of samples (if there are any) through the daisychain of units. If there are multiple [[mainline|Mainline-Unit]] units, it will sequentially cycle each daisychain. This will likely be improved to run the daisychains in parallel.

The AC cycle is where all the sample processing occurs, so it must be as fast as possible. During this process, units can change state and trigger various forms of resync, which will occur next in the cycle.

## Sync

The sync cycle is where units syncronise various aspects of their [[profile|Sync-Profile]] with either units upstream, downstream, or the entire rack. The former are upstream and line syncs, the latter is a global sync. The name of the sync is in relation to the receiving unit. The follow is the order of resync.

_(Note that not all types of sync -- if any -- may occur on a cycle, it depends on what units have triggered in their AC cycle)_

#### Upstream

The first is an **upstream sync** which allows units to syncronise their profiles with units that are downstream. So when a unit gets an upstream sync, they may need to alter their states as the upstream has changed. An example of an upstream sync being when a [[mainline|Mainline-Unit]] unit switches to streaming, a [[combine|Combine-Unit]] will need to switch on that channel and, if needed, propogate the state change down the line.

#### Global

Next, if the state changes for the entire rack, then a **global sync** allows all units to syncronise their profiles. Examples being if the entire rack become inactive, the global profile for each unit will reflect this state. When a dispatch unit is initialised, it can trigger a global sync to set the size of the hardware period or sample frequency for the entire rack.

#### Line Sync / Downstream

If there are no flags set when a sync is reached, all units will perform a **line sync**. This gives a profile of all the units downstream from the current unit. This profile is local to the unit, and may not reflect the same details as the global profile. For instance, the global profile may say that a hardware period is 512 frames/cycle, while a unit downstream may require 600 frames/cycle to perform it's function -- this means the current unit will need to deal with 600 frames on it's line.