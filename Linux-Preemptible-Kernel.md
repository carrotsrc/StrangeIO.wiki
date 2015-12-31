With the usual behavior, kernel routines can unpredictably supersede and block user-space real-time policy threads which can cause severe latency on waking up those threads, enough time for the audio buffer to run dry dozens of times and more.

This can be turned off with the configuration option

`Processor Type and Features -> Preemption Model -> Preemptible Kernel (Low Latency Desktop)`

when building the kernel. This allows much of the kernel to be preemtible, short of critical sections of code.