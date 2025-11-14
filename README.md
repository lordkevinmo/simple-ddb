## Simple-DDB

A lightweight, educational implementation of a DynamoDB-inspired distributed key-value store, built from scratch in Rust.
This is a pet project to learn about distributed system, and database internals while deepen my skills in Rust.
Therefore, I prioritize depth over breadth, implementing fewer features but understanding every line of code and design
decision.

## Learning Objectives
### Core competencies
* Gain proficiency writing production ready asynchronous Rust code. Writing fairly complex system with multiple crates,
  proper testing (unit testing, integration testing, ...)
* Master distributed system concept such as consensus algorithms, causal ordering, CAP trade-offs, debugging (profiling,
  tracing, chaos engineering), cell architecture
* Master database internals concepts such as Write Ahead Log (WAL), B-Trees, LSM, storage engine design, proptest, etc...

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│                  (DynamoDB-Compatible API)                   │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                    Coordinator Node                          │
│  • Request routing      • Quorum coordination                │
│  • Conflict resolution  • Hinted handoff                     │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
┌───────▼──────┐  ┌──────▼─────┐  ┌──────▼─────┐
│   Node A     │  │   Node B   │  │   Node C   │
│              │  │            │  │            │
│  ┌────────┐  │  │  ┌────────┐│  │  ┌────────┐│
│  │MemTable│  │  │  │MemTable││  │  │MemTable││
│  └────┬───┘  │  │  └────┬───┘│  │  └────┬───┘│
│       │      │  │       │    │  │       │    │
│  ┌────▼───┐  │  │  ┌────▼───┐│  │  ┌────▼───┐│
│  │SSTable │  │  │  │SSTable ││  │  │SSTable ││
│  │  L0-L6 │  │  │  │  L0-L6 ││  │  │  L0-L6 ││
│  └────────┘  │  │  └────────┘│  │  └────────┘│
│              │  │            │  │            │
│  ┌────────┐  │  │  ┌────────┐│  │  ┌────────┐│
│  │  WAL   │  │  │  │  WAL   ││  │  │  WAL   ││
│  └────────┘  │  │  └────────┘│  │  └────────┘│
└──────────────┘  └────────────┘  └────────────┘

```
## Resources
I am writing this code while reading some documentations. I believe it is the easiest way for me to master the topics 
better.
- [Database Internals](https://learning.oreilly.com/library/view/database-internals/9781492040330/) - Alex Petrov
- [Designing Data-Intensive Applications](https://learning.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) - Martin Kleppmann
- [Dynamo: Amazon’s Highly Available Key-value Store ](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [The Log-Structured Merge-Tree (LSM-Tree)](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- [Bigtable: A Distributed Storage System for Structured Data](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- [Rocks DB](https://github.com/facebook/rocksdb)
- [TiKV](https://github.com/tikv/tikv)
- [Cassandra](https://github.com/apache/cassandra)
