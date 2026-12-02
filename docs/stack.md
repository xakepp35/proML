# Проект будущего Docker Compose

Это спецификация конфигурации. Файлы compose.yaml/compose.gpu.yaml, Dockerfiles, образы и runtime на этом этапе **не создаются**. Список сервисов/команд задаёт будущий контракт для преподавательских каркасов. Разрешение на выполнение из документа не следует.

## Состав и необходимость

| Сервис | Задача | Почему отдельный | Новое ограничение |
|---|---|---|---|
| app | Go: Telegram, learning policy, scheduler, workers, RAG | Один процесс/экземпляр, внутренние модули | Порядок locks, bounded работа, shutdown |
| postgres | Учебное состояние, очередь, отдельная БД MLflow | Один engine, разные БД/роли | Backup, миграции, единый хост |
| localai | Text и embedding API | Модели обслуживаются вне Go | RAM/VRAM, прогрев, backend bundle |
| qdrant | Производный индекс | Контракт векторов/metadata filters | Rebuild и согласованная версия |
| classifier | Маленький Python/sklearn HTTP service | Использует доверенный Pipeline в своём окружении | Exact model version, input limits |
| mlflow | Tracking/registry/artifact proxy | Нужен lifecycle classifier | Metadata/artifact backup, недоступность блокирует выпуск |
| prometheus | Сбор метрик app/classifier | Достаточно одного сборщика | Retention и кардинальность |
| grafana | Панели для принятых сигналов | Нужна диагностика 10 | Provisioning и учётная запись оператора |

Без Redis/Kafka/S3, OIDC, reverse proxy, отдельного scheduler и tracing cluster. Они не требуются малому локальному пилоту. PostgreSQL-очередь достаточна при ограниченном объёме. MLflow metadata и учебное состояние разделены БД/ролями. MLflow artifact proxy пишет в собственный том; app не спрашивает registry на каждом запросе.

## Референтные версии

Зафиксированы по первичным источникам на 2026-12-02 как **исходные версии для реализации**, не как испытанный совместимый набор. Обновление reference — явное изменение документа/manifest с release notes и будущей квалификацией.

