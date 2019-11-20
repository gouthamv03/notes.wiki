## Topics

[Scaling to Higher Load](https://github.com/gouthamv03/notes/wiki/Designing-Data-Intensive-Applications:--Distributed-Data#scaling-to-higher-load)

[Replication](https://github.com/gouthamv03/notes/wiki/Designing-Data-Intensive-Applications:--Distributed-Data#replication)

## Scaling to Higher Load

Reasons to have data distributed on multiple machines:
1. Scalability: Increase in load can be handled by spinning more machines up
2. Fault tolerance: Failure in one or more machines, doesn't bring down the system
3. Latency: Geographically distributed data centers provide faster access in different regions

### How to scale?
**Vertical scaling**

Add more CPU, memory, disk to build a single large machine. Single OS manages all these.

_Shared memory architecture_: 

All components treated as a single machine. Drawbacks:

1. Cost doesn't scale linearly
2. Bottlenecks makes it difficult to be twice as fast even with twice the specs
3. Can hot-swap some components without shutting down the system. But it's not geographically distributed

_Shared disk architecture_: Disk is distributed and connected over fast network. Contention and lock-overhead limit the scalability

**Horizontal scaling**

_Shared nothing architecture_: 

Several nodes exist, each with their own system configurations and connected over the network. Coordination between these systems happens on a software level. They can be spawned independently to provide scale and can be geo-distributed. Drawbacks:

1. Need to be careful with application design. DB can't hide some constraints of such systems

### Replication Versus Partitioning

* Replication: Make a copy of the data in different nodes
* Partitioning: Split the data into several partitions and assign to different nodes called shards

Eg. System that has data split into partitions, with each partition replicated one or more times.

## Replication

Replication means copying over the entire dataset to each node. The main challenge is in handling changes to the replicated data or keeping nodes in sync. Three popular algorithms for replicating changes between nodes:

* Single-leader
* Multi-leader
* Leaderless replication

### Leaders and followers
Each node that stores a copy of the database is called a replica. With multiple replicas, we need to update each replica on a change. Most common solution is Leader-based replication (AKA leader/follower or active/passive or master/slave).
1. Leader is chosen and handles all write requests. During a write, leader updates its local storage and then streams the change log to the Follower nodes.
2. Follower nodes process the writes in the same order they are received.
3. Client can send read requests to Leader or Followers.
Used by Postgres, Mysql, Mongo and also message-brokers Kafka, RabbitMq.

**Synchronous vs Asynchronous replication**

* Synchronous: Leader waits for Follower to process the change before returning OK to the client. Advantage is that all nodes have the newest copy. Disadvantage is the delay and possible halt if followers don't respond.
* Asynchronous: Leader does not wait for Followers to process the change before returning OK to the client. Advantage is the fast response time. Disadvantage is that data might be completely lost if Leader fails or Followers are not able to update. This is still widely used.
* Semi-Synchronous: Leader waits for one follower to respond. It is impractical for all followers to be synchronous: any one node outage would cause the whole system to grind to a halt. In practice, if you enable synchronous replication on a database, it usually means that one of the followers is synchronous, and the others are asynchronous. If the synchronous follower becomes unavailable or slow, one of the asynchronous followers is made synchronous. This guarantees that you have an up-to-date copy of the data on at least two nodes: the leader and one synchronous follower.

**Setting up new followers**

When a follower node is added to handle additional load, it needs to replicate data on the Leader. We can't lock the database to further updates while this copy is happening. So this is done by copying a snapshot of the leader's database at a certain time. Then requesting the Leader for any updates since the snapshot-time. Once the follower has _caught-up_, it can process updates normally.

**Handling Node Outages**

* Follower node goes down: Catch-up recovery: Request leader for any updates since the last time data was received. Catch-up to the current writes and process normally
* Leader node goes down: Failover: Promote a Follower to be a Leader. Client writes should be pointed to the new leader. Followers start processing data from the new Leader.

An automatic failover process usually consists of the following steps:

1. Determining that the leader has failed: Several things can go wrong. Monitor for those and assume no response in some time interval implies that the Leader is dead
2. Choosing a new leader: Can be done by election between Follower nodes or by a separate Controller node. Best candidate is the one with latest writes.
3. Reconfigure system to use new leader: Clients should send data to the new leader. Old leader should not come back up and behave like a leader. It should recognize the new leader and become a Follower node.

Possible problems include:
1. If Follower does updates asynchronously, data from Leader may not have been updated. In the meantime, new leader will have accepted writes that could conflict with old leader. In this case, old leader's data is usually just dropped.
2. When data is shared with other dependent systems via primary keys, for eg, inconsistencies can happen. Previous leader in this DB writes some data and another DB keeps track using primary key. Previous leader dies and its data is thrown. New leader uses same primary keys which may point to inconsistent data in the other DB. 
3. Two nodes start acting as leaders causing data corruption. Called split-brain. Need to convert one leader to follower safely.
4. Wait time before declaring a leader dead should be balanced. Short timeout can cause unnecessary timeouts during heavy system or network load.

### Implementation of Replication Logs

**Statement-based replication** : 
Send the write statement to the followers. For a relational database, this means that every INSERT, UPDATE, or DELETE statement is forwarded to followers who process the statements. There are problems with statements like RAND or NOW that may cause different execution outputs on each Follower. Statements that use an conditional like WHERE should be executed exactly in sequence. This is a problem when there are multiple concurrently executing transactions. Other replication techniques are preferred.

**Write-Ahead Log (WAL) shipping** : 
Log file is used as an append-only data store for different databases. This can be streamed to followers, who can process and save data in the same way as the leader. The disadvantage is that WAL is low-level and describes which disk blocks changed. When database storage format changes between DB versions, followers and leaders on different versions won't interpret the WAL correctly. It would result in downtimes during upgrade

**Logical (row-based) log replication** : 
An alternative is to use different log formats for replication and for the storage engine, which allows the replication log to be decoupled from the storage engine internals. This _logical log_ for a relational database is usually a sequence of records describing writes to database tables at the granularity of a row. Since it is decoupled upgrades can happen without downtime and this data can even be shipped to external systems.

**Trigger-based replication** : 
A trigger lets you register custom application code that is automatically executed when a data change happens. That external process can then apply any necessary application logic and replicate the data change to another system. It has a higher cost, so may be only for specific use-cases.

### Replication Lag
When leader handles writes and replicates data on followers, we can redirect read requests to the followers.
In case of asynchronous replication, there is a lag between a leader receiving a write and a follower getting the update. So older data may be returned by the follower. This inconsistency is just a temporary state, the followers will eventually catch up and become consistent with the leader. Hence, the term eventual consistency.

**Reading Your Own Writes**

Sometimes a user wants to update a piece of info and see it updated on his page. This is called _Read-after-write_ consistency. With a scheme like eventual consistency, writes are to a leader may not have propagated to followers. So reads may not return the latest change. To avoid this:
1. Application can read from the leader for the user who is writing data
2. Application can track when the last update happens and always read from leader for the next minute
3. Application can pass a timestamp of its last write. Reads are to be done only from followers who have an updated timestamp of this time. The timestamp could be a logical timestamp (something that indicates ordering of writes, such as the log sequence number) or the actual system clock.
4. If datacenters are spread out, data needs to get routed to the leader. If Read-after-write needs to be maintained across devices, we can't use a timestamp read from the client because the clients are different

**Monotonic Reads**

If a user reads from replicas with different lags, we may see information moving back in time. Comments disappear, pages change etc. To avoid this, a schema called _Monotonic reads_ is used. This doesn't guarantee strong consistency, but atleast guarantees that data moves forward in time. One way of achieving monotonic reads is to make sure that each user always makes their reads from the same replica (different users can read from different replicas).

**Consistent Prefix Reads**

Another anomaly could be where lag causes causality to not be met. Eg. Answer showing up before a Question. This requires a guarantee of _consistent prefix reads_. This guarantee says that if a sequence of writes happens in a certain order, then anyone reading those writes will see them appear in the same order. This is a particular problem in partitioned (sharded) databases. Different partitions operate independently, so there is no global ordering of writes. One solution is to make sure that writes that are related to each other are written to the same partition.

**Solutions for Replication Lag**
Transactions exist: they are a way for a database to provide stronger guarantees so that the application can be simpler. These have been there on single-node systems for a long time, but have been abandoned in favor of performance and availability.

### Multi-Leader Replication
