# Архитектурный план ProML Mentor

Статус: спецификация будущего приложения. Код, миграции и Compose на этом этапе не создаются. Пилот: один Go-процесс, один экземпляр каждой зависимости, до 10 учеников; это проектный масштаб, не измеренная ёмкость. Telegram доступен через интернет; собственные сервисы живут в Compose. CPU — обязательный путь. UI — личный чат и кнопки, без Mini App.

## Требования и инварианты

| Требование | Инвариант | Граница и механизм | Будущее доказательство |
|---|---|---|---|
| Продолжить после перерыва | Подтверждённое назначение не исчезает и не переезжает в другую версию | Go + транзакции PostgreSQL, versioned IDs | Тот же assignment ID после restart/pause |
| Посильное ежедневное задание | Не больше одного незавершённого назначения; максимум одно новое за локальный день | Детерминированные prerequisites, бюджет 15–25 мин, unique и lock enrollment | Повтор `/today` и одновременный tick дают один ID |
| Помощь по своему курсу | Источники соответствуют закреплённой версии и разрешённой видимости | Фильтры до retrieval, проверка source IDs после генерации | Чужая версия исключена даже при большем cosine |
| Честное подтверждение | AI и самоотчёт не создают accepted | Отдельный policy-модуль, авторизованное ревью/детерминированный quiz | `accepted:true` в JSON модели не меняет строку assignment |
| Отказ модели переносим | Сдача/прогресс/пауза доступны без inference | Независимые jobs, авторские hints, bounded timeout | Model-down и сохранённая сдача |
| Повтор доставки безопасен для состояния | Один update или операция не создаёт повторный переход | Inbox, operation key, общий COMMIT состояния и outbox | Два повтора и crash после COMMIT |

## Компоненты и владельцы

```mermaid
flowchart LR
  T[Telegram API] <--> G[Go: transport, learning, scheduler, workers]
  G <--> P[(PostgreSQL: authoritative learning state)]
  G --> L[LocalAI: text + embeddings]
  G --> Q[(Qdrant: derived course index)]
  G --> C[Python: intent classifier]
  TR[One-shot training] --> M[MLflow tracking + registry]
  M --> A[(Artifact volume)]
  C --> A
  G --> O[Prometheus scrape endpoint]
  C --> O
  PR[Prometheus] --> O
  GF[Grafana] --> PR
```

Go владеет onboarding, учебным порядком, состоянием, временем, лимитами и авторизацией. PostgreSQL хранит факты и очередь. LocalAI предоставляет две модели, не бизнес-решения. Qdrant ускоряет поиск; утрата индекса не должна менять прогресс. Классификатор только предлагает explain/hint/review для свободного текста `/ask`. Явные `/hint` и `/submit` обходят ML-router. Неуверенность означает кнопки выбора, а не случайный маршрут. MLflow обслуживает разработку модели: приложение не спрашивает registry на каждом запросе. Prometheus собирает агрегаты; Grafana помогает их читать и не является хранилищем учебных фактов.

Без Redis/Kafka/S3, gateway, auth-платформы и дополнительных model servers. PostgreSQL хватает для малой устойчивой очереди; локальный том MLflow — для учебных артефактов. Цена: один хост — единая точка отказа, backup не заменяет HA. Конкретный проект Compose — [stack.md](stack.md).

## Учебный пакет

Идентичность: `course_id=proml-demo`, `course_version=1.0.0`, `lesson_id=01`, `task_id=01.resource-budget`. ID устойчив, редакция содержимого задаётся версией. Не используем номер строки/путь файла как ID. Manifest содержит язык, автора/права, SHA256 всех файлов, prerequisites DAG, expected_minutes, verification_kind (`quiz`, `mentor`, `self_report`), rubric_version, подсказки с уровнем и видимостью, текстовые опоры. Ошибка DAG, отсутствующий prerequisite или повтор ID отклоняет весь импорт.

Сначала проверка пакета целиком, затем транзакционная публикация в PostgreSQL. Опубликованная версия неизменяема. Пакет/оригинальные тексты — источник для индекса; accepted assignments не восстанавливаются из Qdrant. Переезд enrollment на новый курс — отдельная операция ментора с явным соответствием task IDs и audit; автоматического переезда в MVP нет. Не все 12 занятий доступны как retrieval-источник с первого дня: `visible_through_lesson` задаёт приложение, рубрики с эталонными ответами в student retrieval не попадают.

## Модель данных

