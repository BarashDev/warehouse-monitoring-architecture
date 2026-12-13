# 9. Хранение, согласованность, контракты

## Что решаем

Единственный источник истины — PostgreSQL с синхронной репликацией (основной узел и две реплики, [§11](11-reliability-and-ops.md)); брокер и память процессов хранят только то, что можно восстановить из базы. Раздел собирает в одном месте модель данных, где живёт каждое состояние, что и до какой точки мы гарантируем, где проходят границы транзакций и как выглядят контракты.

## Модель данных

Склады, устройства, телеметрия и аварии:

```mermaid
erDiagram
  direction LR
  WAREHOUSE ||--o{ ROOM : ""
  WAREHOUSE ||--o{ GATEWAY : ""
  ROOM ||--o{ DEVICE : "стоит в"
  GATEWAY |o--o{ DEVICE : "внешний ID"
  DEVICE ||--o{ READING : "история"
  DEVICE ||--o{ READING_HOURLY : "агрегаты"
  DEVICE ||--o{ DEVICE_STATE : "по метрике"
  DEVICE ||--|| DEVICE_PRESENCE : "связь"
  ROOM ||--o{ ROOM_STATE : "сводные"
  ROOM ||--o{ MONITORING_RULE : ""
  MONITORING_RULE ||--|| RULE_STATE : "отсчёт"
  MONITORING_RULE ||--o{ ALARM : ""
  ALARM ||--o{ ALARM_EVENT : "переходы"

  WAREHOUSE {
    bigint id PK
    text name
  }
  ROOM {
    bigint id PK
    bigint warehouse_id FK
    text mode "режим эксплуатации"
  }
  GATEWAY {
    bigint id PK
    bigint warehouse_id FK
  }
  DEVICE {
    bigint id PK
    bigint room_id FK
    bigint gateway_id FK "UK вместе с external_id"
    text external_id
    text channel "mqtt, gateway, http, websocket"
    int version
  }
  READING {
    bigint device_id PK
    text metric PK
    timestamptz measured_at PK
    numeric value
    timestamptz received_at
  }
  READING_HOURLY {
    bigint device_id PK
    text metric PK
    timestamptz hour PK
    numeric min_max_avg
  }
  DEVICE_STATE {
    bigint device_id PK
    text metric PK
    numeric value
    timestamptz measured_at
  }
  ROOM_STATE {
    bigint room_id PK
    text metric PK
    numeric min_avg_max
    int sensors_online
    timestamptz measured_at
  }
  DEVICE_PRESENCE {
    bigint device_id PK
    text status
    text connection_id
  }
  MONITORING_RULE {
    bigint id PK
    bigint room_id FK
    bigint device_id FK "пусто — сводный показатель"
    jsonb condition "пороги, задержки"
    int version
  }
  RULE_STATE {
    bigint rule_id PK
    text phase
    timestamptz since
  }
  ALARM {
    bigint id PK
    bigint rule_id FK
    text status "open, closed"
    timestamptz opened_at
    timestamptz closed_at
    bigint acknowledged_by
  }
  ALARM_EVENT {
    bigint alarm_id PK
    int seq PK
    text transition
    timestamptz at
  }
```

Бизнес-данные, команды, отчёты и доступ:

