# Motivation
Data corruption in Pravega’s Tier-1 can happen at any time. In some cases, software bugs and/or unreliable infrastructure can lead to losing or corrupting data in Tier-1, which is the only source of truth to recover Segment Containers in the Segment Store. Today, we have no specific tool to tackle such data corruption situations. The main motivation for this PDP is to design a tool that provides us with the basic primitives to manipulate Tier 1 logs for recovering a Segment Container that suffered a data loss event.

# Requirements
These are the initial set of requirements for the Tier-1 Repair Tool, some of them based on the original Git issue [2281](https://github.com/pravega/pravega/issues/2281):
- The ability to download a (range of) Tier-1 entries.
- The ability to delete (ignore) or replace a (range of) Tier-1 entries with another.
- The manipulation of entries should be done on a separate Tier-1 log, namely “Repair Log”. An Admin user should be able to perform multiple repair operations on that Repair Log without impacting the actual Segment Container. This can allow an Admin to perform dry runs of Segment Container recovery with the Repair Log without impacting the real system.
- Only when the Admin instructs a Segment Container to use the Repair Log upon recovery is when changes may have effect on the real system.
- Ideally, all this logic should be agnostic to the actual Tier-1 implementation (e.g., `DurableDataLog` level rather than at the `BookkeeperLog` level). This could help us to re-use the same tools for alternative Tier-1 implementations.
- Is important to keep most of the logic for this piece of work at the "client side" (i.e., that can be run via the Admin CLI and the dependencies in there). If we do this, we could also repair Pravega clusters prior to the version where this change is merged.

# Design and Workflow
- The repair of a Segment Container will start with a backup of the original damaged `DurableDataLog`. This is important in case the Admin makes a mistake on the Repair Log being created:
  - To perform the initial backup, we need:
    - Disable the original `DurableDataLog` (if not done yet).
    - Pick a reserved, unused id for the backup log.
    - Read all the data from the original `DurableDataLog` and write it to the new one.

- The Admin CLI needs to incorporate the functionality to modify the contents of the original `DurableDataLog` on the new Repair Log. The workflow should be as follows:
  - Create a new `DurableDataLog` on a reserved, unused id for the Repair Log.
  - The Admin is supposed to provide one or more commands that will result in the desired changes of the original `DurableDataLog` to be instantiated in the Repair Log:
    - These changes (i.e., skip, replace, add operations) will be buffered in memory and applied once the Admin completes the repair commands.
    - For those commands requiring payload (e.g., Append), the tool itself will fill the content with mock data as a first step. As a second phase, we need to consider whether it is worth it to allow user-generated payloads to be used as input in the tool or if the tool should assist the user to create the contents.
    - Only when the Admin completes the command and confirms the "commit" of the changes, the Repair Log will be created.
- The creation logic of the Repair Log should combine reading the original `DurableLog` and applying the right Admin-specified changes at the right point. This can be implemented by applying a `List<RepairOperations>` while reading the original `DurableDataLog` in an "on-line" fashion:
  - We need to define the `RepairOperation`s for a `DurableLog` that instruct the processing logic about how to apply the edits on the Original log.
  - The Sequence Ids for the repair operations may change with respect to the original ones. This is fine, as this will be essentially a new `DurableDataLog` fixing the damage of the original one.
- Once the Repair Log is created with the specified Admin changes, it should be possible for the Admin to perform dry runs of Container Recovery on that Repair Log.
- When the Admin is sure that the generated Repair Log will unblock the Segment Container, we need to replace the original damaged `DurableDataLog` with the Repair Log:
  - First, we need to delete the contents of the original `DurableLog` for the Segment Container (specially the metadata record from Zookeeper).
  - Once the contents of original `DurableLog` are deleted, we need to set update the metadata of the Original Log in Zookeeper by the metadata of the Repair Log.
  - After that, we should be able to enable the `DurableDataLog` again and expect the Segment Container to recover, this time with the contents of the Repair Log. The recovery logic should allow reading Operations belonging to the special log id related to the Repair Log.
- Note that we keep a backup of the original `DurableLog`. In the case the Segment Container shows unexpected problems recovering from Repair Log, we could perform the same operation again departing from the same initial state.

# Assumptions
- Initially, this PDP assumes that the main objective is to get the system in working state. This means that other topics, like re-creating operations with the actual input of user data is a secondary (or at least separate) goal.
- This work does not help the Admin on how to repair a damaged `DurableDataLog`. In other words, we assume from the Admin a sufficient level of expertise to identify the root cause of the data loss or corruption and apply the right set of changes in the Repair Log to get the system back to work with minimal impact on user data. Again, a guideline Admin on this topic can be addressed separately.

# Limitations
- Tier-1 log implementations (e.g., Bookkeeper) do not support entry edits. This means that all the operations in the Repair Log need to be copy-on-write. For large logs, this could be time consuming, as the original log should be read, and then the Repair Log written.
- There are many types of data loss/corruption. The current approach can help to data loss problems in Tier-1 as long as `DurableDataLog` can read data from the underlying Tier-1 implementation (missing, duplicated, partially written entries). However, this tool cannot go beyond what is readable for a `DurableDataLog` (i.e., a loss of a Bookkeeper Ledger metadata in Zookeeper cannot be addressed with this tool).
- Given that both the Repair and Debug logs are reserved log ids, there should be only one repair operation at a time (i.e., 2 admins cannot attempt to perform parallel repair operations in the system).

# Discarded Approaches
n/a

# References
- Original issue and discussion: [2281](https://github.com/pravega/pravega/issues/2281)




