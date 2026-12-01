# Шлюз LiteLLM: наборы и поиск инструментов

Единый MCP-шлюз перед семью серверами 1С (без MCP QA, KD20 и СППР) даёт команде одну точку входа с доступом по ключам. Он также сокращает расход контекста на описания инструментов в клиентах, которые загружают каталог целиком (Gemini CLI, Cline, Roo Code).

Шаблон шлюза лежит в каталоге `litellm/` дистрибутива `MCP_Distr` (`config.yaml`, `docker-compose.yml`, `env.example`, `README.md`). Он построен на открытом образе `ghcr.io/berriai/litellm:v1.111.1` и `postgres:16-alpine`. Наборы инструментов и поиск по ключевым словам входят в открытую версию LiteLLM: платный ключ Enterprise и внешний API эмбеддингов не нужны.

{% hint style="info" %}
Файл `litellm/docker-compose.yml` запускает только сам шлюз и PostgreSQL. Семь MCP-серверов 1С он не поднимает — они должны работать отдельно и быть доступны контейнеру шлюза по адресам `MCP_URL_*`.
{% endhint %}

## Подключаемые серверы

Шаблон объединяет семь серверов 1С:

| Алиас в шлюзе | Сервер | Переменная адреса | Порт по умолчанию |
|---|---|---|---|
| `help` | [HelpSearchServer](../servery/help-search-server/README.md) | `MCP_URL_HELP` | 8003 |
| `graph` | [Graph Metadata Search](../servery/graph-metadata-search/README.md) | `MCP_URL_GRAPH` | 8006 |
| `code` | [CodeMetadataSearchServer](../servery/code-metadata-search/README.md) | `MCP_URL_CODE` | 8000 |
| `ssl` | [SSLSearchServer](../servery/ssl-search-server/README.md) | `MCP_URL_SSL` | 8008 |
| `syntax` | [SyntaxCheckServer](../servery/syntax-check-server/README.md) | `MCP_URL_SYNTAX` | 8002 |
| `templates` | [TemplatesSearchServer](../servery/templates-search-server/README.md) | `MCP_URL_TEMPLATES` | 8004 |
| `checker` | [1CCodeChecker](../servery/code-checker/README.md) | `MCP_URL_CHECKER` | 8007 |

[MCP QA](../servery/qa/README.md), [Конвертация данных 2.0 (KD20)](../servery/kd20/README.md) и [СППР](../servery/sppr/README.md) в базовый шаблон не входят.

## Требования к памяти и сети

- **Лимиты памяти.** В `litellm/docker-compose.yml` для обоих контейнеров `mem_limit` равен `memswap_limit` (без дополнительного свопа):
  - `postgres` — `256m` (256 МиБ);
  - `litellm` — `3072m` (3072 МиБ).
- На `1024m` образ `v1.111.1` падает на миграции Prisma с кодом `137` (нехватка памяти), поэтому занижать лимит ниже `3072m` не рекомендуется.
- **Сетевая привязка.** Порт шлюза опубликован только на локальном интерфейсе: `127.0.0.1:${LITELLM_PORT:-4011}:4000` (по умолчанию `127.0.0.1:4011`).

{% hint style="warning" %}
Не меняйте привязку на `0.0.0.0` и не открывайте порт шлюза во внешнюю сеть без TLS, проверки ключей и сетевой фильтрации. Секреты и файл `.env` не храните в репозитории.
{% endhint %}

## Запуск шлюза

### 1. Создайте файл `.env`

В каталоге `MCP_Distr/litellm/` создайте `.env` на основе `env.example`: снимите ведущие `#` и заполните значения.

| Переменная | Обязательна | По умолчанию | Описание |
|---|---|---|---|
| `POSTGRES_PASSWORD` | Да | — | Пароль базы данных PostgreSQL |
| `LITELLM_MASTER_KEY` | Да | — | Главный ключ администратора шлюза (должен начинаться с `sk-`) |
| `POSTGRES_USER` | Нет | `litellm` | Пользователь PostgreSQL |
| `POSTGRES_DB` | Нет | `litellm` | Имя базы данных PostgreSQL |
| `LITELLM_PORT` | Нет | `4011` | Локальный порт шлюза на `127.0.0.1` |
| `COMPOSE_PROJECT_NAME` | Нет | `mcp-1c-litellm` | Имя проекта Docker Compose |
| `MCP_URL_HELP` | Да | — | URL HelpSearchServer, например `http://host.docker.internal:8003/mcp` |
| `MCP_URL_GRAPH` | Да | — | URL Graph Metadata Search, например `http://host.docker.internal:8006/mcp` |
| `MCP_URL_CODE` | Да | — | URL CodeMetadataSearchServer, например `http://host.docker.internal:8000/mcp` |
| `MCP_URL_SSL` | Да | — | URL SSLSearchServer, например `http://host.docker.internal:8008/mcp` |
| `MCP_URL_SYNTAX` | Да | — | URL SyntaxCheckServer, например `http://host.docker.internal:8002/mcp` |
| `MCP_URL_TEMPLATES` | Да | — | URL TemplatesSearchServer, например `http://host.docker.internal:8004/mcp` |
| `MCP_URL_CHECKER` | Да | — | URL 1CCodeChecker, например `http://host.docker.internal:8007/mcp` |

