# Data Model

## Логические сущности

### User
`id`, `email`, `password_hash`, `role`, `is_active`, `created_at`.

### RepairRequest
`id`, `customer_id`, `customer_name`, `phone`, `device_type`, `description`, `status`, `created_at`.

### Repair
`id`, `request_id`, `master_id`, `status`, `started_at`, `completed_at`.

### Part
`sku`, `name`, `quantity`, `updated_at`.

### RepairPart
`id`, `repair_id`, `sku`, `quantity`.

### RepairStatusHistory
`id`, `repair_id`, `old_status`, `new_status`, `changed_by`, `changed_at`.

## Размещение по сервисам
- Auth/User Service: пользователи и учётные данные.
- Request Service: RepairRequest.
- Repair Service: Repair, RepairStatusHistory, RepairPart.
- Inventory Service: Part и движения склада.

ER-модель логическая. В физической микросервисной архитектуре между базами нет общих SQL foreign keys; используются API и события.

## Статусы
Заявка: `NEW`, `ASSIGNED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`.

Ремонт: `ASSIGNED`, `DIAGNOSIS`, `IN_PROGRESS`, `WAITING_PARTS`, `COMPLETED`, `CANCELLED`.
