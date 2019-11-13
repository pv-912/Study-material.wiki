
**Conflicting operations**: Two operations are said to be conflicting if all conditions satisfy:
* They belong to different transactions
* They operate on the same data item
* At Least one of them is a write operation

A **transaction** is a single logical unit of work which accesses and possibly modifies the contents of a database. Transactions access data using read and write operations. In order to maintain consistency in a database, before and after transaction, certain properties are followed. These are called ACID properties.
* **Atomicity**: As a transaction is set of logically related operations, either all of them should be executed or none.
* **Consistency** This means that integrity constraints must be maintained so that the database is consistent before and after the transaction. It refers to correctness of a database. 
* **Isolation** This property ensures that multiple transactions can occur concurrently without leading to inconsistency of database state. Transactions occur independently without interference. Changes occurring in a particular transaction will not be visible to any other transaction until that particular change in that transaction is written to memory or has been committed. This property ensures that the execution of transactions concurrently will result in a state that is equivalent to a state achieved these were executed serially in some order.
* **Durability:** This property ensures that once the transaction has completed execution, the updates and modifications to the database are stored in and written to disk and they persist even if system failure occurs.

[**LOCKING**](https://www.geeksforgeeks.org/implementation-of-locking-in-dbms/)

**Graph Based Locking** Advantage –
* Ensures Conflict Serializable Schedule.
* Ensures Deadlock Free Schedule
* Unlocking can be done anytime

Disadvantage –
* Unnecessary locking overheads may happen sometimes, like if we want both D and E, then at least we have to lock B to follow the protocol.
* Cascading Rollbacks is still a problem. We don’t follow a rule of when Unlock operation may occur so this problem persists for this protocol.

**Categories of Two Phase Locking**

**Strict 2-PL**–This requires that in addition to the lock being 2-Phase all Exclusive(X) Locks held by the transaction be released until after the Transaction Commits.

**Rigorous 2-PL** –This requires that in addition to the lock being 2-Phase all Exclusive(X) and Shared(S) Locks held by the transaction be released until after the Transaction Commits.

**Conservative 2-PL** – A.K.A Static 2-PL, this protocol requires the transaction to lock all the items it access before the Transaction begins execution by predeclaring its read-set and write-set. 

**Starvation in DBMS** - Reasons of Starvation –
* If waiting scheme for locked items is unfair. ( priority queue )
* Victim selection. ( same transaction is selected as a victim repeatedly )
* Resource leak.
* Via denial-of-service attack.

What are the solutions to starvation –
* Increasing Priority –Starvation occurs when a transaction has to wait for an indefinite time, In this situation, we can increase the priority of that particular transaction/s. But the drawback with this solution is that it may happen that the other transaction may have to wait longer until the highest priority transaction comes and proceeds.
* Modification in Victim Selection algorithm 
* First Come First Serve approach
* Wait for die and wound wait scheme

[DB recovery techniques](https://www.geeksforgeeks.org/database-recovery-techniques-in-dbms/)