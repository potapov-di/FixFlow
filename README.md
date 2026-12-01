# FixFlow — Appliance Repair Management System

Учебный проект микросервисной системы сервисного центра по ремонту бытовой техники.

## О проекте
FixFlow автоматизирует путь заявки от обращения клиента до завершения ремонта и учёта использованных запчастей. Участники: клиент, диспетчер, мастер, администратор и руководитель.

## Возможности
- Регистрация/вход и роли пользователей.
- Создание и просмотр заявок.
- Назначение мастера.
- Управление статусами ремонта и историей.
- Учёт запчастей и контроль остатков.
- REST API, API Gateway и контейнерный запуск.

## Архитектура
API Gateway; Auth Service; User Service; Request Service; Repair Service; Inventory Service; Notification Service (планируемый). Каждый сервис владеет своими данными и взаимодействует с другими через API или события.

## Технологии
Python, FastAPI, REST/JSON, OpenAPI, SQLite для учебного MVP, PostgreSQL для целевой версии, Nginx, Docker Compose, Mermaid, Pytest.

## Документация
- [Бизнес-требования](docs/requirements/business-requirements.md)
- [Функциональные требования](docs/requirements/functional-requirements.md)
- [Нефункциональные требования](docs/requirements/non-functional-requirements.md)
- [Сценарии использования](docs/use-cases.md)
- [Архитектура](docs/architecture.md)
- [Модель данных](docs/data-model.md)
- [API](docs/api-specification.md)
- [Бизнес-правила](docs/business-rules.md)
- [Риски](docs/risks.md)
- [План тестирования](docs/test-plan.md)
- [Отчёт по ИИ-агенту](docs/ai-agent-report.md)
- [Диаграммы](docs/diagrams/README.md)

## Запуск
Требуются Docker и Docker Compose:
```bash
docker compose up --build
```
API Gateway: `http://localhost:8080`.

> Документация описывает целевую модель. Фактически реализованные функции необходимо сверять с текущим исходным кодом.

## План
1. Требования и модель предметной области.
2. Базовые сервисы заявок, ремонта и склада.
3. Gateway и Docker.
4. Авторизация и роли.
5. События и уведомления.
6. Тестирование и проверка ИИ-агентом.
