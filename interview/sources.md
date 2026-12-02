# Источники вопросника и правила объединения

Дата обращения к открытым источникам: **3 декабря 2026 года**. Формулировки и разборы написаны для ProML своими словами. Мы объединяем темы, а не копируем большие списки и ответы.

## Что удалось установить

Присланный фрагмент соответствует каталогу [«Эйч»: Machine Learning / AI](https://app.h.careers/interview-questions/ml): поисковая выдача показывает тот же раздел и число 2885. Полное содержимое каталога через средство чтения не открылось. Для карты ниже использован именно предоставленный пользователем фрагмент из 20 пунктов; весь каталог не анализировался.

Число записей, порядок на странице и логотипы компаний не дают независимой статистики частоты. Мы не утверждаем, что конкретная компания задаёт наш вопрос, и не выдаём подборку за доказанный «топ-30 рынка».

## Откуда берём темы

| Источник | Для чего использован | Ограничение |
|---|---|---|
| [Эйч: ML/AI](https://app.h.careers/interview-questions/ml) | Предоставленные 20 примеров: ML, DL, Python/concurrency, RAG и опыт | Атрибуции компаниям не подтверждаем; полный каталог не прочитан |
| [Chip Huyen: ML Interviews Book](https://huyenchip.com/ml-interviews-book/) и [раздел Basics](https://huyenchip.com/ml-interviews-book/contents/7.1-basics.html) | Разделение ролей, основы ML, оценка, рассуждение о системе | Авторский опыт и учебный отбор, а не общерыночная частотная выборка |
| [andrewekhalel/MLQuestions](https://github.com/andrewekhalel/MLQuestions) | Повторяющиеся семейства over/underfitting, regularization, ensembles, dropout, precision/recall/F1 | Используем карту вопросов; технические ответы проверяем по первичным источникам |
| [khangich/machine-learning-interview](https://github.com/khangich/machine-learning-interview) | Связь ML-основ с design, serving и проектным опытом | Публичный study plan и авторские истории не доказывают частоту по компаниям |
| [RAG engineer question bank](https://github.com/landedjobs/rag-engineer-interview-questions) | Современная карта тем retrieval, chunking, reranking, evaluation и эксплуатации | Подборка практиков; не принимаем маркетинговые обещания как доказательство |
| [Amazon: Applied Scientist Interview Prep](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/applied-scientist) | Первичный пример того, что работодатель оценивает техническое рассуждение, coding и опыт; структура STAR | Это руководство конкретного работодателя и роли, а не универсальный регламент |

Дополнительно просматривались LLM-подборки. Их безусловные утверждения о «всех современных моделях», гарантированном устранении галлюцинаций или бесплатном длинном контексте не переносились в ответы. Название вопроса может быть полезным, даже если размещённый рядом ответ требует исправления.

## Как получился итоговый состав

Сначала сгруппированы синонимы: train/validation/test, dev/final, precision/recall/F1, overfitting и переобучение. Затем выделены три типа: основа маршрута AI backend/MLOps; углубление под вакансию; рассказ об опыте.

Главный приоритет — тема встречается в открытых картах и нужна разработчику, отвечающему за AI-приложение. Проектные кейсы проверяют перенос знания: общий вопрос об идемпотентности применяется к Telegram, общий вопрос о версии — к индексу курса. Повторяемость тем — качественное наблюдение редактора, а не вычисленная вероятность появления на следующем интервью.

У основного списка остаются Q01–Q30. Это сохраняет связи с занятиями и регламент. X01–X20 раскрывают нейросетевые, алгоритмические и системные продолжения; H01–H04 — опыт и мотивацию. На финале дополнительные блоки не спрашиваются сверх тридцати.

## Куда попали все 20 присланных пунктов

| № в исходном фрагменте | Нормализованная тема | Где в ProML |
|---|---|---|
| 1 | Потоки, процессы, async | X13; нагрузка inference — Q19 |
| 2 | Dropout | X02; общая регуляризация — Q03 |
| 3 | Метрики классификации | Q04, X06 |
| 4 | Переобучение | Q03 |
| 5 | Регуляризация | Q03, X01 |
| 6 | Виды токенизации | Q05, X08 |
| 7 | Команда и поступление задач | H03 |
| 8 | Рассказ о себе | H01 |
| 9 | Градиентный бустинг | X03 |
| 10 | Проект и личный вклад | H02, первые пять минут финала |
| 11 | Recall и precision | Объединено с Q04 |
| 12 | Overfitting / underfitting | Объединено с Q03 |
| 13 | Квантование | Q08 |
| 14 | Причина смены работы | H04 |
| 15 | Компромисс precision/recall | Q04, X06; контрпример совместного улучшения |
| 16 | Bi-encoder / cross-encoder | Q13, X10 |
| 17 | Attention на длинном контексте | Q09, X09 |
| 18 | SGD, Momentum, RMSProp, Adam, AdamW | X04 |
| 19 | Изменяемость типов | X14 |
| 20 | Подготовка документов для RAG | Q14; поиск — X10, X16–X17 |

Опечатка «мультитрейдинг» нормализована до многопоточности. Упоминание Milvus в исходном примере не добавляет новый компонент: в проекте остаётся Qdrant; механизм подготовки и поиска объясняется без привязки к одному вендору.

## Первичные опоры технических ответов

Это источники проверки понятий, не дополнительные зависимости проекта. Версия документации не означает, что соответствующий framework установлен или входит в обязательный runtime.

| Тема | Первичный источник |
|---|---|
| Разделение, CV и preprocessing | [scikit-learn 1.7: cross-validation](https://scikit-learn.org/1.7/modules/cross_validation.html), [Pipeline](https://scikit-learn.org/1.7/modules/compose.html#pipeline), [leakage](https://scikit-learn.org/1.7/common_pitfalls.html#data-leakage) |
| Метрики и калибровка | [Classification metrics](https://scikit-learn.org/1.7/modules/model_evaluation.html#classification-metrics), [average precision](https://scikit-learn.org/1.7/modules/generated/sklearn.metrics.average_precision_score.html), [calibration](https://scikit-learn.org/1.7/modules/calibration.html) |
| Линейные модели и ансамбли | [Linear models](https://scikit-learn.org/1.7/modules/linear_model.html), [gradient boosting](https://scikit-learn.org/1.7/modules/ensemble.html#gradient-boosting) |
| Dropout и режим оценки | [PyTorch Dropout](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Dropout.html), [autograd modes](https://docs.pytorch.org/docs/2.15/notes/autograd.html#locally-disabling-gradient-computation) |
| Оптимизация | [Adam](https://arxiv.org/abs/1412.6980), [AdamW](https://arxiv.org/abs/1711.05101) |
| Tokenizer | [Hugging Face](https://huggingface.co/docs/transformers/main/tokenizer_summary) |
| Attention | [FlashAttention](https://arxiv.org/abs/2205.14135), [Longformer](https://arxiv.org/abs/2004.05150), [Performer](https://arxiv.org/abs/2009.14794) |
| Reranking | [Sentence Transformers](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html), [Sentence-BERT](https://arxiv.org/abs/1908.10084) |
| Адаптация LLM | [LoRA](https://arxiv.org/abs/2106.09685) |
| Python и Go | [Python 3.12 threading](https://docs.python.org/3.12/library/threading.html), [asyncio](https://docs.python.org/3.12/library/asyncio.html), [data model](https://docs.python.org/3.12/reference/datamodel.html), [Go concurrency](https://go.dev/blog/waza-talk), [slices](https://go.dev/blog/slices-intro) |
| Очереди inference и batching | [Triton batchers](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html); используем как объяснение компромисса, Triton в стек не добавляем |
| MLOps | [Google Cloud: CI/CD/CT](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning), [MLflow Registry](https://mlflow.org/docs/latest/ml/model-registry/) |
| Injection и judge | [OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/), [LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) |
| Поиск и выпуск | [Qdrant indexing](https://qdrant.tech/documentation/manage-data/indexing/), [hybrid queries](https://qdrant.tech/documentation/search/hybrid-queries/), [SRE canarying](https://sre.google/workbook/canarying-releases/) |

Расчёты и мини-сценарии в ответах — авторские учебные примеры. Источники подтверждают механизм, а не выполнение ProML и не результаты его измерений. Для практических гарантий требуются реализованные каркасы и отдельные наблюдения.
