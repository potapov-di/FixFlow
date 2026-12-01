# Business Rules

| ID | Правило |
|---|---|
| BR-01 | Заявка содержит имя, телефон, тип устройства и описание проблемы |
| BR-02 | Каждая заявка имеет уникальный ID |
| BR-03 | Новая заявка получает NEW |
| BR-04 | Ремонт создаётся только для существующей заявки |
| BR-05 | Активный ремонт имеет назначенного мастера |
| BR-06 | Статус меняет только уполномоченный сотрудник |
| BR-07 | Остаток запчасти не может быть отрицательным |
| BR-08 | Списание возможно только при достаточном остатке |
| BR-09 | SKU уникален |
| BR-10 | Завершённый ремонт не возвращается в активное состояние обычным переходом |
| BR-11 | Изменение статуса сохраняется в истории |
| BR-12 | Повтор операции списания не должен приводить к двойному списанию; целевая версия использует idempotency key |

## State transitions
```mermaid
stateDiagram-v2
    [*] --> ASSIGNED
    ASSIGNED --> DIAGNOSIS
    DIAGNOSIS --> IN_PROGRESS
    DIAGNOSIS --> WAITING_PARTS
    WAITING_PARTS --> IN_PROGRESS
    IN_PROGRESS --> WAITING_PARTS
    IN_PROGRESS --> COMPLETED
    ASSIGNED --> CANCELLED
    DIAGNOSIS --> CANCELLED
    WAITING_PARTS --> CANCELLED
    COMPLETED --> [*]
    CANCELLED --> [*]
```
