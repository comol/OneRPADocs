# Установка TemplatesSearchServer

## Предварительные требования

1. Docker Engine или Docker Desktop запущен
2. LM Studio запущен (рекомендуется)

## Создание папки для данных

```powershell
New-Item -ItemType Directory -Force -Path "E:\bases\mcp_templates"
```

## Команды запуска

### С LM Studio (рекомендуется)

```powershell
docker run -d --restart unless-stopped -p 127.0.0.1:8004:8004 `
  --name 1c_templates_mcp `
  --ulimit nofile=65536:65536 `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e RESET_CACHE=false `
  -e RESET_DATABASE=false `
  -e EMBEDDING_API_BASE=http://host.docker.internal:1234/v1 `
  -e EMBEDDING_API_KEY=lm-studio `
  -e EMBEDDING_MODEL=Qwen3-Embedding-4B `
  -v "E:/bases/mcp_templates:/app/chroma_db" `
  comol/template-search-mcp:latest
```

### С CPU (без GPU)

```powershell
docker run -d --restart unless-stopped -p 127.0.0.1:8004:8004 `
  --name 1c_templates_mcp `
  --ulimit nofile=65536:65536 `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e RESET_CACHE=false `
  -e RESET_DATABASE=false `
  -e LOCAL_EMBEDDING_MODEL=ai-forever/FRIDA `
  -v "E:/bases/mcp_templates:/app/chroma_db" `
  comol/template-search-mcp:latest