```mermaid
erDiagram
  direction TB
  WAREHOUSE ||--o{ TICKET : ""
  TICKET ||--o{ TICKET_COMMENT : ""
  WAREHOUSE ||--o{ INSPECTION : ""
  INSPECTION ||--o{ MEASUREMENT : "замеры"
  WAREHOUSE ||--o{ BULK_OPERATION : ""
  BULK_OPERATION |o--o{ COMMAND : "группирует"
  DEVICE ||--o{ COMMAND : ""
  WAREHOUSE ||--o{ REPORT_JOB : ""
  WAREHOUSE ||--o{ DATA_REVISION : "склад + час"
  WAREHOUSE ||--o{ ROLE_ASSIGNMENT : "роль на склад"
  APP_USER ||--o{ ROLE_ASSIGNMENT : ""
  APP_USER |o--o{ TICKET : "исполнитель"

  APP_USER {
    bigint id PK
    text oidc_subject UK
  }
  ROLE_ASSIGNMENT {
    bigint user_id PK
    bigint warehouse_id PK
    text role PK
  }
  WAREHOUSE {
    bigint id PK
  }
  DEVICE {
    bigint id PK
  }
  TICKET {
    bigint id PK
    bigint warehouse_id FK
    text status
    bigint assignee_id FK
    int version
  }
  TICKET_COMMENT {
    bigint id PK
    bigint ticket_id FK
    bigint author_id FK
    text body
    timestamptz created_at
  }
  INSPECTION {
    bigint id PK
    bigint warehouse_id FK
    int version
  }
  MEASUREMENT {
    bigint id PK
    bigint inspection_id FK
    text client_item_id
    numeric value
    timestamptz measured_at
  }
  BULK_OPERATION {
    bigint id PK
    bigint warehouse_id FK
    bigint created_by
  }
  COMMAND {
    bigint id PK
    bigint device_id FK
    bigint bulk_operation_id FK
    jsonb desired
    text status
    int version
  }
  REPORT_JOB {
    bigint id PK
    bigint warehouse_id FK
    tstzrange period
    text status
    bigint input_revision
  }
  DATA_REVISION {
    bigint warehouse_id PK
    timestamptz hour PK
    int source PK "номер очереди или api"
    bigint revision
  }
```

Назначение трёх таблиц по названию не очевидно: отсчёт времени по правилу аварии (`rule_state`), связь с устройством (`device_presence`) и счётчик изменений данных склада за час, по которому видно, что отчёт устарел (`data_revision`). Описание всех сущностей — в [приложении А](appendix-data-model.md).

Служебные таблицы без связей: `outbox` (события к отправке, [§4](04-business-data.md)), `audit_log` (журнал действий: кто, когда, что было и стало), `idempotency_key` (ключ запроса и сохранённый ответ, сутки).

**Идентичность и время.**
- У устройства внутренний `device_id`, выданный при регистрации. Внешние номера сводятся к нему: для шлюза — пара «шлюз + внешний ID» (уникальна), для MQTT и WebSocket — `device_id` и есть client id.
- У показания три времени: `measured_at` — когда измерено (ставит источник), `received_at` — когда принято (ставит `normalizer`), время коммита. Свежесть и аварии считаются по `measured_at`; время из будущего заменяется на `received_at` с пометкой `time_quality = clock_skew` ([§2](02-telemetry.md)).
- У изменяемых бизнес-сущностей (заявка, проверка, команда, справочники) есть `version` — номер изменения: по нему отклоняются устаревшие правки и обновления экранов ([§4](04-business-data.md), [§6](06-clients-websocket.md)).

## Где хранится состояние

| Данные | Владелец | Хранилище | Источник истины | Срок жизни | Восстановление |
|---|---|---|---|---|---|
| Справочники: склады, помещения, устройства, правила, роли | `api` | PostgreSQL | PostgreSQL | Бессрочно; удаление мягкое | Реплика, резервная копия |
| История показаний | `processor` | PostgreSQL, секции по дням | PostgreSQL | 7 дней | Реплика; не записанное — в очереди брокера до ack |
| Часовые агрегаты | `scheduler` | PostgreSQL, секции по месяцам | Производные от истории | 12 месяцев | Пересчёт из истории, пока она хранится |
| Текущее состояние, сводные показатели помещений, связь, фазы правил | `processor`; «нет связи» молчащим датчикам ставит `scheduler` | PostgreSQL (`device_state`, `room_state`, `device_presence`, `rule_state`) + копия в памяти | PostgreSQL | Пока существует устройство | Память загружается из базы при взятии очереди ([§8](08-messaging.md)) |
| Аварии и их переходы | `processor`; подтверждение получения — `api` | PostgreSQL | PostgreSQL | 3 года | Реплика, резервная копия |
| Заявки, комментарии, проверки, замеры | `api` | PostgreSQL | PostgreSQL | 3 года | Реплика, резервная копия |
| Команды, массовые операции | `api`, `processor`, `scheduler` | PostgreSQL, секции по месяцам | PostgreSQL | 3 года | Незавершённые досылаются при подключении ([§5](05-commands.md)) |
| Журнал действий | `api`; только дописывается | PostgreSQL, секции по месяцам | PostgreSQL | 3 года | Реплика, резервная копия |
| Задания и отчёты, ревизии данных | `api`, `scheduler`, `calc-worker`; ревизии — ещё и `processor` | PostgreSQL | PostgreSQL | 12 месяцев | Пересчёт по кнопке ([§7](07-calculations.md)) |
| Outbox | кто пишет изменение; отправляет `outbox-relay` | PostgreSQL | PostgreSQL | 7 дней после отправки | Неотправленные уходят после перезапуска |
| Ключи идемпотентности | `api` | PostgreSQL | PostgreSQL | Сутки | — |
| Сообщения в очередях | брокер | RabbitMQ: quorum или временные ([§8](08-messaging.md)) | Для показаний — до ack; иначе база | До ack | Повторная доставка или восстановление из базы |
| Копия справочника, подписки клиентов, соединения устройств | `normalizer`, `api`, `device-connector` | Память | PostgreSQL / клиент / устройство | Пока жив процесс | Загрузка из базы, переподписка, переподключение |

