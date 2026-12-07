# Установка

{% hint style="warning" %}
Индекс HelpSearchServer хранится поколениями в `/app/index`. Образы до 27.09.2026 хранили его в ChromaDB `/app/chroma_db`; при переходе с них заведите новый каталог данных — см. [Теги и ключи образов](../../kanaly-obrazov.md).
{% endhint %}

## Предварительные требования

1. Docker Engine или Docker Desktop запущен
2. LM Studio запущен с моделью Qwen3-Embedding (рекомендуется; без него используется встроенная CPU-модель — если `EMBEDDING_API_BASE` не задан явно или задан `EMBEDDING_ALLOW_OFFLINE_FALLBACK=true`)
3. Платформа 1С:Предприятие — **опционально**, если нужна справка именно вашей версии

## Создание папки для индекса

```powershell
New-Item -ItemType Directory -Force -Path "E:\bases\mcp_docs"
```

{% hint style="info" %}
Путь `E:\bases\mcp_docs` — это **пример**. Используйте любой удобный путь на вашем компьютере.
{% endhint %}

{% hint style="danger" %}
**КРИТИЧЕСКИ ВАЖНО!** Обязательно монтируйте папку для индекса (`-v "...:/app/index"`). Без этого при каждом пересоздании контейнера индексация будет начинаться заново, что может занять от нескольких часов до суток!
{% endhint %}

## Команды запуска

### С LM Studio (рекомендуется)

```powershell
docker run -d -p 8003:8003 `
  --name 1c_help_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e EMBEDDING_API_BASE=http://host.docker.internal:1234/v1 `
  -e EMBEDDING_API_KEY=lm-studio `
  -e EMBEDDING_MODEL=Qwen3-Embedding-4B `
  -v "E:/bases/mcp_docs:/app/index" `
  -v "E:/bases/mcp_model_cache:/app/model_cache" `
  comol/1c_help_mcp:latest
```

{% hint style="success" %}
Если LM Studio запущен локально на порту 1234 (по умолчанию), параметры `EMBEDDING_API_BASE` и `EMBEDDING_API_KEY` можно не указывать — это значения по умолчанию, сервер подключится сам.
{% endhint %}

### С CPU (без GPU)

```powershell
docker run -d -p 8003:8003 `
  --name 1c_help_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -v "E:/bases/mcp_docs:/app/index" `
  -v "E:/bases/mcp_model_cache:/app/model_cache" `
  comol/1c_help_mcp:latest
```

## Справка своей версии платформы

Вместе с образом поставляется архив русского синтакс-помощника `shcntx_ru.hbk` от платформы 1С **8.5.1.1522**, поэтому сервер работает и без установленной 1С. Явно подключённая через `1C_BIN_PATH` папка `bin` имеет приоритет над встроенным архивом: смонтируйте её и укажите `1C_BIN_PATH`, если нужна справка именно **вашей** версии платформы. Если по пути `1C_BIN_PATH` файла `shcntx_ru.hbk` нет, сервер возьмёт встроенный архив.

### Поиск папки bin

Типичные пути:

* `C:\Program Files\1cv8\8.3.23.1997\bin`
* `C:\Program Files (x86)\1cv8\8.3.23.1997\bin`

```powershell
Test-Path "C:\Program Files\1cv8\8.3.23.1997\bin"
```

### Запуск со своей справкой

```powershell
docker run -d -p 8003:8003 `
  --name 1c_help_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e 1C_BIN_PATH=/1c_docs `
  -e EMBEDDING_API_BASE=http://host.docker.internal:1234/v1 `
  -e EMBEDDING_API_KEY=lm-studio `
  -e EMBEDDING_MODEL=Qwen3-Embedding-4B `
  -v "C:/Program Files/1cv8/8.3.23.1997/bin:/1c_docs" `
  -v "E:/bases/mcp_docs:/app/index" `
  -v "E:/bases/mcp_model_cache:/app/model_cache" `
  comol/1c_help_mcp:latest
```

{% hint style="warning" %}
Замените `8.3.23.1997` на вашу версию платформы! `1C_BIN_PATH` принимает и папку `bin`, и папку с самим `shcntx_ru.hbk`, и путь к файлу архива.
{% endhint %}

## Первый запуск

### Что происходит