```

Полнотекстовый индекс держит открытыми файлы RocksDB. Лимита Docker по умолчанию (1024) не хватает на разовую перезапись корпуса, и без `--ulimit nofile=65536:65536` контейнер не доходит до готовности. Образ поднимает мягкий лимит сам, но не выше жёсткого, который задаёт только этот флаг.

## Переменные окружения

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `LICENSE_KEY` | Лицензионный ключ | Обязательно |
| `RESET_DATABASE` | Построить новое поколение индекса шаблонов. Также срабатывает автоматически при несовпадении размерности эмбеддингов. Сохранённый индекс продолжает отвечать, пока замена не проверена и не переведена в обслуживание; `templates.db` не затрагивается | `false` |
| `RESET_CACHE` | Удалить скачанные веса embedding-модели и загрузить их заново | `false` |
| `USESSE` | SSE транспорт (для legacy клиентов) | `false` |
| `HTTP_PORT` | Порт HTTP-сервера | `8004` |
| `EMBEDDING_MODEL` | Имя модели, с которым вызывается внешний API эмбеддингов | `qwen/qwen3-embedding-8b` |
| `LOCAL_EMBEDDING_MODEL` | Hugging Face repo id локальной CPU-модели. Порядок разрешения: `LOCAL_EMBEDDING_MODEL` → `OFFLINE_EMBEDDING_MODEL` → `EMBEDDING_MODEL` → `OPENAI_MODEL` → локальное значение по умолчанию | `intfloat/multilingual-e5-small` |
| `EMBEDDING_API_BASE` | URL API сервера (LM Studio, Ollama, OpenRouter). Суффикс `/v1` добавляется автоматически | — |
| `EMBEDDING_API_BASE_NO_V1` | Передавать базу API дословно, без автодобавления `/v1` (значения `1`, `true`, `yes`) — для шлюзов, отдающих OpenAI-совместимый API без суффикса `/v1`. С 10.10.2026 | `false` |
| `EMBEDDING_API_KEY` | Ключ API | `lm-studio` |
| `EMBEDDING_DIMENSIONS` | Явное указание размерности эмбеддингов. Для моделей с переменной размерностью (Qwen3, text-embedding-3). Если не указано — определяется автоматически. Неподдерживаемым параметр `dimensions` считается только при ответе `400`/`422`; при другой ошибке стартовая проверка повторяется, размерность не меняется | *(авто)* |
| `EMBEDDING_API_TIMEOUT` | Предел одного запроса к API эмбеддингов в секундах, на попытку. Задаётся сервером явно, а не наследуется из SDK: это ожидание семантической полосы, за которой стоит полнотекстовая. Значение по умолчанию рассчитано на пакет из `EMBEDDING_BATCH_SIZE` фрагментов при индексации, а не только на один запрос | `60` |
| `EMBEDDING_ENCODING_FORMAT` | Формат вектора в запросе к OpenAI-совместимому API. `float` — по умолчанию. `sdk` (также `default`, `none`) оставляет выбор клиентской библиотеке: она запрашивает base64 и сама его декодирует; Yandex text-embeddings на такой запрос отвечает 400. Значение `base64` не поддерживается: сервер пишет предупреждение и использует `float`. Читается при старте процесса, применяется и к стартовой проверке API | `float` |
| `EMBEDDING_BATCH_SIZE` | Сколько текстов уходит в одном запросе эмбеддингов. Для Yandex text-embeddings нужно `1`. Совместимое имя — `MAX_BATCH_SIZE`. Читается при старте процесса | `100` |
| `EMBEDDING_MAX_ATTEMPTS` | Сколько раз отправляется один запрос к API эмбеддингов: первая попытка плюс повторы после таймаута, обрыва соединения, `429` или `5xx`; паузу между повторами выдерживает клиент. Раньше это число задавал SDK (3) и изменить его было нельзя. `1` — без повторов. Каждая попытка ограничена `EMBEDDING_API_TIMEOUT`. На индекс не влияет. Пакет индексации при временном сбое API повторяется ещё трижды (через 5, 15 и 30 с); потерянный пакет останавливает сборку поколения | `3` |
| `EMBEDDING_ALLOW_OFFLINE_FALLBACK` | Разрешить переход на `LOCAL_EMBEDDING_MODEL`, если API эмбеддингов не ответил при старте. Даже при `true` локальная модель не заменяет непустой индекс, построенный через API: старт отклоняется (`FallbackIndexRefused`), индекс сохраняется. С 27.09.2026 | `false`, если задан `EMBEDDING_API_BASE`; иначе `true` |
| `TEMPLATES_DB_PATH` | Путь к SQLite-базе шаблонов и заметок | `/app/chroma_db/templates.db` |
| `ZVEC_DB_PATH` | Каталог коллекций zvec | `/app/chroma_db/zvec_db` |
| `RECALL_RELEVANCE_THRESHOLD` | Максимальная cosine-distance для результата `recall` | `1.0` |
| `TEMPLATE_RELEVANCE_THRESHOLD` | Максимальная cosine-distance для результата `templatesearch`; задаётся отдельно от `recall`, потому что описания кода и свободные заметки — разный текст | `1.0` |
| `FUSION_RANK_CONSTANT` | Константа reciprocal rank fusion при объединении семантического и полнотекстового маршрутов | `60` |
| `FTS_DEFAULT_OPERATOR` | Как объединяются соседние термины в полнотекстовом маршруте: `OR` или `AND` | `OR` |
| `GROUP_RESULT_CAP` | Максимум документов одного шаблона в ответе | `1` |
| `GROUP_CANDIDATE_BUDGET` | Сколько различных шаблонов запрашивается в выборке кандидатов | `11` |
| `INDEX_GENERATION_RETENTION` | Сколько поколений каждой коллекции хранится на диске; значение меньше 2 повышается до 2, потому что откатиться на удалённый индекс нельзя | `2` |
| `EMBEDDING_TRUST_REMOTE_CODE` | Разрешить выполнение пользовательского кода модели; требует allowlist и неизменяемую ревизию | `false` |
| `EMBEDDING_TRUST_REMOTE_CODE_MODELS` | Разрешённые model ID для remote code, через запятую. Сверяется с `LOCAL_EMBEDDING_MODEL` — allowlist решает, что выполняется локально | *(пусто)* |
| `EMBEDDING_MODEL_REVISION` | Полный commit SHA или `sha256:` digest модели | *(пусто)* |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | Учётная запись управления web UI | *(не заданы; изменения запрещены)* |
| `ADMIN_USERS` | Несколько операторов: `имя:пароль:разрешения;...` | *(пусто)* |
| `ADMIN_PERMISSIONS` | Разрешения единственного оператора: `create,edit,delete` | все три |
| `ADMIN_SESSION_SECRET` | Подпись web-сессий; без него сессии сбрасываются при рестарте | генерируется при старте |
| `ADMIN_ALLOW_UNAUTHENTICATED` | Небезопасный opt-in для изменяющих web-запросов без входа | `false` |
| `MAX_DESCRIPTION_BYTES` | Максимальный размер описания шаблона | `20000` |
| `MAX_CODE_BYTES` | Максимальный размер кода шаблона | `200000` |
| `MAX_MEMORY_BYTES` | Максимальный размер заметки | `20000` |
| `MAX_REQUEST_BODY_BYTES` | Максимальный размер тела web-запроса | `1000000` |
| `MCP_ENABLE_WRITE_TOOLS` | Регистрировать `add_template` и `plugin_reload`. На `remember` не влияет | `false` |
| `MCP_OPERATOR_TOKEN` | Bearer-токен для `add_template` / `plugin_reload`; нужен вместе с `MCP_ENABLE_WRITE_TOOLS=true` | *(пусто)* |
| `MCP_MAX_CONCURRENT_MUTATIONS` | Одновременные MCP-мутации | `2` |
| `MCP_MUTATION_RATE_PER_MINUTE` | Скорость пополнения лимита мутаций | `30` |
| `MCP_MUTATION_BURST` | Максимальный всплеск мутаций | `10` |
| `MCP_MUTATION_DAILY_QUOTA` | Суточная квота MCP-мутаций (UTC) | `500` |
| `MCP_MAX_MUTATIONS_PER_REQUEST` | Максимум изменяющих вызовов в одном JSON-RPC запросе | `8` |
| `MCP_SESSION_IDLE_TIMEOUT` | Простой Streamable HTTP-сессии до освобождения, секунды | `1800` |
| `MCP_SESSION_MAX_LIFETIME` | Максимальное время жизни сессии, секунды | `28800` |
| `MCP_MAX_SESSIONS` | Максимум одновременных сессий | `200` |
| `MCP_SESSION_CLEANUP_INTERVAL` | Интервал уборки сессий, секунды | `60` |
| `MCP_SESSION_CLEANUP_BATCH` | Сессий за один проход уборки | `50` |
| `INDEX_RECOVERY_INTERVAL` | Период фоновой проверки outbox, секунды | `60` |
| `INDEX_RECOVERY_BACKOFF` | Начальная пауза повторной индексации, секунды | `5` |
| `INDEX_RECOVERY_BACKOFF_CAP` | Максимальная пауза повторной индексации, секунды | `300` |
| `INDEX_RECOVERY_MAX_ATTEMPTS` | Число попыток до состояния stuck | `6` |
| `INDEX_RECOVERY_BATCH` | Маркеров outbox за проход | `100` |
| `PLUGIN_DIR` | Каталог Python-плагинов внутри контейнера | `/app/plugins` |
| `PLUGIN_STRICT_DERIVED_STATE` | Останавливать индексацию при ошибке derived-state hook | `false` |

Старые имена `OPENAI_API_BASE`, `OPENAI_API_KEY` и `OPENAI_MODEL` остаются совместимыми алиасами.

{% hint style="warning" %}
Явно закрепляйте обе модели: `EMBEDDING_MODEL` для API и `LOCAL_EMBEDDING_MODEL` для CPU fallback. Если старый API-индекс построен другим default, переход к модели другой размерности создаёт новое поколение рядом с обслуживающим; старое не смешивается с новым и остаётся до promote. Если `EMBEDDING_API_BASE` задан, а API при старте недоступен, сервер с 27.09.2026 не переходит на локальную модель: стадия `embedding_model` повторяется через 5, 15 и 30 секунд, затем процесс завершается с кодом 70, и контейнер запускается заново, если у него задана политика перезапуска (`--restart unless-stopped`). Индекс, построенный через API, не трогается и после возврата API обслуживается без переиндексации. Ответы HTTP 401/403/404 в журнале названы ошибками конфигурации (`EMBEDDING_API_KEY`, `EMBEDDING_MODEL`, `EMBEDDING_API_BASE`). Чтобы осознанно перейти на локальную модель, уберите `EMBEDDING_API_BASE`. Активная модель, размерность и признак `fallback` видны в `/ready`, блок `embedding`. Одна лишь смена имени при той же размерности автоматическую пересборку не гарантирует — сервер предупреждает и предлагает `RESET_DATABASE=true`.
{% endhint %}

{% hint style="warning" %}
Web UI закрыт для изменений по умолчанию. Не включайте `ADMIN_ALLOW_UNAUTHENTICATED` на опубликованном порту. Для `add_template` и `plugin_reload` нужны одновременно `MCP_ENABLE_WRITE_TOOLS=true` и стойкий `MCP_OPERATOR_TOKEN`; клиент формирует из него bearer-заголовок `Authorization`, а значение не записывается в документацию или журнал. Проектная память (`remember`) под этот гейт не попадает и токена не требует — поэтому порт публикуйте на `127.0.0.1`: заметку запишет любой, кто до него дотянется.
{% endhint %}

Для моделей с пользовательским кодом все три параметра supply chain обязательны: opt-in, allowlist model ID и неизменяемая ревизия. Неполная комбинация отклоняется до загрузки модели.

## Плагины

Свой каталог плагинов можно подключить томом в `/app/plugins`. Текущее состояние показывает `plugin_state`, а `plugin_reload` перечитывает каталог без перезапуска контейнера.

Плагин — **один Python-файл** в каталоге плагинов. Объявлены шесть hooks — `on_startup`, `on_request`, `on_rank`, `on_result` (в рамках вызова) и `on_template`, `on_memory` (формируют векторные коллекции) — и таблица `QUERY_ALIASES` (замены терминов в нормализованном запросе `templatesearch` и `recall`).

```powershell
# Прогнать плагин на фикстурах образа: без данных, коллекций и модели
docker run --rm -v "E:/plugins/mcp_templates/10-aliasy.py:/tmp/my_plugin.py" `
  comol/template-search-mcp:latest python main.py --dry-run /tmp/my_plugin.py
```

