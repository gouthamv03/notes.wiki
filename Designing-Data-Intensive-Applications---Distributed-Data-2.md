## Topics

[Transactions](https://github.com/gouthamv03/notes/wiki/Designing-Data-Intensive-Applications---Distributed-Data-2#transactions)

## Transactions
Failures are an integral part of a system. Unexpected system, network, OS or application issues can cause data loss or corruption. Fault-tolerance mechanisms are a lot of work, so transactions are the preferred method of simplifying these issues.
A _Transaction_ is a way for an application to group several reads and writes together into a logical unit. This set of operations either execute successfully (commit) or the entire thing fails even if one operation fails (abort, rollback). The application can then retry writes to the DB. It avoids the complicated problem of partial failure - some operations succeed, some fail.

## ACID
Acronym for Atomicity, Consistency, Isolation, and Durability

### Atomicity

ACID atomicity describes what happens if a client wants to make several writes, but a fault occurs after some of the writes have been processed. If the writes are grouped together into an atomic transaction, and the transaction cannot be completed (committed) due to a fault, then the transaction is aborted and the database must discard or undo any writes it has made so far in that transaction. Atomicity is basically Abortability, in this context.

### Consistency
Idea of ACID consistency is that there are certain statements that must always be true in your application before and after writes. Eg. Credits and Debits always being balanced for an accounting application
Consistency is more a property of the application than that of a DB. Some cases where DB can check is for Uniqueness or foreign key constraints.

### Isolation
Isolation is when concurrent transactions don't step on each others toes. Eg. 2 transactions incrementing the same record should behave as if they happened one after another. It is the appearance of _serializability_ even when operations might have happened concurrently.

### Durability
Durability is the promise that once a transaction has committed successfully, any data it has written will not be forgotten, even if there is a hardware fault or the database crashes. In practice, there is no one technique that can provide absolute guarantees. There are only various risk-reduction techniques, including writing to disk, replicating to remote machines, and backups — and they can and should be used together.

## Single and Multi-object writes
Guarantees of Atomicity and Isolation talk about transactions being comprised of multiple writes. This is usually needed when multiple records are updated together. Eg. Email app with separate table to track unread mails and a separate one for unread mail count.

Multi-object transactions require some way of determining which read and write operations belong to the same transaction. In relational databases, that is typically done based on the client’s TCP connection to the database server: on any particular connection, everything between a BEGIN TRANSACTION and a COMMIT statement is considered to be part of the same transaction OR a unique transaction ID is maintained to group them.

### Single-object writes
Atomicity guarantees also apply to single objects. Eg. Large file being updated and network or power fails. Large file being updated and a read starts which loads partial data from it. To avoid these, storage engines almost universally aim to provide atomicity and isolation on the level of a single object.

Atomicity is implemented with Log file for recovery. Isolation can be implemented using a lock on each object , allowing only one thread to access an object at any one time. Some DBs offer Atomic operations like Increment or Compare-and-Set, which act as useful 'lightweight' transactions.

### Multi-object writes
Atomicity is required for multi-object writes. RDBMS have foreign key references that need to be updated in sync. Document databases usually have different documents that may refer to each other in a similar way.

### Handling errors and aborts
ACID databases work on the philosophy that if the database is in danger of violating its guarantee of atomicity, isolation, or durability, it would rather abandon the transaction entirely than allow it to remain half-finished. Databases with leaderless replication usually don't guarantee this, instead providing a best-effort guarantee. On failure, there may be partial writes. The app should manage recovery on failure.
Although abort-and-retry is popular, it may cause other issues:
1. If transaction succeeded but the Database 'Ack' dint reach the application, it will redo the same operation
2. If transactions are failing due to overload, retry will only make it worse
3. If the commit has other side effects like sending out an email, a retry may result in a re-send of email also. (Two-phase commit can help here)

## Weak Isolation Levels
If two transactions don’t touch the same data, they can safely be run in parallel, because neither depends on the other. Concurrency issues (race conditions) come into play when 2 transactions try to update the same data.

Databases have long tried to hide concurrency issues from developers by providing _Transaction isolation_. Serializable isolation means that the database guarantees that transactions have the same effect as if they ran serially. This is costly though, and many DBs only provide _weak isolation_ and protect against some, not all, types of concurrency issues. The following are some weak isolation levels and problems that can happen with them:

### Read Committed
The most basic level of transaction isolation is read committed. It makes two guarantees:
1. When reading from the database, you will only see data that has been committed (no dirty reads).
2. When writing to the database, you will only overwrite data that has been committed (no dirty writes).

Recap: Committed here means that all operations in that transaction have happened successfully.

Implementation: Dirty writes can be handled by letting a transaction hold a row lock on that object. Another transaction can lock that row only after the previous transaction has completed and released the lock. Dirty reads can be handled in the same way - lock the row value so a write can't change it during read, but this ends up making reads too slow. The more popular option is to save the old value of a row when a write starts, and return the old value for reads until the transaction is committed.

