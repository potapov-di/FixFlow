# Sequence — создание заявки

```mermaid
sequenceDiagram
  actor Клиент
  participant GW as API Gateway
  participant RS as Request Service
  participant DB as Request DB
  Клиент->>GW: POST /requests
  GW->>RS: Данные заявки
  RS->>RS: Валидация
  alt Данные корректны
    RS->>DB: INSERT request
    DB-->>RS: ID
    RS-->>GW: 201 Created
    GW-->>Клиент: ID + NEW
  else Ошибка валидации
    RS-->>GW: 422
    GW-->>Клиент: Ошибка полей
  end
```