{% hint style="warning" %}
`plugin_reload` — изменяющий инструмент, как и `add_template`. По умолчанию оба не регистрируются: их включает `MCP_ENABLE_WRITE_TOOLS`, и вместе с ним обязателен стойкий `MCP_OPERATOR_TOKEN` (иначе сервер не стартует). Токен передаётся в заголовке `Authorization`. Без них каталог перечитывается перезапуском контейнера, а `plugin_state` доступен всегда. `remember` к ним не относится: проектная память пишется без токена при любой конфигурации.
{% endhint %}

Правка `on_template` или `on_memory` делает сохранённые коллекции устаревшими, и следующий старт пересобирает их — отпечаток хранится в `index_meta.json`. Записи веб-интерфейса `/extend` проходят через `on_template` и `on_memory`, но не через `on_request` и `on_result`: те срабатывают только на вызовах MCP-инструментов.

Полный контракт — в образе (`/app/plugin_api.py`, `/app/plugins/AGENTS.md`, `/app/plugins/example.py`). Общие правила и рецепты: [Доработка MCP: система плагинов](../../sistema-pluginov/) и [справочник хуков TemplatesSearchServer](../../sistema-pluginov/spravochnik-hukov.md#templatessearchserver).

## Первый запуск

В образах `latest` и `arm64` штатная локальная модель `intfloat/multilingual-e5-small` доступна без обращения к Hugging Face даже с пустым томом данных. Если задать другую модель или явно указать `EMBEDDING_MODEL_REVISION`, сервер использует выбранный источник.

При первом запуске:
1. Скачивается образ
2. Индексируются встроенные шаблоны
3. Запускается веб-интерфейс

### Мониторинг

```powershell
docker logs -f 1c_templates_mcp
```

## Проверка работы

### MCP endpoint

```powershell
docker ps --filter name=1c_templates_mcp
```

### Liveness и readiness

| Endpoint | Назначение |
|----------|------------|
| `http://localhost:8004/health` | Процесс жив |
| `http://localhost:8004/ready` | Индексы построены и recovery завершён; до готовности возвращает 503 |

```powershell
Invoke-RestMethod http://localhost:8004/ready
```

### Веб-интерфейс

Откройте в браузере: `http://localhost:8004/extend/`. Для записи войдите через `/extend/login` с настроенной учётной записью.

## Обновление после исправления FTS-кодека

Образ с исправленной portable-сборкой zvec использует новую версию FTS-профиля.
При первом запуске после обновления Templates строит новое поколение индекса
шаблонов из исходных данных. Старые FTS-блоки нельзя исправить одной заменой
библиотеки; переиндексация может повторно вызвать embedding-провайдер.

Профиль проектной памяти не меняется: у неё нет FTS-полей, поэтому только это
обновление не требует перестроения памяти. Дождитесь успешного ответа `/ready`.

## Обновление 14.11.2026: код книжных шаблонов

Образ от 14.11.2026 исправляет встроенные шаблоны, у которых кавычки были удвоены, а запятые заменены на точку с запятой. Если каталог данных уже есть, при первом старте сервер правит эти 972 строк в `templates.db` и заново записывает их в индекс: описания те же, но к модели эмбеддингов они уходят ещё раз. Пока запись не закончится, `/ready` отвечает 503. Следующий старт ничего не переписывает. Новая установка с пустым каталогом индексирует уже исправленный набор один раз. Свои шаблоны и заметки не меняются.

## Конфигурация Cursor

```json
{
  "mcpServers": {
    "1c-templates-mcp": {
      "url": "http://localhost:8004/mcp",
      "connection_id": "1c_templates_service_001",
      "headers": {
        "Authorization": "Bearer <MCP_OPERATOR_TOKEN>"
      }
    }
  }
}
```

Блок `headers` нужен только после включения `add_template` / `plugin_reload`; в остальных случаях удалите его — поиск и проектная память (`remember` / `recall`) работают без него.
