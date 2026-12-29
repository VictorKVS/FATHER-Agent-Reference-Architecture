# HOME-SA-003 — логическая модель данных, состояний и контрактов
[Спецификация](SYSTEM_REQUIREMENTS.md) | PROPOSED
Это словарь данных и логические контракты, не утверждённые JSON Schema/OpenAPI. Идентификаторы непрозрачны, область объекта обязательна, версии фиксируются. Принцип независимости от вендора: capability определяет что разрешено, adapter mapping — как перевести; решение о правах не хранить в недоверенном payload.

| Сущность / контракт | Ключевые поля | Инварианты |
|---|---|---|
| Object/Zone | object_id, zone_id, parent, lifecycle | область прав проверяется, группы не расширяют доступ |
| Profile/Admission | profile_id, device_id, vendor/model, firmware, adapter_version, scope, decision_id, expires_at, status | только ADMITTED действующей версии; UNKNOWN/REVOKED блокирует |
| Capability | capability_id, value_type, unit, access, limits, allowed_actions, policy_ref | read-only не имеет команды; неизвестная функция deny |
| Scenario | scenario_id, version, status, trigger, conditions, action, priority, owner | ACTIVE неизменяемый снимок; изменение — черновик/согласование |
| Observation | event_id, object_id, device_id, channel_id, type, value, unit, source_time, received_at, quality, mapping_version | данные не являются доверенным контекстом; единицы/кратность/свежесть проверяются |
| State | object_id, channel_id, value, quality, last_observed, version | VALID/STALE/UNKNOWN/INVALID отдельно от значения, последняя известная величина отмечена |
| CommandIntent | command_id, object_id, device_id, capability_id, action, params, expires_at, policy_version, correlation_id | неизменяемое намерение; источник прав проверяется независимо |
| Decision | command_id, decision_id, outcome, reason, policy_version, scope, decided_at | permit только для точного намерения, срока и версии; revoke проверять перед эффектом |
| Receipt/Result | command_id, ack_status, observed_state, observation_id, result_status, reason | транспортный ack не равно confirmed; переходы ограничены |
| Trace | correlation_id, event_id, actor_ref, versions, decision, reason, time, result | доступ ограничен, секреты и реальные данные запрещены в M1 |
| Incident | incident_id, source_event, object_id, type, severity, owner, status, evidence_ref | закрытие карточки не означает сброс оборудования |
| Change | change_id, affected_scope, current/target_version, reason, approval_ref, evidence_ref | новая версия требует допуска если меняется область, отзыв доступа при выводе |
| ResourceReport | object_id, period, metric, unit, value, completeness, source_refs | пропуски не нули; сброс/переполнение требует отдельного правила |

## Диаграмма сущностей (логический эскиз)
```mermaid
erDiagram
 OBJECT ||--o{ ZONE : contains
 ZONE ||--o{ DEVICE : locates
 DEVICE ||--o{ CAPABILITY : exposes
 DEVICE ||--o{ OBSERVATION : emits
 DEVICE ||--o{ ADMISSION : qualifies
 CAPABILITY ||--o{ INTENT : targets
 INTENT ||--o{ DECISION : evaluated
 INTENT ||--o{ RESULT : produces
 INTENT ||--o{ TRACE : correlates
 OBSERVATION ||--o{ STATE : updates
 OBJECT ||--o{ SCENARIO : owns
 OBJECT ||--o{ INCIDENT : records
 OBJECT ||--o{ CHANGE : governs
```
Связи концептуальные; формальная кардинальность и ограничения хранилища уточняются в LLD.

## Жизненный цикл профиля
```mermaid
stateDiagram-v2
 [*] --> CANDIDATE
 CANDIDATE --> REVIEW
 REVIEW --> SIM_TEST
 REVIEW --> REJECTED
 SIM_TEST --> ADMITTED_SIM: независимая проверка и решение
 SIM_TEST --> REJECTED
 ADMITTED_SIM --> SUSPENDED: отзыв версии или риска
 SUSPENDED --> REVIEW: повторная проверка
 ADMITTED_SIM --> RETIRED: вывод
 SUSPENDED --> RETIRED
```
ADMITTED_SIM не равно физическому допуску. Реальная ветвь не входит в M1.

## Жизненный цикл решения и команды
```mermaid
stateDiagram-v2
 [*] --> RECEIVED
 RECEIVED --> DENIED: недопустимый запрос
 RECEIVED --> AUTHORIZED: допустимо
 AUTHORIZED --> DENIED: повторная проверка не пройдена
 AUTHORIZED --> DISPATCHED: допущенный вызов
 DISPATCHED --> ACKNOWLEDGED: транспорт подтвердил
 DISPATCHED --> FAILED: подтверждённый отказ
 DISPATCHED --> UNKNOWN: тайм аут
 ACKNOWLEDGED --> CONFIRMED: состояние коррелировано и совпало
 ACKNOWLEDGED --> UNKNOWN: нет подтверждения или несоответствие
 UNKNOWN --> RECONCILED: проверка оператором
```
NO_OP/ALREADY_SATISFIED — отдельный результат без эффекта при свежем подтверждённом совпадении; не считать исполненной новой командой. Не утверждать exactly-once для внешних систем: цель M1 — отсутствие повторного эффекта в тестовом наборе, реальный транспорт требует модели доставки. UNKNOWN после возможного исполнения не переотправляется вслепую. 
## Детерминированная политика
Для одинаковых s,o,virtual_t,rule_version,policy_version и trust_context функция выбора intent фиксирована. Порядок: проверка качества и сроков; применимые запреты; доступ/допуск; приоритет согласованных команд/правил; при неразрешённом конфликте NO_OP/уточнение; проверка permit непосредственно перед эффектом; корреляция результата. При отзыве/изменении версии между проверкой и действием запрет, если точное разрешение не подтверждено. Реальный race/atomicity требует отдельной архитектурной модели и тестов. 
Инварианты: нельзя исполнять действие вне admitted_scope; read-only не имеет command endpoint; штатные safety системы независимы; UNKNOWN не нормальное состояние; событие не присваивает права; ack не подтверждение; дубликат не новый эффект; память владельца выключена.
## Ошибки и ограничения данных
Коды-кандидаты: INVALID_INPUT, UNKNOWN_CAPABILITY, NOT_ADMITTED, FORBIDDEN, EXPIRED, CONFLICT, STALE, DUPLICATE, EXECUTION_FAILED, UNCONFIRMED, AUDIT_FAILURE. Отказ содержит безопасную причину без раскрытия секретов или чужого объекта. Таймауты по профилю, виртуальное время управляемо в M1; для расписания позже определить часовой пояс, переход времени и повтор. На этом этапе не выбирать транспорт (REST/MQTT и т.п.). 
