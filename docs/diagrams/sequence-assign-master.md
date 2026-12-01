# Sequence — назначение мастера

```mermaid
sequenceDiagram
  actor Диспетчер
  participant GW as Gateway
  participant Rep as Repair Service
  participant Req as Request Service
  participant DB as Repair DB
  Диспетчер->>GW: POST /repairs
  GW->>Rep: request_id, master_id
  Rep->>Req: GET /requests/{id}
  alt Заявка существует
    Req-->>Rep: 200 + заявка
    Rep->>DB: INSERT repair
    DB-->>Rep: repair_id
    Rep-->>GW: 201 Created
    GW-->>Диспетчер: Данные ремонта
  else Заявка отсутствует
    Req-->>Rep: 404
    Rep-->>GW: 404
    GW-->>Диспетчер: Не найдена
  end
```