## Матрица гарантий

| Класс данных | Момент подтверждения | Сохранность | Порядок | Повторы | Восстановление |
|---|---|---|---|---|---|
| Показания | `PUBACK` / publisher confirm после записи в quorum-очередь | Хотя бы раз до базы; до подтверждения отвечает источник | Не гарантирован; свежесть по `measured_at` | Ключ «устройство + метрика + время измерения» | Повторная доставка; склад досылает буфер [\[Д-2\]](01-requirements.md#вопросы-заказчику-и-рабочие-допущения) |
| Текущее состояние | Коммит пачки | Вместе с историей, одной транзакцией | Последнее по `measured_at` | Повтор ничего не меняет | Не нужно: в базе |
| Аварии | Коммит пачки: переход + событие в outbox | Как у бизнес-данных | Переходы одной аварии по номеру | Повторный переход не применяется | Фазы правил в базе; перехват очереди ([§8](08-messaging.md)) |
| Заявки, комментарии, проверки, замеры | Ответ клиенту после коммита | Синхронная реплика | `version` сущности | `Idempotency-Key`, `If-Match` | Реплика, резервная копия |
| Команды | `202` после коммита | В базе, пока не завершена или не отменена | Одна незавершённая на устройство; статусы только по стрелкам схемы ([§5](05-commands.md)) | `Idempotency-Key`; повторная отправка безвредна | Отправка при подключении устройства ([§5](05-commands.md)) |
| События на экраны | — | Не гарантируется: временная очередь | `version` на клиенте | Отбрасываются по версии | Снимок ([§6](06-clients-websocket.md)) |
| Уведомления | Коммит; публикация через outbox | Хотя бы раз до очереди внешней системы | По сущности: один `outbox-relay` | `event_id` | Outbox копит, пока очередь недоступна |
| Задания и отчёты | `202` после коммита задания | Результат вместе с ревизией | — | Одно плановое на склад и период; занятое задание не берётся дважды | Исполнитель упал — брокер отдаёт задание другому ([§7](07-calculations.md)) |
| Журнал действий | В транзакции изменения | 3 года, только дописывается | По времени | Пишется вместе с изменением — без своих дублей | Реплика, резервная копия |

## Транзакции и конкурентные изменения

| Транзакция | Что в неё входит | Как решаются конфликты |
|---|---|---|
| Изменение через `api` | Сущность + журнал действий + outbox + ключ идемпотентности | `UPDATE … WHERE version = n`; другая версия — `412` ([§4](04-business-data.md)). Блокировок на время редактирования нет |
| Пачка `processor` | История + текущее состояние + сводные показатели помещений + связь + фазы правил и аварии + статусы команд + ревизии поздних часов + outbox | У помещения один владелец ([§2](02-telemetry.md)), поэтому процессы не ждут друг друга на одних и тех же строках; счётчик ревизий у каждой очереди свой ([§7](07-calculations.md)). Условия свежести прямо в SQL. «Нет связи» `scheduler` ставит условным `UPDATE`: только если свежих показаний всё ещё нет |
| Создание, отмена и досылка команды | Команда + отмена предыдущей + журнал действий + outbox | Блокировка строки устройства (`SELECT … FOR UPDATE`); у массовой команды — по порядку номеров, чтобы две операции не заблокировали друг друга |
| Переход статуса команды | Одна строка + outbox | `UPDATE … WHERE status IN (…)`: статус движется только по стрелкам ([§5](05-commands.md)) |
| Взятие задания расчёта | Одна строка | Условный `UPDATE`: «в очереди» или повторная доставка после падения исполнителя ([§7](07-calculations.md)) |
| Отправка outbox | Пометка отправленных | Один активный `outbox-relay` (блокировка в PostgreSQL, [§8](08-messaging.md)) |

Область блокировок — строки внутри короткой транзакции; блокировки таблиц только в миграциях, с `lock_timeout`. **Пакет замеров** записывается атомарно, с ошибками по каждому элементу (`client_item_id`) и повтором по `Idempotency-Key` — [§4](04-business-data.md).

## Индексы, пагинация, сроки хранения

- **История показаний**: ключ `(device_id, metric, measured_at)` — он же отсекает дубли; секции по дням; запись пачками `INSERT … ON CONFLICT DO NOTHING` по 500 строк ([§2](02-telemetry.md)). Показание старше срока хранения истории уходит в карантин: его секции уже нет.
- **Часовые агрегаты** строит `scheduler` через 10 минут после конца часа; час, в который пришли поздние показания, пересчитывается по росту его ревизии ([§7](07-calculations.md)).
- **Бизнес-таблицы**: индексы под экраны — `(warehouse_id, status, updated_at)`; журнал действий — `(entity, entity_id, at)`.
- **Пагинация** в API — по курсору (последние `at` и `id`), без `OFFSET`: страница не «съезжает», пока данные дописываются.
- **Удаление**: по истечении срока — удаление секции целиком (отсоединить и удалить таблицу секции), без массового `DELETE`. Outbox и ключи идемпотентности чистит `scheduler` пачками.

## Кэши, временное состояние, устаревание

Копию справочника `normalizer` загружает из базы при старте и обновляет по событиям; потеря копии — просто перезагрузка. Правила мониторинга `processor` так же загружает при старте и перечитывает по событию об изменении; после переподключения к брокеру — заново. Права пользователя `api` не кэширует: роли читаются из базы на каждый запрос, поэтому отзыв роли действует сразу, а на уже открытом экране — не позже чем через 15 минут ([§6](06-clients-websocket.md)). Состояние помещений `processor` загружает из базы при взятии очереди ([§8](08-messaging.md)). Подписки клиентов и соединения устройств восстанавливают сами клиенты и устройства. Устаревание отчётов — по ревизиям данных ([§7](07-calculations.md)).

## Миграции при одновременной работе версий

Схема меняется так, чтобы с ней работали и старая, и новая версия приложения (**expand → migrate → contract**):
1. **Расширение**: только добавление — новые колонки (необязательные), таблицы, индексы без остановки записи (`CONCURRENTLY`), ограничения с отложенной проверкой (`NOT VALID`). Миграция — отдельная задача Kubernetes до выкатки; если она не может быстро получить блокировку, то прерывается (`lock_timeout`), а не останавливает работу.
2. **Перенос**: новая версия пишет в старое и новое, данные переносятся пачками.
3. **Сжатие** — в следующем релизе, когда старой версии уже нет: удаление старых колонок.

Переименование колонки — это добавить новую, писать в обе, перенести, переключить чтение, удалить старую.

## API и контракты

| Группа | Что | Права |
|---|---|---|
| `/v1/warehouses`, `/rooms`, `/devices`, `/rules` | Справочники и правила | Администратор |
| `/v1/users`, `/v1/role-assignments` | Пользователи и их роли на складах | Администратор |
| `/v1/telemetry`, `/v1/snapshot`, `/v1/overview` | История, агрегаты, снимок для экранов, сводка по складам ([§6](06-clients-websocket.md)) | Любая роль на складе |
| `/v1/alarms` | Аварии, подтверждение получения | Оператор |
| `/v1/tickets`, `/v1/tickets/{id}/comments`, `/v1/inspections` | Заявки и комментарии к ним, проверки, пакеты замеров | Оператор, инженер |
| `/v1/audit` | Журнал действий; история заявки — он же с отбором по заявке | Администратор; историю заявки — любая роль на складе |
| `/v1/commands`, `/v1/bulk-commands` | Команды и массовые операции | Оператор с правом управлять оборудованием |
| `/v1/reports` | Запуск и получение отчётов | Руководитель эксплуатации, инженер |
| `/v1/ws` | WebSocket: подписки на склады ([§6](06-clients-websocket.md)) | Любая роль на складе |

**Авторизация**: токен OIDC проверяется по ключам провайдера; роли пользователя на каждый склад хранятся у нас; автор операции — только из токена. **Ошибки** — единый формат `application/problem+json`: `400`/`422` — неверные данные (с ошибками по полям или элементам), `401`/`403` — нет входа или прав, `404`, `409` — конфликт состояния, `412` — устаревшая версия, `429` — лимит, `503` с `Retry-After` — временно недоступно.

**1. Показание датчика.** Снаружи — JSON источника; после `normalizer` — внутренний Protobuf:

```proto
message Reading {
  int64  device_id      = 1;  // внутренний ID
  string metric         = 2;  // temperature | humidity | door | energy
  oneof value { double number = 3; string state = 4; }  // число или дискретное: door = open | closed
  string unit           = 5;  // каноническая единица: C, %, kWh
  int64  measured_at_us = 6;  // время измерения — ключ дедупликации и свежести
  int64  received_at_us = 7;  // время приёма
  string time_quality   = 8;  // ok | clock_skew
  string source         = 9;  // mqtt | gateway | poll | websocket
}
message DeviceEvent {          // всё, что устройство сообщает кроме показаний
  string message_id     = 1;
  int64  device_id      = 2;
  string type           = 3;  // state | presence | command_sent | command_error
  int64  occurred_at_us = 4;
  string source         = 5;  // mqtt | poll | websocket
  int64  command_id     = 6;  // для command_sent и command_error
  string connection_id  = 7;  // для presence
  string payload_json   = 8;  // состояние или текст ошибки
}
message TelemetryBatch {
  string batch_id = 1;
  int32  shard    = 2;
  repeated Reading     readings = 3;
  repeated DeviceEvent events   = 4;
}
```

Состояния, связь и квитанции приходят от `device-connector` и `poller` в JSON с теми же полями, что у `DeviceEvent`; `normalizer` кладёт их в пачку помещения рядом с показаниями. У `presence` есть `connection_id`: «отключилось» применяется только к текущему соединению ([§8](08-messaging.md)).

**2. Изменение заявки.**

```http
PATCH /v1/tickets/8812
If-Match: "7"
{"status": "in_progress", "assignee_id": 42}

→ 200 {"id": 8812, "version": 8, "status": "in_progress", ...}
→ 412 {"type": "/errors/version-conflict", "current_version": 8}
```

Событие для экранов и уведомлений: `{"event_id": "…", "type": "ticket.updated", "schema_version": 1, "warehouse_id": 10, "entity_id": 8812, "version": 8, "occurred_at": "…", "actor_id": 17, "changes": {...}}`. В уведомление добавляется поле `recipients` — сотрудники с ролью на этом складе ([§4](04-business-data.md)).

**3. Команда устройству.**

```http
POST /v1/commands
Idempotency-Key: 9a1e…
{"device_id": 5531, "desired": {"ventilation_mode": 2}}

→ 202 {"command_id": 90211, "status": "accepted", "version": 1}
```

Устройству уходит `{"command_id": 90211, "desired": {"ventilation_mode": 2}}`; квитанция и ошибка несут тот же `command_id` — это ключ корреляции. Смена статуса приходит на экран событием `command.status_changed` с `command_id` и `version`. Срока действия у команды нет [\[Д-8\]](01-requirements.md#вопросы-заказчику-и-рабочие-допущения).

## JSON и Protobuf, совместимость версий

- **Protobuf** — только внутренний поток пачек `normalizer` → `processor`: формат один, обе стороны наши, а поток самый нагруженный — выигрываем в размере и получаем строгую схему. **JSON** — всё на границах: устройства и шлюзы (их форматы), API, WebSocket, события, уведомления.
- **Правила изменения схем**: только добавление полей; номера полей Protobuf не используются повторно; получатель игнорирует незнакомые поля. Схемы лежат в репозитории, проверка совместимости — при каждой сборке (CI).
- **Несовместимое изменение** — новая версия рядом со старой: событие нового типа или с новым `schema_version`, топик `v2/…`; старую версию публикуем параллельно, пока не переведены все получатели.

---

[← 8. Компоненты, RabbitMQ и MQTT](08-messaging.md) · [Оглавление](../README.md#оглавление) · [10. Нагрузка и масштабирование →](10-load-and-scaling.md)
