# Proposal for implementation of a new Segment level reader

**Status**: Under Discussion

**Related issues**:  #TBD

## Motivation

The current Pravega event stream reader client is very self-contained, all the internal complication is secretly done within Pravega client, while only exposing the stream-level API to end users. This seems enough for the Java client users, however, the hiding of the internals does not help on the integration of the computing engines, as they want to manage the read progress themselves per task to have a nice end-to-end checkpoint-based recovery story.

This reader design is because Pravega has the ability of segment auto-scale with ingestion load to split and merge segments. This forces Pravega client to handle the segment split/merge and also rebalance between segment output streams, and therefore, we have introduced the reader group terms to synchronize all these things.

In order to support computing engines better, we need to design a new reader interface from an angle of a computing engine to see how we can support them better, which here proposes a design of a segment level reader. 

There are multiple reasons for which users or Pravega may want a new Segment level reader.
1. Integration for ecosystem: Both Spark and Flink connectors would expect a source connector to implement its interface by a discovery and then distribution model of the read workload. Such distribution would require the downstream messaging system to provide a way to read from a physical portion of data, e.g. Segment in Pravega.

ref:

https://cwiki.apache.org/confluence/display/FLINK/FLIP-27%3A+Refactor+Source+Interface

https://issues.apache.org/jira/browse/SPARK-15689

2. Closer to Kafka client model: Some Kafka applications use the `assign(Partition)` interface in the `KafkaConsumer` to read from a specific partition in a Kafka topic. This also helps to narrow the gap in Kafka adapter.

## Approaches

As we do not want to break the compatibility of the old client, we need to introduce a new package for the new client interfaces. There are two choices.

### Implement the client logic same as the rust client reader.

In the rust client, we have a similar logic for segment reader. A reader can actively get a segment slice, and then read events by iterating the slice. It fixes part of the problem of the segment reader, but it still use the reader group to synchronize the progress, which does not fit the model. Besides, the active segment get is not enough, giving a total set of active segments is preferred. So we would not choose this option.

### Implement a new set of client interface
For the integration of the computing engines, we need to offer a new set of interfaces.

The general idea is to have these things:

In the reader, we need to have a way to assign one or more segments and perform read on it. During the read, it would need to maintain a offset map of all the assigned segments for the read progress. The API caller needs to maintain its offset map as the progress for processing as well. If a reader stops and comes back later, it can choose to restart from a persisted position.

To orchestrate each reader’s progress, the readers are still organized under a reader group, identified with a name. A group contains one or more readers. In general, when you scale up your application, it creates a consumer joining the same group. Each record from a stream is only received once per reader group, by a specific reader from that group. On the reader group level, we would need a method to get the current stream segments from a stream.

The draft API would be like below.


```java
/*
   This class needs to be stateless(no state to persist) to better support a partial recovery. 
*/
public class ReaderGroupV2 {
    String name;
    
    List<Segment> finished;

    /*
       Internally recorded for tracking the segments from the subscribed streams
       Enhancement: For new scaling segments, there should be either a backend or a public method call to update based on the finished segments(When predecessor segments finished, add the successor).
    */
    @Getter
    List<SegmentRange> unassigned;

    /*
       Get all the unassigned segments from the subscribed streams,
       update the segment ranges in the implementation
    */
    void subscribe(List<Stream> streams);
    void subscribe(Stream stream);
    void subscribe(List<Stream, StreamCut, StreamCut> streamWithCuts);

    void addReader(SegmentEventReader reader);
    void removeReader(SegmentEventReader reader);
}
```

```java
public class SegmentEventReader {

    /*
       Internally kept to record the byte offset of each assigned segment for the read progress
    */
    Map<SegmentRange, long> offsetMap;

    /*
       Assign one or more segments to the reader
       Add these SegmentRanges into the map as well.

       Maybe throw exception when slices has already assigned in readers in the same group.
    */
    void assign(List<SegmentRange> slices);

    /*
       Read events for all assigned segments, read a reasonable amount of data out in order async
       EventRead needs to contain the segment and offset information for the caller to make up its own offsetMap.

       @return events with Segment and offset in order
    */
    Iterator<EventRead> readNextEvents();

    /*
       Update the internal offsetMap, when it reaches the end of a segment, inform the reader group with its finished segment to update its unassigned.
    */
    void commit(Map<SegmentRange, long> offsets);

    /*
       Close all connections
    */
    void close();
}

```

### How user use this reader

```java
ReaderGroupV2 rg = new ReaderGroup("rg-name");

rg.subscribe(Stream.of("scope", "stream"));

// if 2 readers in RG
SegmentEventReader reader1 = new SegmentEventReader();
SegmentEventReader reader2 = new SegmentEventReader();
rg.addReader(reader1);
rg.addReader(reader2);

// Initial assignment
// Call once for a fixed stream
// Call periodically in a backend thread for an auto-scale stream
checkReassign()

class ReaderRunnable implements Runnable {
   SegmentEventReader reader;

   public ReaderRunnable(SegmentEventReader reader) {
      this.reader = reader;
   }

   @Override
   public void run() {
      while (true) {
         Iterator<EventRead> eventReads = reader.readNextEvents();
         eventReads.forEachRemaining( e -> print(e.getEvent()));
      }
   }
}

ReaderRunnable r = new ReaderRunnable();

// Reader 1 on Thread 1
new Thread(r).start();

// Reader 2 on Thread 2
new Thread(r).start();

void checkReassign() {
   List<SegmentRange> current = rg.getUnassigned();
   if (current != null) {
      for (int i=0; i < segments.size(); i++) {
         if (i % 2 == 0) {
            reader1.assign(segments[i]);
         } else {
            reader2.assign(segments[i]);
         }
      }
   }
}
```

## How Flink connectors integrate with this new API

### Flink
Split maps to a SegmentRange, the enumerator manages a reader group and reader assignment.

## How to deal with the auto scale segments

When we read till the end of a segment, the reader needs to unassign the segment and inform the reader group to remove this segment as well, and the reader group would need to update its unassigned segments to see if there are any new successor segments that are available to read. Successor segments can be added only when all their predecessor segments are finished reading.

The downstream readers needs to actively assign the new segments to continue reading.

## Development plan

1. We focus on the fixed number of segments that do not need to periodically or actively check the segment information. This can give us the basic functionality for the downstream connectors to integrate.
2. We add the controller call and logics to handle auto-scaling.
3. Still open: Develop an automatic assign method on the reader group for all readers based on load balance.
4. Still open: Support a `void commit(Map<SegmentRange, long> offsets);` method that informs Pravega back of the processing succeeded, but this map also needs to be internally persisted, so when reader recovers, it can go back to its last-committed position.