Блок `extra_hosts` в `docker-compose.yml` уже добавляет `host.docker.internal:host-gateway`, поэтому для серверов на той же машине подходят адреса из `env.example`. Если серверы размещены на отдельном хосте или в общей сети Docker, укажите их фактические адреса.

### 2. Запустите сервисы

Из каталога `MCP_Distr/litellm/` выполните:

```powershell
docker compose up -d
```

При первом запуске LiteLLM выполняет миграции Prisma в PostgreSQL — подождите 15–30 секунд и проверьте состояние:

```powershell
docker compose ps
docker compose logs --tail 50 litellm
```

### 3. Проверьте регистрацию серверов

Запросите список подключённых серверов через API управления (подставьте свой `LITELLM_MASTER_KEY`):

```bash
curl -s http://127.0.0.1:4011/v1/mcp/server \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>"
```

В ответе должны вернуться семь серверов: `help`, `graph`, `code`, `ssl`, `syntax`, `templates`, `checker`.

## Наборы инструментов (группы доступа)

В `config.yaml` настроены три группы доступа. Каждая доступна по маршруту `http://<шлюз>/<группа>/mcp` (локально по умолчанию — `http://127.0.0.1:4011/<группа>/mcp`):

| Набор | Группа | Маршрут | Серверы | Методов |
|---|---|---|---|---:|
| Полный | `polnyj` | `/polnyj/mcp` | Help, Graph, Code, SSL, Syntax, Templates, Checker | 106 |
| Анализ | `analiz` | `/analiz/mcp` | Help, Graph, Code, SSL, Templates | 92 |
| Проверка кода | `proverka` | `/proverka/mcp` | Code, Syntax, Checker, Help | 46 |

Через шлюз имена инструментов получают префикс алиаса сервера: например, `help-docsearch`, `code-codesearch`, `syntax-syntaxcheck`.

## Поиск инструментов (`/mcp`)

Для клиентов, которые передают модели полный список схем на старте (Gemini CLI, Cline, Roo Code), выгоднее включить поиск инструментов. На маршруте `/mcp` вместо 106 методов клиент получает четыре инструмента:

- `mcp_tool_search` — поиск нужных инструментов в каталоге по ключевым словам (возвращает до пяти совпадений, `top_k: 5`);
- `mcp_tool_call` — вызов найденного инструмента;
- `agent_search`;
- `skill_search`.

Модель эмбеддингов в `config.yaml` не задана: поиск работает по ключевым словам без внешнего API эмбеддингов.

### Выпуск ключа с поиском

Главный ключ (`LITELLM_MASTER_KEY`) всегда видит полный каталог и режим поиска не включает. Чтобы включить поиск, выпустите виртуальный ключ с параметром `mcp_tool_search_enabled: true`. В `config.yaml` эти параметры уже заданы в `default_key_generate_params`, но их можно передать и явно — например, сузив список `mcp_servers` под роль сотрудника.

**Linux / macOS / Git Bash (`curl`):**

```bash
curl -s -X POST http://127.0.0.1:4011/key/generate \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "key_alias": "mcp-1c-search",
    "object_permission": {
      "mcp_tool_search_enabled": true,
      "mcp_servers": ["help", "graph", "code", "ssl", "syntax", "templates", "checker"]
    }
  }'
```

**Windows (PowerShell):**

```powershell
$headers = @{
    Authorization = "Bearer <LITELLM_MASTER_KEY>"
    "Content-Type" = "application/json"
}
$body = @{
    key_alias = "mcp-1c-search"
    object_permission = @{
        mcp_tool_search_enabled = $true
        mcp_servers = @("help", "graph", "code", "ssl", "syntax", "templates", "checker")
    }
} | ConvertTo-Json -Depth 4

Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4011/key/generate" -Headers $headers -Body $body
```

