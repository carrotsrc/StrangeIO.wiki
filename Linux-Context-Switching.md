The CPU has various C-States (Core States) that it can be changed to when idle, giving different levels of sleep, which enable better power saving. For Intel chips, modern Linux kernels handle the C-States via the `intel_idle` driver. The Intel driver is used to drop the processor into lower states when in brief idle periods until it is needed; at which point the CPU will wind back up and deal with the interrupt. The CPU wind up can take time, which has an influence on context switching between threads.

Check what driver is being used:

    cat /sys/devices/system/cpu/cpuidle/current_driver
    intel_idle

## Speeding up threads

To squeeze as many cycles out of the system when processing in very low latency, we need to stop the CPU dropping into these sleep states. To do this we  configure the kernel to override the driver by using parameters on boot-up.