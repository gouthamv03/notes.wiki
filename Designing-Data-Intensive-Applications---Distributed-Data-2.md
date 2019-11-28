## Topics

[Transactions](https://github.com/gouthamv03/notes/wiki/Designing-Data-Intensive-Applications---Distributed-Data-2#transactions)

## Transactions
Failures are an integral part of a system. Unexpected system, network, OS or application issues can cause data loss or corruption. Fault-tolerance mechanisms are a lot of work, so transactions are the preferred method of simplifying these issues.
A _Transaction_ is a way for an application to group several reads and writes together into a logical unit. This set of operations either execute successfully (commit) or the entire thing fails even if one operation fails (abort, rollback). The application can then retry writes to the DB. It avoids the complicated problem of partial failure - some operations succeed, some fail.

