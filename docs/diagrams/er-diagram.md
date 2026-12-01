# Entity Relationship Diagram

```mermaid
erDiagram
  USER ||--o{ REPAIR_REQUEST : creates
  REPAIR_REQUEST ||--o| REPAIR : has
  USER ||--o{ REPAIR : assigned_master
  REPAIR ||--o{ REPAIR_PART : consumes
  PART ||--o{ REPAIR_PART : used_in
  REPAIR ||--o{ REPAIR_STATUS_HISTORY : has
  USER {
    string id PK
    string email
    string password_hash
    string role
  }
  REPAIR_REQUEST {
    string id PK
    string customer_id
    string phone
    string device_type
    string description
    string status
  }
  REPAIR {
    string id PK
    string request_id
    string master_id
    string status
  }
  PART {
    string sku PK
    string name
    int quantity
  }
  REPAIR_PART {
    string id PK
    string repair_id
    string sku
    int quantity
  }
  REPAIR_STATUS_HISTORY {
    string id PK
    string repair_id
    string old_status
    string new_status
    datetime changed_at
  }
```

ERD логическая. В физической микросервисной модели связи между разными базами реализуются API и событиями, не SQL foreign keys.