Сохраните значение поля `key` из ответа — его нужно указать в настройках MCP-клиента.

## Подключение MCP-клиента

При подключении к шлюзу передавайте ключ в заголовке `x-litellm-api-key` с префиксом `Bearer`.

### Режим поиска (`/mcp`, виртуальный ключ)

```json
{
  "mcpServers": {
    "1c-mcp-gateway": {
      "url": "http://127.0.0.1:4011/mcp",
      "headers": {
        "x-litellm-api-key": "Bearer <виртуальный-ключ-с-поиском>"
      }
    }
  }
}
```

### Подключение к набору (группе доступа)

```json
{
  "mcpServers": {
    "1c-mcp-proverka": {
      "url": "http://127.0.0.1:4011/proverka/mcp",
      "headers": {
        "x-litellm-api-key": "Bearer <ключ-шлюза>"
      }
    }
  }
}
```

Для [Google Antigravity](../integraciya/antigravity.md) в `mcp_config.json` вместо `url` используйте поле `serverUrl` с тем же объектом `headers`.

## Расход токенов на каталог инструментов

Замер от 1 декабря 2026 года (кодировка `o200k_base`, семь серверов без MCP QA и KD20, шлюз на `127.0.0.1:4011`):

| Режим | Методов | `tools/list` | Функции |
|---|---:|---:|---:|
| Напрямую, семь серверов | 106 | 61 237 | 48 890 |
| Полный (`polnyj`) | 106 | 61 287 | 49 010 |
| Анализ (`analiz`) | 92 | 45 726 | 43 786 |
| Проверка кода (`proverka`) | 46 | 31 310 | 20 433 |
| Поиск (`/mcp`, ключ с `mcp_tool_search_enabled`) | 4 | 379 | 420 |

Пояснения к замерам:

- Столбец `tools/list` показывает объём компактного JSON ответа MCP `tools/list` целиком (включая `outputSchema`); столбец «Функции» — объявления инструментов, передаваемые модели без `outputSchema`.
- Набор `polnyj` весит на 50 токенов больше прямого подключения из-за префикса алиаса сервера в каждом имени (`help-docsearch` вместо `docsearch`).
- Группы без поиска убирают только неиспользуемые серверы: «Анализ» всё равно занимает 45 726 токенов, потому что внутри остаются Graph и Code. Клиентам без собственной ленивой загрузки лучше выдавать виртуальный ключ с поиском: 379 токенов в `tools/list` вместо 61 237 напрямую.
- Инструкции `initialize` передаются отдельно от `tools/list`: 529 токенов в режимах «Полный», «Анализ» и поиска, 171 токен в «Проверке кода» (у семи серверов напрямую — 522 токена).

## Несколько баз 1С (свой Code и Graph на каждую)

Один шлюз LiteLLM принимает несколько пар [CodeMetadataSearchServer](../servery/code-metadata-search/README.md) и [Graph Metadata Search](../servery/graph-metadata-search/README.md) под разными именами серверов — например, `code_ut`, `graph_ut`, `code_erp`, `graph_erp`. Базовый набор из семи серверов при этом сохраняется.

Как это работает:

- **Имена без конфликтов.** Шлюз добавляет к каждому методу префикс имени сервера — например, `code_ut-codesearch` и `code_erp-codesearch`. Одноимённые инструменты разных баз не сталкиваются.
- **Отдельный маршрут на базу.** Если объединить пару серверов в группу доступа (`access_groups`), одна база открывается по маршруту `/<группа>/mcp` — например, `/ut/mcp` или `/erp/mcp`.
- **Поиск `/mcp` без сброса кэша.** В режиме поиска `/mcp` клиент по-прежнему получает четыре инструмента (`mcp_tool_search`, `mcp_tool_call`, `agent_search`, `skill_search`). Этот список не меняется, когда агент обращается к разным базам, поэтому кэш контекста не сбрасывается.
- **Ранжирование в поиске.** Запрос с именем базы ставит её инструмент первым. В пятёрке `top_k` могут оказаться и соседние базы: описания методов у них одинаковые, различается только префикс имени.

### Настройка в шаблоне `litellm/`

В файлах `litellm/config.yaml`, `litellm/docker-compose.yml` и `litellm/env.example` шаблона `MCP_Distr` есть закомментированный пример для двух дополнительных баз — `ut` и `erp`.

Фрагмент `litellm/config.yaml` для базы УТ (`code_erp` и `graph_erp` с группой `erp` задаются так же):

