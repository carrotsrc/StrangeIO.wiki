Welcome to the RackoonIO wiki

## Quick Overview

RackoonIO is a virtual audio-rack framework. Currently it is transitioning into a early functional base rather than a unstable, unoptimised prototype.

It is designed as a library to be dynamically linked at runtime, leading to a clean separation of the framework from the processing units and the interface.

RackoonIO supplies the abstraction and the beginnings of a useful library of classes which can be used and extended. With the abstraction, it's fairly straight forward to build more specialised units which can be daisychained together in the framework to act as sequential processors.

RackoonIO enables and often encourages concurrent data processing which allows [[units|RackUnit]] to run in parallel, minimising the impact of blocks on longer operations -- within a margin asychronous job completion is allowable, while maintaining sychronisation in the daisychain.