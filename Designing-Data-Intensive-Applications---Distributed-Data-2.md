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
