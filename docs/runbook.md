# Runbook будущего ProML Mentor

Документ для оператора учебного пилота. Команды ниже — контракт будущих Compose-сервисов из [stack](stack.md), сейчас этих конфигураций/скриптов нет. Они не выполнялись и не являются разрешением агенту запускать runtime. Один Go instance/poller; CPU-маршрут обязателен.

## Перед первым запуском

Зафиксировать reference/architecture, image digests, model revisions/hashes, backend bundle, Python lock, package/rubric/prompt/config versions. Отдельно подготовить секреты и allowlist ментора. Проверить права на учебные данные/веса в составе будущей поставки. Нет определённых прав или совместимого артефакта — запуск не объявляется готовым.

Для первого урока достаточно postgres/localai. Для финала нужен весь собственный runtime. Telegram token используется только одним poller; network и настройки зоны известны. Установку host driver/загрузку больших weights выполняют заранее по отдельному согласованному этапу, не в час занятия.

## Порядок запуска после реализации

1. Поднять PostgreSQL; дождаться процесса и readiness.
2. db-init создаёт app/mlflow БД и роли при отсутствии; migrate доводит совместимую схему.
3. Поднять model server и запустить model-verify для exact text/embedding contracts. Медленный warmup отделить от server readiness.
4. import-course проверяет весь пакет/IDs/DAG/права и атомарно публикует версию.
5. ingest-course создаёт согласованный index build; encoder/dimension/prefix/normalization совпадают с manifest.
6. classifier загружает exact доверенный Pipeline; registry не запрашивается на каждом prediction.
7. App стартует с DB/schema ready, один scheduler/poller; capability AI может быть degraded без запрета команд состояния.
8. Поднять metrics/panels; выполнить разрешённый учебный сценарий и сохранить фактический протокол.

Пример формы будущих команд, не готовая инструкция к существующему стеку:

```sh
docker compose up -d postgres
docker compose run --rm db-init
docker compose run --rm migrate
docker compose up -d localai qdrant mlflow classifier
docker compose run --rm model-verify
docker compose run --rm import-course
docker compose run --rm ingest-course
docker compose up -d app prometheus grafana
```

Фактические аргументы берутся из release manifest; секреты не передаются в командной строке. Проверка готовности и качества — разные действия. Результат чужого checkpoint подписывается отдельно от собственного запуска.

## Диагностика: сначала определить слой

| Симптом | Первое наблюдение | Следующее безопасное действие |
|---|---|---|
| /progress не отвечает | Go live/ready, DB/schema/pool, outbox age | Не менять модель до выяснения состояния БД/доставки |
| /ask не отвечает, state работает | AI capability, waiting age, model logs | Показать fallback; отличить queue timeout от inference |
| HTTP 200, но нет пригодного текста | Protocol category/body/schema/source IDs | Не считать успехом, сохранить обезличенный пример |
| Wrong lesson/version | Enrollment/package/index/prompt versions | Запретить генерацию по mismatch; исправить filter/manifest |
| Повтор сообщения | update/operation/outbox keys, sending/uncertain | Не повторять учебный переход, разобрать delivery отдельно |
| Секрет появился в логе | Конкретный источник логирования/доступ | Прекратить утечку, сменить затронутый секрет, не включать его в отчёт |

Логи читаются за релевантный интервал с release/request ID. Полные ответы учеников и tokens не публикуются. Один симптом не является диагнозом. В журнале отделяются факты и гипотезы.

## Отказ или OOM модели

Сохранённые assignments/submissions не откатываются. AI capability становится degraded; /today, /progress, /pause и приём текста работают с БД; hints используют авторский материал. Feedback отмечается failed/pending human review, не accepted.

Различить: RAM cgroup OOM, VRAM OOM, неверный путь/ревизию, слишком длинный input, busy/timeout. Снять условия модели/quant/context/concurrency и release. Уменьшить объём работы: history/context/output/concurrency; при необходимости вернуться к CPU/предыдущему compatible manifest. Не «лечить» нехватку памяти большим timeout и не создавать реальный OOM для демонстрации.

При восстановлении модели сначала model-verify, потом явный пробный запрос. Не перезапускать все старые generation jobs автоматически. Неизвестный вызов после call_started_at требует явного решения о повторе. Задание/сдача доступны независимо от него.

После неизвестного model timeout новая автоматическая генерация приостановлена: проверяется фактическая занятость backend либо выполняется ограниченный restart model server по процедуре оператора. Освобождение HTTP slot не доказывает прекращение расчёта. Только затем возвращается AI capability, без очереди скрытых повторов.

## Очередь заполнена

Наблюдать waiting/running, oldest age, reject, service time и errors. Нельзя решить нехватку capacity бесконечным ростом cap. Исходные лимиты: 20 waiting global/2 per user/1 тяжёлый вызов; queue expiry 5 минут, inference deadline 120 секунд. Это проектные значения.

Admission атомарен под budget lock, повтор operation key не занимает второй слот. Просроченная job освобождает budget и получает явный статус; submission не удаляется. Снижение нагрузки/приостановка фонового ingestion предпочтительнее retry storm. Для outbox cap 100, scheduler cap 80 с резервом 20 для команд; при полном общем cap intake ждёт освобождения. Увеличение лимитов — измеренное изменение config, не ручное бесследное исправление.

## Worker умер

