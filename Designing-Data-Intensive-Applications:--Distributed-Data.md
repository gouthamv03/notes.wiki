## Topics

## Scaling to Higher Load

Reasons to have data distributed on multiple machines:
1. Scalability: Increase in load can be handled by spinning more machines up
2. Fault tolerance: Failure in one or more machines, doesn't bring down the system
3. Latency: Geographically distributed data centers provide faster access in different regions

### How to scale?
*** Vertical scaling:**

Add more CPU, memory, disk to build a single large machine. Single OS manages all these.

_Shared memory architecture_: All components treated as a single machine. Drawbacks:

1. Cost doesn't scale linearly
2. Bottlenecks makes it difficult to be twice as fast even with twice the specs
3. Can hot-swap some components without shutting down the system. But it's not geographically distributed

_Shared disk architecture_: Disk is distributed and connected over fast network. Contention and lock-overhead limit the scalability

*** Horizontal scaling**

_Shared nothing architecture_: