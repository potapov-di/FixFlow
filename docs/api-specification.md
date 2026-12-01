# API Specification

Формат JSON, протокол HTTP/HTTPS. Внешний доступ через API Gateway. Защищённые методы целевой версии используют Bearer JWT.

## Auth Service
| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/auth/register` | Регистрация |
| POST | `/auth/token` | Получить токен |
| GET | `/auth/health` | Health check |

## Request Service
| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/requests/requests` | Создать заявку |
| GET | `/requests/requests` | Список заявок |
| GET | `/requests/requests/{id}` | Получить заявку |

Пример:
```json
{
  "customer_name": "Иван",
  "phone": "+79990000000",
  "device_type": "Стиральная машина",
  "description": "Не сливает воду"
}
```

## Repair Service
| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/repairs/repairs` | Создать ремонт/назначить мастера |
| GET | `/repairs/repairs` | Список ремонтов |
| PATCH | `/repairs/repairs/{id}/status` | Изменить статус |

## Inventory Service
| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/inventory/parts` | Добавить запчасть |
| GET | `/inventory/parts` | Список запчастей |
| POST | `/inventory/parts/{sku}/consume` | Списать запчасть |

## HTTP-коды
200 — OK; 201 — Created; 400 — Bad Request; 401 — Unauthorized; 403 — Forbidden; 404 — Not Found; 409 — Conflict; 422 — Validation Error; 500 — Internal Error; 503 — Dependency Unavailable.

Контракт следует сверять с реальными маршрутами приложения после каждого изменения.
