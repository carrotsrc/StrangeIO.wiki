RackoonIO is a virtual audio-rack framework. Currently it is transitioning into a functional base rather than a unstable, unoptimised prototype.

It is designed as a library to be dynamically linked at runtime, leading to separation of the framework from the processing units and the interface.

RackoonIO supplies the abstraction and the beginnings of a useful library of classes which can be used and extended. With this abstraction, it's fairly straight forward to build more specialised units which can be daisychained together in the framework to act as sequential processors.