1. **Скачивание образа** (\~3,5 ГБ для `latest`, \~120 МБ для `light`)
2. **HTTP-сервер поднимается сразу** — `/health`, `/ready` и `tools/list` отвечают с первой секунды, холодный старт никогда не выглядит как закрытый порт
3. **Загрузка embedding-модели** (в полном образе она уже внутри)
4. **Индексация корпусов** — справка платформы, руководства, спецификации форматов, стандарты (см. таблицу ниже)
5. Новое **поколение индекса** проверяется и начинает обслуживать запросы без перезапуска процесса

Пока индекс строится впервые, `docsearch` и `docinfo` отвечают статусом `indexing` с прогрессом. По MCP такой ответ приходит как ошибка инструмента (`isError: true`): вызов не обслужен, повторите его, когда индекс будет готов. Ничего не разрушается: упавшая сборка уходит в `index/quarantine`, а обслуживать продолжает предыдущее поколение.

### Ожидаемое время индексации

| Режим | Время индексации |
|-------|------------------|
| CPU (e5-small) | 10-20 часов |
| CPU (e5-base) | 15-30 часов |
| GPU (Qwen-4B через LM Studio) | 2-4 часа |

{% hint style="warning" %}
Планируйте первую индексацию заранее — запустите контейнер на ночь или на выходных. После завершения индекс сохранится в томе и повторная индексация не потребуется.
{% endhint %}

### Мониторинг прогресса

```powershell
# Просмотр логов в реальном времени
docker logs -f 1c_help_mcp

# Готовность и состав обслуживающего поколения
Invoke-RestMethod -Uri "http://localhost:8003/ready"
```

`/ready` возвращает `starting`, `indexing`, `ready` или `degraded`. `200` и `ready` он отдаёт, пока запросы обслуживает полное поколение индекса, — с 03.10.2026 в том числе во время пересборки и после её сбоя; что делает пересборка (`indexing` с прогрессом или `degraded` с причиной в `failure`), показывает поле `rebuild`. `503` — когда отвечать нечем (первая сборка ещё идёт или упала) или поколение потеряло документы. `HEALTHCHECK` образа обращается именно к нему, поэтому контейнер, который продолжает отвечать из прежнего поколения, не помечается `unhealthy`.

## Миграция со старого индекса (chroma_db)

Сервер больше не использует ChromaDB: индекс лежит в `/app/index` поколениями. Если у вас том со старым индексом в `chroma_db` (образы до 27.09.2026), перенесите его разовой командой — переиндексация не нужна, векторы переносятся как есть:

```powershell
docker run --rm `
  -v "E:/bases/mcp_docs_old:/app/chroma_db" `
  -v "E:/bases/mcp_docs:/app/index" `
  comol/1c_help_mcp:latest `
  sh -c "pip install chromadb && python3 legacy_migration.py --legacy chroma_db --index index"
```

Старый том читается через копию и остаётся байт-в-байт прежним; удалить его (флагом `--remove-legacy`) можно только после того, как построенное из него поколение стало обслуживающим.

{% hint style="info" %}
Если старого индекса нет — этот шаг не нужен, сервер соберёт индекс с нуля.
{% endhint %}

## Последующие запуски

```powershell
# Остановка
docker stop 1c_help_mcp

# Запуск (индекс сохранён в томе)
docker start 1c_help_mcp
```

`RESET_DATABASE` по умолчанию `false` — индекс при старте не разрушается. Ставьте `true`, только когда индекс нужно построить заново с нуля.

## Обновление справки

Чтобы обновить справку на уже созданном индексе — после выхода образа с новым встроенным `shcntx_ru.hbk` или при переходе на другую папку `bin`, — **пересоздайте контейнер** с прежним томом `/app/index` и `RESET_DATABASE=false`:

* в новом контейнере рабочий каталог `/app/extracted_docs` пуст, поэтому на старте распаковывается актуальный `shcntx_ru.hbk` (из `1C_BIN_PATH`, если он задан, иначе встроенный `8.5.1.1522`);
* сервер сравнивает контрольную сумму распакованных файлов корпуса `1c-syntax-assistant` (пути и размеры) с записанной в активном поколении и при изменении автоматически собирает новое поколение в staging, продолжая отвечать из текущего;
* при той же embedding-модели, профиле нормализации и размерности векторов неизменившиеся фрагменты переиспользуются из обслуживающего поколения — заново кодируются только новые и изменившиеся (в логе появляется строка `Embeddings: … chunk(s) reused from generation '…', … embedded.`);
* если подключён `1C_BIN_PATH` на прежнюю версию платформы, состав корпуса `1c-syntax-assistant` не меняется и переиндексация из-за обновления встроенного архива не запускается.

