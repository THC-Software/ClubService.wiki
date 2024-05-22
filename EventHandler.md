```mermaid
classDiagram
   class IEventHandler
   class ChainEventHandler {
      List~IEventHandler~ EventHandlers
   }
   class TennisClubEventHandler
   class AdminEventHandler
   class MemberEventHandler

   IEventHandler "*" -- ChainEventHandler
   IEventHandler <|.. ChainEventHandler
   IEventHandler <|.. TennisClubEventHandler
   IEventHandler <|.. AdminEventHandler
   IEventHandler <|.. MemberEventHandler
```