# Hermes messages
Hermes services, tasks and `RDVInterface` can receive and handle internal messages, identified by a registered mask and type.

`HermesInterface` owns a message dispatcher object that adds and deletes messages to/from queues. The mask identifies target handler, type identifies a single message and tied behaviour.

The messages are then processed in `step()` methods of any service implementing `Hermes::BaseService` or any task implementing `Task`, although the mask for tasks is always 0.

Internally the message data is stored in pointer buffers; there are separate buffers for mask, type and user data read in that order.

## Handlers

| ID  | Handler mask | Service (handler)|
| --- | ------------ | ---------------- |
| 4   | 0            | Matchmaking      |
| 7   | 0x8081       | MatchmakingRDV2  |
| 8   | 0, 1         | PlatformListener |
| 10  | 0            | Authentication   |
| 12  | 0, 0x44      | Contact          |
| 20  | 1            | MetaSession      |
| 21  | 0            | GameInfo         |
| 22  | 0            | OnlineSDK        |
| 23  | 1            | Statistics       |
| 25  | 0            | Messaging        |
| 25  | 0            | Messaging        |
| -   | 5            | RDVInterface     |
| -   | 0            | Task             |


