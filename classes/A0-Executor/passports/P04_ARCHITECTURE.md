# A0-P04 — архитектурный и алгоритмический паспорт
[Назад](../PROJECT_PASSPORT.md) | PROPOSED
Вход: SR, ADR, ICOM. Выход: логические компоненты, контракты, алгоритм. Управление: P05, P06. Исполнитель: архитектор и разработчик.

## Логическая архитектура (не формальная C4)
```mermaid
flowchart LR
  ENV[Виртуальная среда] --> IN[ CMP01 Входной адаптер]
  IN --> VAL[CMP02 Валидация]
  VAL --> FSM[CMP03 FSM и правила]
  FSM --> PEP[CMP04 Контроль команд]
  PEP --> ACT[CMP05 Виртуальный адаптер]
  ACT --> ENV
  ENV --> FB[CMP06 Корреляция подтверждения]
  FB --> FSM
  PEP --> LOG[CMP07 Журнал]
  FB --> LOG
  LOG --> POL[Внешний POLYGON]
```
| CMP | Вход | Выход |
|---|---|---|
| 01 | raw sensor event | event |
| 02 | event | validated event/deny |
| 03 | event, state, policy version | intent/no-op |
| 04 | intent, trusted context | permit/deny |
| 05 | permit-bound intent | command receipt |
| 06 | receipt, observed state | confirmed/unknown |
| 07 | trace events | read-only evidence |

## Математика и автомат
Пусть S — состояния, O — наблюдения, A — конечное множество разрешённых команд, T — переход, pi — политика. Для заданных s,o,версии правил pi детерминирована. Не следует считать обратную связь гарантией фактической безопасности.
```mermaid
stateDiagram-v2
  [*] --> READY
  READY --> PENDING: разрешённая команда
  READY --> READY: no-op или отказ
  PENDING --> READY: подтверждение совпало
  PENDING --> UNKNOWN: тайм-аут или несоответствие
  UNKNOWN --> READY: проверенное восстановление оператором
```
Контракт event: schema_version, event_id, sensor_id, observed_at, type, value. intent: command_id, device_id, action, policy_version, expires_at. decision: command_id, permit, reason, policy_version. receipt: command_id, status, observed_state. trace: correlation_id, версии, причина, длительность. Типы и диапазоны уточняются в JSON Schema/OpenAPI, это не runtime API. Авторизацию нельзя брать из payload; проверять серверный контекст и связь permit-command перед применением. Повторный command_id не меняет состояние повторно; изменение разрешений проверять непосредственно перед исполнением.
MVP: Python, локальная конфигурация, без LLM, RAG, внешнего API. ADR-001 в P02, альтернативы указаны. Приёмка: анализ схем и интерфейсов, позитивные/негативные тесты, доказательства по RTM. Основания SRC-01/02/03/04/07.
