Linux uses various policies and priorities for scheduling the threads, allowing the scheduler to decide where to allocate CPU time. StrangeIO defaults to the SCHED_OTHER policy, which is the normal policy and processes don't require any particular privileges to run at that level.

When StrangeIO is configured to run at very low latencies the usual policy can cause the thread wake-up to be too slow, resulting in broken audio pipes and popping. The solution is to allow StrangeIO to run specific threads in real time policies - guaranteed microseconds wake-up instead of unpredictable millisecond spikes. The other result is the CPU time allocation will sky-rocket, giving higher through-put at the expense of other processes.

## Configuring real-time policy

### Set user policy

The user needs to have the privilege to run real-time threads. You can give a user the ability by editing the limits.conf configuration file.