{% hint style="info" %}
Простой `docker restart` старого контейнера (или сохранённый непустой каталог `/app/extracted_docs`) при `RESET_DATABASE=false` пропускает повторную распаковку `shcntx_ru.hbk`. А `RESET_DATABASE=true` стирает прежний индекс: на время сборки поиск недоступен, а все фрагменты кодируются заново без переиспользования векторов. Поэтому штатный способ обновить справку — пересоздать контейнер, оставив `RESET_DATABASE=false`.
{% endhint %}

```powershell
# При обновлении образа сначала скачайте нужный вариант: :latest, :light или :arm64
docker pull comol/1c_help_mcp:latest

docker stop 1c_help_mcp
docker rm 1c_help_mcp

docker run -d -p 8003:8003 `
  --name 1c_help_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e 1C_BIN_PATH=/1c_docs `
  -v "C:/Program Files/1cv8/8.3.24.1234/bin:/1c_docs" `
  -v "E:/bases/mcp_docs:/app/index" `
  -v "E:/bases/mcp_model_cache:/app/model_cache" `
  comol/1c_help_mcp:latest
```

## Установка в закрытом контуре

Для контура без доступа в интернет существует **offline bundle** — автономная поставка, где колёса Python, embedding-модель, корпус и приложение лежат в одном каталоге с манифестом контрольных сумм и SBOM. Установка и запуск не делают ни одного сетевого обращения, а отсутствующий артефакт называется по имени, а не докачивается.

Bundle разворачивается без Docker:

```bash
python3 offline_bundle.py verify
python3 offline_bundle.py install --prefix /opt/helpsearch
```

Требования к машине (та же ОС, архитектура и версия CPython, что записаны в `manifest.json`) проверяются установщиком: несовпадение отклоняется, а не обходится. Bundle предоставляется по запросу.

## Проверка работы

```powershell
# Статус контейнера
docker ps --filter name=1c_help_mcp

# Живость процесса
Invoke-RestMethod -Uri "http://localhost:8003/health"

# Готовность отвечать на поиск
Invoke-RestMethod -Uri "http://localhost:8003/ready"
```

### Настройка Cursor

1. Откройте `%APPDATA%\Cursor\User\globalStorage\mcp.json`
2. Добавьте конфигурацию сервера
3. Перезапустите Cursor
4. Задайте вопрос о методах 1С

## Устранение проблем

### Контейнер не запускается

```powershell
docker logs 1c_help_mcp
```

Самая частая причина — не задан `LICENSE_KEY`: без него сервер завершает работу.

### `/ready` отвечает `degraded`

Отвечать нечем: первая сборка индекса упала, или обслуживающее поколение потеряло документы. Смотрите журнал: запись о падении содержит шаг, на котором сборка остановилась, и полную трассировку. Если упала пересборка, а прежнее полное поколение продолжает отвечать, `/ready` с 03.10.2026 отвечает `200` и `ready`, а сбой виден в поле `rebuild` (`"state": "degraded"` и `failure`).

В том числе так выглядит незагрузившаяся embedding-модель: неверен `EMBEDDING_API_KEY` или модель, в полном образе нет модели в кэше `HF_HOME`. Если `EMBEDDING_API_BASE` задан, но просто недоступен, сервер с 27.09.2026 не переходит в `degraded`, а ждёт API с повторами (строки `retrying in N s` в журнале). Процесс при этом не завершается; причина — в поле `failure` ответа `/ready` и в журнале на шаге «initializing the embedding model».

### Ошибка подключения к LM Studio

1. Убедитесь, что LM Studio Server запущен
2. Проверьте порт 1234
3. Используйте `host.docker.internal` вместо `localhost`

### Модель скачивается заново при каждом старте

Проверьте, что не задан `RESET_CACHE=true`, и что смонтирован том в `/app/model_cache`.
