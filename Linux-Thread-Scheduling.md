Linux uses various policies and priorities for scheduling the threads, allowing the scheduler to decide where to allocate CPU time. StrangeIO defaults to the SCHED_OTHER policy, which is the normal policy and processes don't require any particular privileges to run at that level.

When StrangeIO is configured to run at very low latencies the usual policy can cause the thread wake-up to be too slow, resulting in broken audio pipes and popping. The solution is to allow StrangeIO to run specific threads in real time policies - guaranteed microseconds wake-up instead of unpredictable millisecond spikes. The other result is the CPU time allocation will sky-rocket, giving higher through-put at the expense of other processes.

## Configuring real-time policy

You have two options:
1. Enable a user to change the scheduling policy
2. Create a group that can change the scheduling policy

### Create Group (Optional)

If you go for option 2 -- first create a group and then add the users who will have privileges to that group:

    groupadd strangeio
    usermod -aG strangeio user

### Set Policy

The user or group needs to have the privilege to run real-time threads. You can give a user or group the ability by adding a configuration file or by editing the _limits.conf_ file. (Fedora, for example, has config files in `/etc/security/limits.d/`):

    vim /etc/sucurity/limits.d/96-strangeio.conf
    or
    vim /etc/security/limits.conf

You probably have to be elevated by `sudo`.

#### User

Add the following line:

    user - rtprio 20

substituting _user_ with the username. This says that the hard and soft real-time thread priority limit is 20 (out of 99).

#### Group

Add the following line:

    @strangeio - rtprio 20

substituting _strangeio_ with the group name. This says that the hard and soft real-time thread priority limit is 20 (out of 99).