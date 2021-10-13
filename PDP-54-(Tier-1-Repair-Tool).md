# Motivation
Data corruption in Pravega’s Tier-1 can happen at any time. In some cases, software bugs and/or unreliable infrastructure can lead to losing or corrupting data in Tier-1, which is the only source of truth to recover Segment Containers in the Segment Store. Today, we have no specific tool to tackle such data corruption situations. The main motivation for this PDP is to design a tool that provides us with the basic primitives to manipulate Tier 1 logs for recovering a Segment Container that suffered a data loss event.

# Requirements
These are the initial set of requirements for the Tier-1 Repair Tool, some of them based on the original Git issue [2281](https://github.com/pravega/pravega/issues/2281):
- The ability to download a (range of) Tier-1 entries.
- The ability to delete (ignore) or replace a (range of) Tier-1 entries with another.
- The manipulation of entries should be done on a separate Tier-1 log, namely “Repair Log”. An Admin user should be able to perform multiple repair operations on that Repair Log without impacting the actual Segment Container. This can allow an Admin to perform dry runs of Segment Container recovery with the Repair Log without impacting the real system.
- Only when the Admin instructs a Segment Container to use the Repair Log upon recovery is when changes may have effect on the real system.
- Ideally, all this logic should be agnostic to the actual Tier-1 implementation (e.g., `DurableLog` level rather than at the `BookkeeperLog` level). This could help us to re-use the same tools for alternative Tier-1 implementations.
- Is important to keep most of the logic for this piece of work at the "client side" (i.e., that can be run via the Admin CLI and the dependencies in there). If we do this, we could also repair Pravega clusters prior to the version where this change in merged.

# Design and Workflow
- The repair of a Segment Container will start with a backup of the original damaged `DurableLog`. This is important in case the Admin makes a mistake on the Repair Log being created:
  - We can create a public `DebugDurableLog` class extending `DurableLog`. To perform the initial backup, we need:
    - Disable the original `DurableLog` (if not done yet).
    - Pick a reserved, unused id for the backup log.
    - Read all the data from the original `DurableLog` and write it to the new one.

- The Admin CLI needs to incorporate the functionality to modify the contents of the original `DurableLog` on the new Repair Log. The workflow should be as follows:
  - Create a new `DebugDurableLog` on a reserved, unused id for the Repair Log.
  - The Admin is supposed to provide one or more commands that will results in the changes of the original `DurableLog` to be instantiated in the Repair Log:
    - These changes (i.e., skip, replace, add operations) will be buffered in memory and applied once the Admin completes the repair commands.
    - For those commands requiring payload (e.g., Append), the tool itself will fill the content with mock data by default. We need to consider whether it is worth it to allow user-generated payloads to be used as input, as it is not strictly required to recover the cluster.
    - Only when the Admin completes the command and confirms the "commit" of the changes, the Repair Log will be created.
- The creation logic of the Repair Log should combine reading the original `DurableLog` and applying the right Admin-specified changes at the right point. This can be implemented as a separate function in `DebugDurableLog` (`createRepairLog()`) that applies a `List<RepairOperations>` while reading the original `DurableLog`:
  - We need to define the `RepairOperation` for a `DurableLog` that instruct the `createRepairFunction()` about how to apply the functions.
  - The Sequence Ids for the repair operations may change with respect to the original ones. This is fine, as this will be essentially a new `DurableLog` fixing the damage of the original one.
- Once the Repair Log is created with the specified Admin changes, it should be possible for the Admin to perform dry runs of Container Recovery on that Repair Log.
- When the Admin is sure that the generated Repair Log will unblock the Segment Container, we need to replace the original damaged `DurableLog` with the Repair Log:
  - First, we need to delete the contents of the original `DurableLog` for the Segment Container (specially the metadata record from Zookeeper).
  - Once the contents of original `DurableLog` are deleted, we need to set update the id of the Repair Log in Zookeeper by the Segment Container id we want to recover.
  - After that, we should be able to enable the `DurableLog` again and expect the Segment Container to recover, this time with the contents of the Repair Log.
- Note that we keep a backup of the original `DurableLog`. In the case the Segment Container shows unexpected problems recovering from Repair Log, we could perform the same operation again departing from the same initial state.

# Assumptions
- Initially, this PDP assumes that the main objective is to get the system in working state. This means that other topics, like re-creating operations with the actual input of user data is a secondary (or at least separate) goal.
- This work does not help the Admin on how to repair a damaged `DurableLog`. In other words, we assume from the Admin a sufficient level of expertise to identify the root cause of the data loss or corruption and apply the right set of changes in the Repair Log to get the system back to work with minimal impact on user data. Again, a guideline Admin on this topic can be addressed separately.

# Limitations
- Tier-1 log implementations (e.g., Bookkeeper) do not support entry edits. This means that all the operations in the Repair Log need to be copy-on-write. For large logs, this could be time consuming, as the original log should be read, and then the Repair Log written.
- There are many types of data loss/corruption. The current approach can help to data loss problems in Tier-1 as long as `DurableLog` can read data from the underlying Tier-1 implementation (missing, duplicated, partially written entries). However, this tool cannot go beyond what is readable for a `DurableLog` (i.e., a loss of a Bookkeeper Ledger metadata in Zookeeper cannot be addressed with this tool).

# Discarded Approaches
n/a

# References
- Original issue and discussion: [2281](https://github.com/pravega/pravega/issues/2281)




