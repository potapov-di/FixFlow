# System Architecture Diagram

```mermaid
flowchart TB
  User[Клиент / Сотрудник] --> GW[API Gateway]
  subgraph Services[Микросервисы]
    Auth[Auth Service]
    Users[User Service]
    Req[Request Service]
    Rep[Repair Service]
    Inv[Inventory Service]
    Notif[Notification Service - план]
  end
  GW --> Auth
  GW --> Users
  GW --> Req
  GW --> Rep
  GW --> Inv
  Rep -->|REST: проверка заявки| Req
  Rep -.->|RepairStatusChanged| Notif
  Auth --> ADB[(Auth DB)]
  Users --> UDB[(User DB)]
  Req --> QDB[(Request DB)]
  Rep --> RDB[(Repair DB)]
  Inv --> IDB[(Inventory DB)]
  Notif --> NDB[(Notification DB)]
```
