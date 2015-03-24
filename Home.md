Welcome to the RackoonIO wiki

## Quick Overview

RackoonIO is a virtual audio-rack framework. Currently it is transitioning into a immature functional basis rather than a completely unstable, unoptimised prototype.

It is designed as a library to be dynamically linked at runtime, leading to a clean separation of the framework from the client processing units and interfaces.

#### Abstraction

RackoonIO supplies the abstraction and the beginnings of a useful library of classes which can be used and extended. With the abstraction, it's fairly straight forward to build more specialised units which can be daisychained together in the framework to act as sequential processors.

It enables and often encourages concurrent data processing which allows [[units|RackUnit]] to run in parallel, minimising the impact of blocks on longer operations. Within a margin, asychronous job completion is allowable, while maintaining sychronisation in the daisychain.

#### MIDI

MIDI controllers are the first-class interfaces, meaning that units are designed to be bound soley to MIDI controllers.