Времена событий — UTC `timestamptz`, зона пользователя — IANA name. BIGINT для Telegram IDs. Состояния — TEXT с именованными CHECK; ключи учебных сущностей составные с course version. Это описание схемы, не миграция.

| Сущность / ключ | Основные поля и ограничения |
|---|---|
| users / user_id | telegram_user_id UNIQUE, role student/mentor, created_at; chat_id приватен |
| course_versions / (course_id, version) | manifest_hash, published_at, rights, immutable content |
| tasks / (course_id, version, task_id) | lesson_id, order, prerequisite IDs, minutes, verification_kind, rubric_version |
| enrollments / enrollment_id | user_id, course/version FK, active/paused/completed, timezone, local_time, last_issued_date, next_due_at, revision; один незавершённый enrollment пользователя |
| assignments / assignment_id | enrollment_id, task/version FK, state, hint_level, revision, created_at; UNIQUE(enrollment_id, task_id); partial UNIQUE незавершённого assignment |
| submissions / submission_id | assignment_id, attempt_no, normalized_payload_hash, answer, submitted_at; UNIQUE(assignment_id, attempt_no); попытка неизменяема |
| reviews / review_id | submission_id, reviewer_kind deterministic/mentor, reviewer_id, decision, reason, rubric_version, operation_id; audit append-only |
| feedback / feedback_id | submission_id, model/prompt/index versions, status, recommendation; не является review |
| self_reports / event_id | assignment_id, текст/отметка ученика; не даёт accepted |
| processed_updates / (bot_id, update_id) | operation_id, result_ref, received_at; вместе с бизнес-изменением |
| operation_results / operation_key | user_id, action, assignment/revision, payload_hash, result_ref; тот же ключ с иным payload — конфликт |
| telegram_cursor / bot_id | next_offset, обновляется после durable обработки, один poller |
| jobs / job_id | kind, dedup_key UNIQUE, payload_ref, pending/running/succeeded/failed/expired/dead, attempts, available_at, lease_until, lease_token, call_started_at, outcome_category |
| outbox / notification_id | logical_key UNIQUE, enrollment_id, schedule_revision, payload_ref, pending/sending/sent/uncertain/dead/suppressed, attempts, telegram_message_id |
| ai_requests / request_id | operation_key UNIQUE, status, input/output token counts, timing, versions, error_category, expires_at |
| index_builds / index_id | package_hashes и набор поддерживаемых course/version, embedding repo/revision, dimension, prefixes/pooling/normalization, chunker_version, collection, ready/retired |
| deployments / release_id | immutable manifest hash, exact classifier/text/prompt versions, index_build_id с покрытием активных course versions, prior_release_id |