Проверить lease_until/token/call_started_at. Локальную безопасную подготовку можно reclaim после expiry. Результат старого token отклоняется. Если внешний model call мог начаться, сохранить unknown outcome/failed и предложить явный retry. Для sending Telegram — uncertain, другая политика.

Не сбрасывать все running в pending одним UPDATE без учёта вида работы. Перед перезапуском приложение прекращает intake/claims, ограниченно ждёт, отменяет contexts, дожидается workers и закрывает pool.

## Telegram: повторы и неопределённость

processed_update/result/state/outbox фиксируются вместе; next_offset не движется раньше durable результата. Один poller. Повтор update возвращает прежний результат.

Pending outbox можно отправить позже; перед отправкой проверяются paused/schedule_revision. 429 учитывает retry_after, известные временные отказы имеют максимум 3 попытки/backoff. Невалидный получатель/403 не лечится вечным retry. Timeout после send или crash между sending и sent — uncertain.

Оператор открывает запись, узнаёт, какой факт уже сохранён, и решает риск повторной доставки. Автоматически считать сообщение точно отправленным или точно не отправленным нельзя. /today выдаёт актуальный факт без повторного назначения. Пауза подавляет queued reminder, но не гарантирует отмену уже ушедшего запроса.

## Поиск дал другую версию или изменился encoder

Остановить AI-ответ по mismatch, оставить чтение задания/состояние. Сверить enrollment course/version, package hash, visibility и collection manifest. Не убирать filter ради восстановления «каких-нибудь ответов».

Для нового embedding: сохранить старый encoder/index; построить новую collection из immutable пакета; записать prefix/pooling/normalization/dimension/chunker; оценить на dev/допущенном протоколе; переключить release вместе с query encoder. Одинаковая dimension не основание append в старую collection. Rollback возвращает старую пару.

Новый build содержит все поддерживаемые опубликованные версии и их hashes. До переключения сценарий старого enrollment 1.0.0 должен работать после добавления 1.1.0; публикация latest не меняет его закрепление. Старый build хранится на окно rollback.

## Обновление и выпуск

1. Зафиксировать candidate и изменение одного фактора на dev.
2. Заморозить code/data/model/prompt/config/index/rubric и критерии.
3. Подготовить final report, review critical failures и human gate. Повторно известный final не объявлять независимым.
4. Сделать backup обеих БД/ролей и artifact inventory; сохранить previous compatible manifest.
5. Проверить schema compatibility по плану изменения; избегать destructive migration в обычном model release.
6. Выпустить exact images/artifacts; выполнить разрешённый smoke/journey; наблюдать errors/age/latency и качество.
7. Зафиксировать accept либо rollback reason, условия и невыполненное.

Registry alias разрешается заранее; mutable alias/галерея не являются единственной идентичностью deployment. MLflow недоступен — текущий pinned classifier продолжает работу, новый выпуск откладывается.

## Совместимый rollback

Триггер: critical state/trust/version failure, quality gate regression либо ухудшение operations сверх заранее заданного бюджета. Сначала ограничить нагрузку и влияние, сохранить минимальные диагностические факты, затем вернуть previous compatible manifest.

Вернуть app/model/prompt/config и согласованный encoder/collection. Убедиться, что схема поддерживается этой версией. Не пересчитывать accepted и не удалять submissions ради «чистого старта». При несовместимой схеме нужен отдельный аварийный план/restore, а не обещание, что старый image всё исправит.

## Backup и восстановление

Проектные цели пилота: RPO ≤24 часа при ежедневной копии и перед release; RTO ≤1 часа. Они пока **не измерены**. Backup включает learning/MLflow metadata и роли, artifact files, published packages, manifests и необходимые конфигурации. Weights можно восстановить по exact revision/hash из проверяемого источника, но отсутствие сети увеличит RTO; локальная копия учитывается отдельно.

Копия на том же диске — staging, не защита от потери хоста. Отдельная копия выводится на другой носитель/место, доступ ограничен. Секреты восстанавливаются по отдельной процедуре, не кладутся в открытый архив отчёта. Наличие backup файла не доказывает восстановимость.

Порядок restore: отдельный Compose project и новые volumes → poller/отправитель отключены → восстановить PostgreSQL/роли → согласовать artifact/config manifest → открыть контрольные записи/версии → rebuild Qdrant или restore совместимого индекса → model/classifier verify → разрешённый journey на изолированной копии → записать recovery point/фактическую длительность. Только затем планируется переключение исходной среды.

Restore может потерять данные после recovery point. Не путать его с model rollback без потери прогресса. Не удалять исходные тома до решения и сохранения наблюдений. Малый учебный restore на 11 демонстрируется на контрольной копии, без второго poller с тем же token.

## Drift и разногласие оценок

Новый словарь/доля review — повод изучить срезы по урокам, version и времени. Получить отложенные ручные метки с правами/приватностью, проверить data quality и errors. Не обучать автоматически по собственным предсказаниям. Новые данные проходят тот же split/training/evaluation/registry/gate.

Judge/AI-feedback не совпал с ментором — сохранить обе оценки, конкретный критерий и источник. Подтверждённый review не переписывается автоматически. Ошибка rubric/gold исправляется новой версией и симметричной оценкой, не скрытым изменением результата.

## Короткий incident report

Время/release → симптом → влияние на ученика → затронутые факты/границы → наблюдения → гипотезы → действия → результат → неизвестное → предотвращение повторения. Не указывать персональные тексты/секреты. Все будущие проверки отмечаются отдельно от выполненных наблюдений.