| Основа | Версия | Первичный источник |
|---|---|---|
| Go toolchain | 1.27.4 | [Go downloads](https://go.dev/dl/) |
| PostgreSQL | 17.12 | [Release 17.12](https://www.postgresql.org/docs/17/release-17-12.html) |
| LocalAI | 5.1.1 | [Release v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1) |
| Qdrant | 1.20.3 | [Release v1.20.3](https://github.com/qdrant/qdrant/releases/tag/v1.20.3) |
| Python | 3.12.16 | [Python release](https://www.python.org/downloads/release/python-31216/) |
| scikit-learn | 1.7.2 | [Release notes 1.7.2](https://scikit-learn.org/1.7/whats_new/v1.7.html) |
| MLflow | 3.18.0 | [Release v3.18.0](https://github.com/mlflow/mlflow/releases/tag/v3.18.0) |
| Prometheus | 3.16.0 | [Release v3.16.0](https://github.com/prometheus/prometheus/releases/tag/v3.16.0) |
| Grafana OSS | 13.3.2 | [Release v13.3.2](https://github.com/grafana/grafana/releases/tag/v13.3.2) |

Это версии программ, не выдуманные image digests. На следующем этапе создаются точные image references tag+digest для linux/amd64, lock всех Python-зависимостей и PostgreSQL-драйвера MLflow, backend bundle LocalAI и artifact hashes. Пока таких lock/digests нет, воспроизводимый стек не объявляется реализованным или проверенным. Нельзя использовать latest или автоматически обновляющийся gallery alias как runtime-идентичность.

Go app и prompt-audit — один учебный образ с несколькими командами. Classifier/train/evaluate — один согласованный Python-образ; MLflow может быть производным образом с закреплённым PostgreSQL-драйвером. Text/embedding backend и dependencies поставляются подготовленным LocalAI-образом/bundle, а не незафиксированным скачиванием на первом запросе. Model revisions в [hardware](hardware.md).

Конфигурации получают версии: app-config-v1, context-v1, routing-v1, index-chunker-v1, prompt-explain-v1, rubric-v1; содержимое и реальные SHA256 войдут в release manifest после создания файлов. Имя v1 само по себе не заменяет hash.

## Тома и первичное состояние

| Том/источник | Назначение | Режим/восстановление |
|---|---|---|
| pgdata → /var/lib/postgresql/data для PostgreSQL 17 | Learning DB и MLflow metadata | Primary; согласованный logical backup обеих БД/ролей |
| mlflow-artifacts | Pipeline, run artifacts/reports | Primary для локальных артефактов; копия/hash |
| model-files | Один GGUF и согласованный E5 bundle | Read-only для serving; проверяемые immutable файлы |
| localai-backends/config/data | Закреплённый backend bundle и служебные данные | Config read-only, writable только нужные каталоги |
| qdrant-storage | Векторы/payload | Производное; rebuild по package/encoder manifest |
| course-packages | Опубликованные исходные материалы и manifest | Read-only; версия в Git/архиве, без mutable правки |
| prometheus-data | Временные ряды | Retention 7 дней и budget диска; не учебная истина |
| grafana-data | Локальные настройки/UI state | Provisioning dashboards в Git, volume при необходимости |
| backup-output | Локальная staging-копия | Для аварии диска копия выводится вне этого хоста/диска |

Том не backup. Не используются домашние абсолютные пути автора, личные домены и LAN IP. Named volumes принадлежат конкретному Compose project; изолированный restore получает другие имена. Не переносим путь PostgreSQL 18 из соседнего репозитория в reference PostgreSQL 17.

Публичный package содержит rights/manifest/prerequisites/task IDs/hints. Mentor-only рубрики не монтируются в student retrieval. Опубликованная версия неизменяема; import проверяет весь пакет до атомарной публикации.

## Сети и секреты

Backend network для app/postgres/localai/qdrant/classifier/mlflow/prometheus/grafana; для model/state-сервисов без внешнего доступа по умолчанию. App дополнительно имеет egress к Telegram. Подготовка/download вынесена в отдельное явное окно, после него serving не требует gallery downloads.

UI Prometheus/Grafana/MLflow при необходимости публикуются только на 127.0.0.1. PostgreSQL/Qdrant/classifier/model API не открываются во внешний интернет. Внутренние имена — имена сервисов, не IP машины.

Несекретная конфигурация версионируется; .env.example содержит только имена и безопасные учебные значения. Bot token, пароли БД, LocalAI key и Grafana bootstrap password — отдельные неотслеживаемые файлы, смонтированные как Compose secrets. Compose secret не является зашифрованным vault: доступ к хосту/файлам остаётся ответственностью оператора. Не печатаем секреты в logs, argv, отчёты и prompts. Роли app/mlflow ограничены своими БД; миграционная роль отделена от runtime.

## Зависимости и готовность

Сначала postgres healthy → db-init completed → migrate completed. App зависит от готовой БД/совместимой схемы, **не от вечной доступности LocalAI/Qdrant/classifier**: иначе model-down лишит ученика /pause и /progress. AI capability имеет отдельный degraded status.

MLflow зависит от своей БД/init; train — от готового MLflow и данных; classifier — от заранее зафиксированного артефакта, не от запроса alias на каждый inference. Import зависит от БД, ingest — от encoder/Qdrant и опубликованного package. Ingest/training/evaluation тяжёлой модели не работают одновременно с интерактивной CPU-генерацией: это отдельное окно обслуживания.

Compose различает service_started, service_healthy и service_completed_successfully; краткий depends_on сам по себе не доказывает готовность и не является runtime-менеджером отказов. Правила — [Docker startup order](https://docs.docker.com/compose/how-tos/startup-order/). Повторные соединения, deadlines и деградацию реализует приложение.

| Компонент | Проверка | Что ещё не доказано |
|---|---|---|
| postgres | pg_isready; отдельный schema probe после миграций | Бизнес-инварианты/backup |
| app | /livez процесс; /readyz DB+schema+работники; /capabilities отдельно | Качество модели |
| localai | /readyz server, отдельный model-verify конкретной версии | Все модели прогреты/объясняют хорошо |
| classifier | /readyz: Pipeline/version/signature загружены | Общая accuracy |
| qdrant | /readyz и отдельная проверка collection contract | Retrieval quality |
| mlflow | /health плюс служебный read metadata/artifact в подготовке | Качество зарегистрированной модели |
| prometheus | /-/ready | Что сигнал выбран правильно |
| grafana | /api/health | Что данные свежие и вывод верен |

Probe-команды должны реально присутствовать в образах. Не предполагаем curl/wget в каждом upstream image: преподаватель добавляет закреплённый небольшой probe в производный образ или использует родной клиент. Начальные interval 10–15 с, timeout 3–5 с, retries 6, start_period до 120 с для model server — проектные параметры. Model warmup не вызывается каждым частым healthcheck.

## Ресурсный план CPU

| Сервис | CPU ceiling | RAM ceiling | pids |
|---|---:|---:|---:|
| app | 0,5 | 0,5 GiB | 128 |
| postgres | 0,75 | 1 GiB | 256 |
| localai, text+embedding | 4 | 6 GiB | 512 |
| qdrant | 0,5 | 0,75 GiB | 256 |
| classifier | 0,5 | 0,5 GiB | 128 |
| mlflow | 0,5 | 1 GiB | 256 |
| prometheus | 0,25 | 0,75 GiB | 128 |
| grafana | 0,25 | 0,75 GiB | 256 |

Суммарные RAM ceilings — 11,25 GiB; это не измеренный RSS и не требование, что каждый всегда потребляет максимум. Для ОС/page cache/запаса на reference 16 GiB оставлено около 4,75 GiB. CPU ceilings — 7,25, не выделенные эксклюзивные ядра. Threads text backend ограничиваются отдельно. One-shot train/eval получают до 2 CPU/2 GiB в отдельное окно; сумма пиков не скрывается за словом reservation. Потребление и достаточность ещё предстоит измерить.

Restart on-failure с ограниченным backoff, init там, где нужен корректный reaping, no-new-privileges, минимум capabilities, read-only rootfs при наличии writable tmp/томов, log rotation 10 MiB ×3. Эти настройки адаптируются под реальные UID/потребности образа, не копируются вслепую. Shutdown app: stop intake → wait bounded workers → cancel → close pool. Model server получает больший grace period.

Backend ограничивает собственное исполнение одним тяжёлым запросом; один client slot не заменяет этот предел. Неизвестный timeout останавливает автоматический admission к модели до управляемого восстановления. Новый index build покрывает все поддерживаемые course versions активных enrollments; rebuild только latest запрещён, даже если его smoke успешен.

## Одноразовые команды будущего стека

db-init, migrate, model-verify, import-course, ingest-course, train-classifier, evaluate, export-classifier, prompt-audit, backup, restore. Они запускаются явно через Compose run, имеют конечное время/exit code и artifact report. Init/migrate/import/ingest идемпотентны относительно версии; повтор не изменяет опубликованный курс/подтверждённый прогресс. Пустая БД и существующая БД различаются; bootstrap не перезаписывает действующие роли/секреты.

GPU override меняет LocalAI image/device/backend config; остальные владельцы состояния и интерфейсы сохраняются. Capabilities gpu обязательны, выбирается конкретный device, не одновременно count и device_ids. [Официальная схема Docker](https://docs.docker.com/compose/how-tos/gpu-support/). GPU/driver установка и запуск сейчас не выполнялись.

## Что заимствовано и что осталось сделать

Из ../localai/platform: healthchecks, readiness gates, persistent volumes, ресурсные ceilings, явные versions/digests, secrets/config separation и GPU reservation. Их S3/OIDC/домены/host paths/другие платформенные зависимости в курс не перенесены. Из наблюдаемости взят принцип вопроса к сигналу, а не весь стек коллектора/логов.

Осталось реализовать конфигурацию/образы/каркасы, разрешённо проверить probes и права томов, совместимость CPU/backend/моделей, собрать lock/digests и измерить RSS/VRAM/latency/restore. До этого документ не является готовым Compose-стеком.
