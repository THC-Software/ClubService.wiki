```mermaid
classDiagram
   class IEventHandler
   class ChainEventHandler
   class TennisClubEventHandler
   class AdminEventHandler
   class MemberEventHandler

   IEventHandler *-- ChainEventHandler
   IEventHandler <|.. ChainEventHandler
   IEventHandler <|.. TennisClubEventHandler
   IEventHandler <|.. AdminEventHandler
   IEventHandler <|.. MemberEventHandler
```