Порядок доменных блокировок: enrollment → assignment → submission/job/outbox. Если операция затрагивает budgets, они блокируются раньше доменных строк, как описано ниже. Транзакция короткая, внешних HTTP внутри нет. Блокировки строк нужны для сериализации конкурирующих решений; их поведение описано в [PostgreSQL 17](https://www.postgresql.org/docs/17/explicit-locking.html#LOCKING-ROWS). Worker claims через `FOR UPDATE SKIP LOCKED` получают ограниченный batch и lease, затем COMMIT; результат пишет только обладатель актуального lease_token. SQL constraints дополняют Go-проверки при гонке.

Admission дополнительно блокирует global budget → user budget перед доменными строками, если операция создаёт ограниченную работу; весь код соблюдает этот общий порядок. Истёкший lease позволяет забрать безопасную локальную подготовку. Перед внешней генерацией записывается call_started_at; после неизвестного исхода job не возвращается автоматически в pending. Она получает failed с outcome_category=unknown, а явный повтор — новый ограниченный запрос, связанный с прежним. Outbox sending использует свою uncertain-политику.

Порядок применяется и при освобождении budget/claim: кандидат может быть выбран без удержания locks, затем после budget locks его state/token проверяются повторно и только тогда строка захватывается. При нескольких budgets/user IDs используется стабильный порядок ключей. Claim, который сначала держит job, а потом ждёт budget, не смешивается с обратным порядком admission.

## Состояния задания и подтверждение

| Из | Событие / условие | В | Автор решения |
|---|---|---|---|
| нет | Доступны prerequisites, новый локальный день или первое назначение | ready | Go learning policy |
| ready | `/today` показал постановку | in_progress | Go по действию ученика |
| in_progress | `/submit` с валидным текстом | submitted | Go, сохраняет immutable attempt |
| submitted | Рубрика quiz совпала с детерминированным ответом | accepted | Go checker с версией правил |
| submitted | Quiz не принят или ментор вернул замечание | changes_requested | Go checker / allowlisted mentor |
| changes_requested | Новая сдача с новой attempt_no | submitted | Go |
| submitted | Авторизованное принятие конкретной актуальной попытки | accepted | Ментор через проверяемый callback |

accepted — терминальное состояние. Пересдача принятой работы — отдельная практика, не откат принятого факта. Самоотчёт сохраняется отдельно; для такого шага всё равно нужен mentor-review. AI-feedback не является условием перехода submitted → accepted. Mentor allowlist задаётся оператором, а не `/start`. Callback содержит ID попытки и revision; проверяются отправитель, назначение ментора, актуальность. Повтор принятия возвращает прежний результат, устаревший callback получает конфликт.

## Сценарии команд

| Команда | Поведение и граница |
|---|---|
| `/start` | Новый пользователь выбирает опубликованный курс, IANA-зону и HH:MM; существующий видит текущее задание и кнопки «Продолжить/Настроить». Resume меняет paused → active, прогресс сохраняется |
| `/today` | Возвращает незавершённое задание; если вчера не закончил — то же. Если принято сегодня — показывает завершённое и время следующего; если очередь задач закончилась — итог курса. На паузе без текущего задания предлагает resume, новое не назначает |
| `/ask <текст>` | На текущем задании: classifier предлагает explain/hint/review, при низком score — выбор. Explain вызывает RAG; hint идёт в ту же hint-policy. Review разбирает черновик без сдачи, предлагает `/submit`. Нет неявного подтверждения |
| `/hint` | Уровни 1: вопрос, 2: механизм, 3: небольшой пример; максимум 3, дальнейший вызов повторяет 3. Счётчик хранится в БД, повтор update его не увеличивает |
| `/submit <ответ>` | Сохраняет попытку и подтверждает получение до AI-анализа. Пустой/слишком длинный текст — ошибка. Файл/PR-ссылка хранится как текст, не исполняется и не скачивается автоматически |
| `/progress` | Показывает accepted/total, submitted и changes_requested отдельно, помощь/самоотчёт не прибавляет процент |
| `/pause` | Приостанавливает автоматические выдачи/напоминания; чтение текущего и добровольная сдача разрешены. Resume через `/start`; задания на паузе не накапливаются |

Повторная `/submit` с тем же payload для текущей submitted-попытки возвращает её ID и статус. Иной текст до review даёт понятный конфликт «дождитесь разбора»; после changes_requested создаётся новая попытка. Для повторов транспорта ключ — update_id; для кнопок/внутренних операций — operation key. Нельзя считать текст ответа глобальным idempotency key: одинаковый текст возможен в разных заданиях/попытках.

## Ежедневный ритм

Один scheduler в Go. Tick выбирает due enrollment, блокирует строку и проверяет active, локальную дату, prerequisite и наличие текущего задания. Если текущего нет, выдаётся первое допустимое в авторском порядке. Если текущее есть — напоминание о нём, максимум одно плановое уведомление за локальную дату. Нет накопления задач за пропущенные дни. `last_issued_date` запрещает два новых задания за локальный день; UNIQUE logical notification key ограничивает напоминания. `/today` до времени напоминания может выдать задачу; tick позднее напоминает о ней.

`next_due_at` вычисляется из HH:MM и IANA zone; не прибавлением 24 часов UTC. На DST-пропуске выбираем ближайшее следующее существующее время того же дня; на повторе часа — первое вхождение, logical date не допускает дубль. При смене зоны/времени повышается schedule_revision, старые pending notifications становятся suppressed. После возобновления показывается текущий шаг, новое плановое уведомление — в ближайшее будущее время, без рассылки за прошлые даты.

## Inbox, outbox и точки отказа

Long polling — обязательный маршрут, webhook не нужен для локального пилота. [Telegram getUpdates](https://core.telegram.org/bots/api#getupdates) подтверждает updates продвижением offset; durable `next_offset` сохраняется только после транзакционной обработки каждого update. Ошибка БД не продвигает offset. Некорректное событие фиксируется с результатом отказа, чтобы не зациклить поток. Одна транзакция включает processed_update, бизнес-изменение, ответ/result_ref и намерение отправки. Отправка Telegram идёт после COMMIT.

Перед отправкой scheduler-outbox снова проверяет active и schedule_revision. Это подавляет ещё не отправленные напоминания после `/pause`; запрос, уже ушедший в Telegram, отменить гарантированно нельзя. Для отправки сохраняется `sending` до внешнего запроса. При известном временном отказе максимум 3 попытки всего, включая первую, с backoff и `retry_after`; 403 блокирует доставки до ручного исправления. При сетевом timeout после отправки или crash в состоянии sending — uncertain. Автоматически повторять uncertain нельзя: оператор решает риск дубля, `/today` остаётся способом получить сохранённое задание. Exactly-once через внешний API не обещается.

| Отказ | Что сохраняется | Реакция |
|---|---|---|
| Crash до COMMIT | Прежний прогресс, update не подтверждён | Повторная обработка |
| Crash после COMMIT до send | Новый факт и pending outbox | Worker отправляет позже |
| Crash после send до записи sent | Новый факт, sending | uncertain; не удваивать учебное изменение |
| LocalAI timeout/OOM | Assignment/submission и версия | Авторский hint/явный отказ; zero automatic generation retry |
| Qdrant недоступен/не та версия | Курс и прогресс в PostgreSQL | Не отвечать по чужим источникам; rebuild или исправление config |
| Classifier недоступен | Явная команда/выбор пользователя | Кнопки explain/hint/review, без ML-router |
| MLflow недоступен | Запущенный pinned classifier | Продолжать serving, отложить обучение/выпуск |
| БД недоступна | Последний durable факт | Не подтверждать новую операцию; не продвигать offset |

## Лимиты и приватность

Начальные проектные лимиты, не измеренные capacity: 10 учеников; 1 text inference slot; 1 embedding slot, общее ограничение тяжёлой работы LocalAI — 1 на CPU. Ingest/training/evaluation идут в отдельное окно без интерактивной генерации. До 20 ожидающих AI jobs глобально, 2 на пользователя; до 100 ожидающих outbox, scheduler использует максимум 80 с резервом 20 для команд. При полном общем cap intake приостанавливается до освобождения; новые факты не подтверждаются без возможности атомарно сохранить результат/outbox. Admission под транзакционной блокировкой budget-строк, не через отдельный неблокирующий COUNT. Запрос ученика до 2000 Unicode code points; body HTTP модели до 256 KiB; контекст 4096 токенов, вход ≤3712 вместе с template, выход ≤384. Нельзя предполагать tokens=characters/4 для русского, нужен токенизатор выбранной модели. CPU inference deadline 120 с, срок ожидания AI job 5 мин; числа подлежат измерению. TTL feedback job не уничтожает сдачу, которую можно разобрать ментором.

Клиентский timeout не доказывает прекращение вычисления. Backend имеет своё ограничение исполнения; при неизвестном model timeout capability становится degraded и новая автоматическая генерация приостанавливается до контролируемого восстановления/подтверждения освобождения либо bounded restart модели. Команды состояния продолжают работать. Освобождение локального slot не выдаётся за доказательство свободной VRAM/CPU backend.

Новый index build включает все поддерживаемые опубликованные версии, нужные активным enrollments, с package hashes и обязательными filters. До release проверяется покрытие этого набора, не только latest курса. При смене encoder пересчитывается весь поддерживаемый набор; старый build сохраняется для rollback. Альтернативные раздельные коллекции требуют явного version→build routing, а не неявного выбора модели.

История диалога сокращается первой; текущая постановка, критерии и version filters сохраняются. Превышение лимита возвращает объяснимый отказ, не скрытое обрезание ответа ученика. Raw answers доступны ученику/назначенному ментору; логи не содержат токен бота и полный текст. Учебное допущение хранения: исходные ответы 30 дней после завершения пилота с экспортом/удалением по запросу; audit переходов минимизируется отдельно. Для реального запуска сроки согласуются с участниками. Метрики — агрегаты без user/chat ID.

## Порядок реализации

01: runtime-каркас/ресурсы → 02: ТЗ/system prompt/prompt-audit → 03: данные/метрики → 04: classifier tracking/serving → 05: Go text adapter/context/resources → 06: state/Telegram/scheduler/minimal inbox-outbox → 07: RAG/version filters/router → 08: hints/submissions/reviews → 09: evaluation gates → 10: bounded durable jobs/observability/faults → 11: release/rollback/restore → 12: 30-вопросное интервью. На 02 используется подготовленный model adapter, на 05 — собственная ограниченная Go-граница; на 06 помощь работает с фиксированным фрагментом, на 07 появляется поиск, на 08 — полноценная обратная связь. Это избавляет ранние задания от зависимостей на будущие знания.