```yaml
mcp_servers:
  code_ut:
    url: os.environ/MCP_URL_CODE_UT
    transport: http
    auth_type: none
    allow_all_keys: true
    description: Код базы УТ
    access_groups:
      - ut
  graph_ut:
    url: os.environ/MCP_URL_GRAPH_UT
    transport: http
    auth_type: none
    allow_all_keys: true
    description: Граф базы УТ
    access_groups:
      - ut
```

В `litellm/docker-compose.yml` и `litellm/env.example` для этого примера закомментированы переменные адресов:

- `MCP_URL_CODE_UT` (пример: `http://host.docker.internal:8010/mcp`);
- `MCP_URL_GRAPH_UT` (пример: `http://host.docker.internal:8016/mcp`);
- `MCP_URL_CODE_ERP` (пример: `http://host.docker.internal:8040/mcp`; порт `8020` занят MCP QA, `8030` — QA в бандлах);
- `MCP_URL_GRAPH_ERP` (пример: `http://host.docker.internal:8026/mcp`).

Чтобы включить дополнительные базы:

1. Раскомментируйте (или добавьте по образцу) серверы и их группы доступа в `config.yaml`, переменные в `docker-compose.yml` и адреса в `.env`.
2. Для режима поиска `/mcp` добавьте новые имена (`code_ut`, `graph_ut`, `code_erp`, `graph_erp`) в список `mcp_servers` внутри `default_key_generate_params` или в запрос `/key/generate` при выпуске виртуального ключа с `mcp_tool_search_enabled: true`.
3. Примените конфигурацию командой `docker compose up -d`.

Повторяющийся `url` у разных имён серверов LiteLLM `v1.111.1` принимает — отдельный прокси для этого не нужен.

### Расход токенов для нескольких баз

Замер от 1 декабря 2026 года на LiteLLM `v1.111.1` (кодировка `o200k_base`, `tiktoken 0.12.0`):

| Режим | Методов | `tools/list` | Функции |
|---|---:|---:|---:|
| Напрямую, одна база Code+Graph | 81 | 45 928 | 44 324 |
| Напрямую, три такие же копии | 243 | 137 784 | 132 972 |
| Группа `/zup/mcp` | 81 | 46 131 | 44 097 |
| Группа `/ut/mcp` | 81 | 46 050 | 44 016 |
| Группа `/erp/mcp` | 81 | 46 131 | 44 097 |
| Три имени без поиска | 243 | 138 302 | 132 206 |
| Поиск `/mcp` | 4 | 379 | 396 |

Условия проверки и пояснения:

- Второй проиндексированной базы на стенде не было, поэтому три имени (`zup`, `ut`, `erp`) смотрели на одну рабочую базу ZUP (Code на порту 8000, Graph на порту 8006). Повторяющийся `url` шлюз принял.
- Рабочий Graph на стенде работал в профиле `admin` (53 метода; вместе с Code — 81 метод на базу). Поэтому числа выше снимка опубликованных образов от того же дня, где у Graph 48 методов и 26 333 токена `tools/list`, а у Code — 11 599 токенов (вместе 37 932 токена, отсюда прежняя оценка «около 35 тысяч»).
- В столбце «Функции» напрямую учтены объявления с префиксом `mcp__onec_*__` без `outputSchema`. Через шлюз имя уже идёт с префиксом сервера (`code_zup-codesearch`), второй префикс не добавлялся.

## Проверка вызовов через шлюз

На тестовом стенде три вызова через шлюз (`/proverka/mcp`) сверили с прямым обращением к тем же контейнерам:

| Вызов через шлюз | Запрос | Результат сравнения |
|---|---|---|
| `help-docsearch` | «ТаблицаЗначений» | 2 документа, ответ совпал побайтно |
| `code-codesearch` | «Процедура» | Пустая выдача (индекс стенда пустой), ответ совпал побайтно |
| `syntax-syntaxcheck` | Фрагмент с незакрытым `Если` | 4 диагностики, включая `CodeOutOfRegion` и `EmptyCodeBlock`; различались только время выполнения и имя временного файла |

## См. также

- [Вопросы и ответы](../voprosy-i-otvety.md) — зачем нужен Docker и сколько контекста занимают описания MCP
- [Docker Compose](docker-compose.md) — запуск самих MCP-серверов через Compose
- [Порты и эндпоинты](../prilozhenia/porty-i-endpointy.md) — сводная таблица портов и маршрутов
- [Переменные окружения](../prilozhenia/peremennye-okruzheniya.md) — справочник переменных всех компонентов
