# LiteLLM для 1С

«LiteLLM для 1С» — готовый комплект, который ставит MCP-серверы 1С на всю команду. Сотрудники подключаются к одному адресу, у каждого свой ключ и свой набор инструментов. Руководитель видит, кто какими инструментами и моделями пользовался. Через тот же адрес можно раздать доступ к моделям: DeepSeek, GigaChat, YandexGPT, MWS GPT и локальным (Ollama, LM Studio, vLLM).

Комплект собран на открытой версии LiteLLM. Наборы инструментов, поиск по ключевым словам, ключи сотрудников и журнал работают без ключа LiteLLM Enterprise и без внешнего API эмбеддингов.

## Состав комплекта

Комплект лежит в каталоге `litellm/` дистрибутива `MCP_Distr`:

| Файл | Назначение |
|---|---|
| `setup.ps1`, `setup.sh` | Настройка и запуск одной командой: ключи, конфиг, контейнеры, сотрудники, HTTPS |
| `update.ps1`, `update.sh` | Обновление с резервной копией базы |
| `config.template.yaml` | Шаблон настроек шлюза. Из него `setup` собирает `config.yaml` |
| `docker-compose.yml` | Контейнеры `postgres`, `litellm` и (в профиле `tls`) `caddy` |
| `env.example` | Список переменных без значений |
| `employees.example.csv` | Пример списка сотрудников |
| `mcp_audit_callback.py` | Запись вызовов MCP в журнал (без аргументов и результатов) |
| `tools/team_report.py` | Отчёт руководителю |
| `compose.gigachat-ca.yml` | Подключение корневого сертификата для GigaChat |
| `caddy/`, `rules/` | Настройки HTTPS и каталог пакета правил для профиля `tls` |

Образы закреплены по digest, у всех есть варианты `linux/amd64` и `linux/arm64`:

| Контейнер | Образ |
|---|---|
| `litellm` | `ghcr.io/berriai/litellm:v1.111.1@sha256:83ead050a8e93842f3468a6cad3c43a0abb267915cdc84a0db8354cfd42dfd7c` |
| `postgres` | `postgres:16-alpine@sha256:a0aa83bb6b608d6d3471e79745b6be0fd25f09d1ae6a2ad87bb4b0074816ffbf` |
| `caddy` (только профиль `tls`) | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` |

{% hint style="info" %}
Шлюз не запускает сами MCP-серверы. Их ставят и запускают по обычной [инструкции](../trebovaniya/README.md), а шлюз подключается к уже работающим серверам.
{% endhint %}

## Подключаемые серверы

| Имя в шлюзе | Сервер | Ключ лицензии в `config.env` | Переменная адреса | Порт по умолчанию |
|---|---|---|---|---|
| `help` | [HelpSearchServer](../servery/help-search-server/README.md) | `LICENSE_KEY_HELP` | `MCP_URL_HELP` | 8003 |
| `graph` | [Graph Metadata Search](../servery/graph-metadata-search/README.md) | `LICENSE_KEY_GRAPH` | `MCP_URL_GRAPH` | 8006 |
| `code` | [CodeMetadataSearchServer](../servery/code-metadata-search/README.md) | `LICENSE_KEY_CODEMETADATA` | `MCP_URL_CODE` | 8000 |
| `ssl` | [SSLSearchServer](../servery/ssl-search-server/README.md) | `LICENSE_KEY_SSL` | `MCP_URL_SSL` | 8008 |
| `syntax` | [SyntaxCheckServer](../servery/syntax-check-server/README.md) | `LICENSE_KEY_SYNTAX` | `MCP_URL_SYNTAX` | 8002 |
| `templates` | [TemplatesSearchServer](../servery/templates-search-server/README.md) | `LICENSE_KEY_TEMPLATES` | `MCP_URL_TEMPLATES` | 8004 |

[1CCodeChecker](../servery/code-checker/README.md) в комплект не входит: он работает с личным токеном 1С:Напарника, и общий доступ к нему через шлюз не выдаётся. [MCP QA](../servery/qa/README.md), [Конвертация данных 2.0 (KD20)](../servery/kd20/README.md) и [СППР](../servery/sppr/README.md) тоже не входят.

## Требования

- Docker с Compose v2: Docker Desktop на Windows и macOS, Docker Engine на Linux.
- Для `setup.ps1` и `update.ps1` — Windows PowerShell 5.1 или PowerShell 7. Для `setup.sh` и `update.sh` — bash 3.2 и новее (Git Bash, WSL, Linux, macOS).
- Для отчёта руководителю — Python 3 (только стандартная библиотека).
- Работающие MCP-серверы из таблицы выше и их ключи `LICENSE_KEY_*` в `MCP_Distr/config.env`.
- Память. У каждого контейнера `mem_limit` равен `memswap_limit`, своп сверху не добавляется:

| Контейнер | Лимит | Переменная |
|---|---|---|
| `litellm` | `2048m` | `LITELLM_MEM_LIMIT` |
| `postgres` | `256m` | — |
| `caddy` (профиль `tls`) | `128m` | `CADDY_MEM_LIMIT` |

Пик памяти LiteLLM приходится на первый запуск, когда идут миграции базы: около 1,1 ГиБ. Опускать `LITELLM_MEM_LIMIT` ниже `2048m` не стоит.

## Быстрый старт одной командой

Откройте каталог `MCP_Distr/litellm` и запустите настройку.

**Windows (PowerShell):**

```powershell
.\setup.ps1
```

Если запуск скриптов запрещён политикой, используйте `powershell -ExecutionPolicy Bypass -File .\setup.ps1`.

**Linux, macOS, Git Bash, WSL:**

```bash
./setup.sh
```

Что делает скрипт:

1. **Находит активные серверы.** Сервер считается активным, если его ключ `LICENSE_KEY_*` задан в `../config.env` и сервер отвечает на `POST /mcp` (`initialize`). Значения ключей скрипт не выводит и не сохраняет.
2. **Создаёт `.env`**, если его ещё нет: случайные `LITELLM_MASTER_KEY`, `LITELLM_SALT_KEY` и `POSTGRES_PASSWORD`. Права на файл — только у текущего пользователя. Существующий `.env` не перезаписывается.
3. **Собирает `config.yaml`** из `config.template.yaml`: только активные серверы и подключённые модели.
4. **Запускает контейнеры** (`docker compose up -d --wait`) и ждёт ответа `GET /health/liveliness`.
5. **Выводит** список подключённых серверов и моделей и адрес шлюза. Ключи в вывод не попадают.

По умолчанию шлюз доступен по адресу `http://127.0.0.1:4011` (порт задаёт `LITELLM_PORT`).

Повторный запуск безопасен: ключи в `.env` не меняются, конфиг пересобирается заново. Запускайте `setup` снова после любых изменений в `.env`, списке сотрудников или наборе серверов.

Не создавайте `.env` вручную до первого запуска: `setup` создаёт файл целиком, а в уже существующий ключи не дописывает.

### Порядок для команды

Адрес шлюза записывается в конфиги сотрудников при выпуске ключей. Поэтому сначала настройте адрес, потом добавляйте людей:

1. Запустите `setup` без параметров — он создаст `.env` и поднимет шлюз.
2. Впишите в `.env` имя сервера, по которому сотрудники будут подключаться: `CADDY_SITE_ADDRESS=ai-gw.example.local`. Здесь же задайте модели, если они нужны.
3. Запустите `.\setup.ps1 -Tls -Employees employees.csv` (`./setup.sh --tls --employees employees.csv`).

{% hint style="warning" %}
Не правьте `config.yaml` руками: `setup` перезаписывает его при каждом запуске. Свои изменения вносите в `config.template.yaml`.
{% endhint %}

### Параметры `setup`

| PowerShell | bash | Что делает |
|---|---|---|
| `-Servers help,ssl,syntax` | `--servers help,ssl,syntax` | Явный список серверов вместо автоопределения. Допустимы `help`, `graph`, `code`, `ssl`, `syntax`, `templates` |
| `-ConfigEnv <путь>` | `--config-env <путь>` | Путь к `config.env` поставки MCP. По умолчанию `../config.env` |
| `-Employees employees.csv` | `--employees employees.csv` | Выпустить ключи сотрудникам и подготовить их конфиги |
| `-Rotate ivanov,petrov` | `--rotate ivanov,petrov` | Перевыпустить ключи этих сотрудников. Только вместе с `-Employees` |
| `-GatewayUrl <адрес>` | `--gateway-url <адрес>` | Адрес шлюза для конфигов сотрудников |
| `-Tls` | `--tls` | Включить профиль `tls`: HTTPS и раздачу пакета правил |
| `-RulesSource <путь>` | `--rules-source <путь>` | Каталог `ai_rules_1c` или готовый `.zip` для раздачи |
| `-RulesVersion <версия>` | `--rules-version <версия>` | Версия пакета правил |

Если серверы работают не на этой машине или не на штатных портах, задайте их адреса в `.env` (`MCP_URL_HELP=http://<узел>:8003/mcp` и так далее). По умолчанию шлюз ищет серверы на `host.docker.internal` с портами из таблицы выше.

Проверить, какие серверы подключены, можно запросом с главным ключом из `.env`:

```bash
curl -s http://127.0.0.1:4011/v1/mcp/server -H "Authorization: Bearer <LITELLM_MASTER_KEY>"
```

## Сотрудники и ключи

Главный ключ (`LITELLM_MASTER_KEY`) остаётся у администратора. Сотрудникам выдаются личные ключи с профилем.

### 1. Заполните список

Скопируйте `employees.example.csv` в `employees.csv` и впишите сотрудников:

```csv
alias,profile,budget_usd
ivanov,poisk,
petrov,analiz,25
sidorov,proverka,10
smirnova,polnyj,
```

- `alias` — имя ключа: латиница, цифры, `.`, `_`, `-`, до 64 символов. Повторы без учёта регистра не допускаются.
- `profile` — профиль доступа (таблица ниже).
- `budget_usd` — лимит расходов на модели в долларах. Пусто — без лимита.

| Профиль | Адрес | Что видит сотрудник |
|---|---|---|
| `poisk` | `/mcp` | Четыре инструмента поиска: `mcp_tool_search`, `mcp_tool_call`, `agent_search`, `skill_search`. Через них доступны все активные серверы |
| `polnyj` | `/polnyj/mcp` | Все инструменты активных серверов |
| `analiz` | `/analiz/mcp` | Help, Graph, Code, SSL, Templates |
| `proverka` | `/proverka/mcp` | Help, Code, Syntax |

Профиль `poisk` подходит большинству: клиент получает 4 инструмента вместо всего каталога и сам находит нужный (подробнее — в разделе [Поиск инструментов](#поиск-инструментов-mcp)). Ограничение по серверам действует на стороне шлюза: ключ с профилем `proverka` не вызовет инструмент Graph даже по другому адресу.

`employees.csv` содержит список людей — не кладите его в git (в `.gitignore` комплекта он уже исключён).

### 2. Выпустите ключи

```powershell
.\setup.ps1 -Employees employees.csv
```

```bash
./setup.sh --employees employees.csv
```

Скрипт выпускает ключ каждому новому сотруднику и выводит таблицу `alias — profile — создан / уже был / перевыпущен`. Самих ключей в выводе нет.

- Сотрудникам, у которых ключ уже есть, новый не выпускается, их папки не перезаписываются. Чтобы добавить человека, допишите строку и запустите команду ещё раз.
- Перевыпуск — только явно: `-Rotate petrov` (`--rotate petrov`). Старый ключ сразу перестаёт работать, конфиги в папке сотрудника обновляются.
- Если у профиля нет ни одного активного сервера (например, `proverka` при выключенных Help, Code и Syntax), скрипт остановится с ошибкой до запуска контейнеров.

{% hint style="warning" %}
Строка, удалённая из `employees.csv`, ключ не отзывает. Отключите ключ уволившегося сотрудника в интерфейсе администратора (`http://127.0.0.1:4011/ui`, раздел Virtual Keys) или запросом `POST /key/delete` с главным ключом.
{% endhint %}

## Готовые конфиги клиентов

Для каждого сотрудника `setup` создаёт папку `clients/<alias>/`. Права на неё есть только у пользователя, который запускал скрипт. Ключ записан только в эти файлы.

| Файл | Клиент | Куда положить |
|---|---|---|
| `cursor-mcp.json` | Cursor | `.cursor/mcp.json` в корне проекта или `%USERPROFILE%\.cursor\mcp.json` |
| `claude-code.mcp.json` | Claude Code | `.mcp.json` в корне проекта |
| `dsh.mcp.json` | DSH | `.mcp.json` в корне проекта или запись в `onec-user-mcp.json` в папке настроек DSH |
| `codex-config.toml` | Codex CLI | Фрагмент для `.codex/config.toml` проекта или `~/.codex/config.toml` |
| `antigravity-mcp_config.json` | Google Antigravity | `.agents/mcp_config.json` проекта или `%USERPROFILE%\.gemini\config\mcp_config.json` |
| `README.txt` | — | Памятка сотруднику: куда класть файлы. Ключа в ней нет |

Передайте сотруднику его папку защищённым способом, не через общий чат.

{% hint style="warning" %}
По умолчанию в конфиги пишется адрес `http://127.0.0.1:<LITELLM_PORT>` — он работает только на машине со шлюзом. Чтобы сотрудники подключались со своих ПК, включите [профиль `tls`](#https-и-раздача-правил-профиль-tls) (адрес станет `https://<CADDY_SITE_ADDRESS>`) или передайте адрес корпоративного обратного прокси: `-GatewayUrl https://ai-gw.example.local`. Конфиги уже выданных сотрудников при смене адреса не пересоздаются — перевыпустите их ключи через `-Rotate`.
{% endhint %}

### Ручное подключение клиента

Если клиента нет в списке, подключите его по образцу. Ключ передаётся в заголовке `x-litellm-api-key` с префиксом `Bearer`:

```json
{
  "mcpServers": {
    "1c-mcp-gateway": {
      "url": "http://127.0.0.1:4011/mcp",
      "headers": {
        "x-litellm-api-key": "Bearer <ключ-сотрудника>"
      }
    }
  }
}
```

Для профилей без поиска адрес меняется на `/polnyj/mcp`, `/analiz/mcp` или `/proverka/mcp`. В [Google Antigravity](../integraciya/antigravity.md) вместо поля `url` используется `serverUrl` с тем же блоком `headers`.

## Наборы инструментов и поиск

### Наборы (группы доступа)

Каждый набор открывается по своему адресу `http://<шлюз>/<группа>/mcp`:

| Набор | Группа | Адрес | Серверы |
|---|---|---|---|
| Полный | `polnyj` | `/polnyj/mcp` | Help, Graph, Code, SSL, Syntax, Templates |
| Анализ | `analiz` | `/analiz/mcp` | Help, Graph, Code, SSL, Templates |
| Проверка кода | `proverka` | `/proverka/mcp` | Help, Code, Syntax |

В набор попадают только активные серверы. Через шлюз имена инструментов получают префикс сервера: `help-docsearch`, `code-codesearch`, `syntax-syntaxcheck`.

### Поиск инструментов (/mcp)

Клиенты вроде Gemini CLI, Cline и Roo Code передают модели весь каталог инструментов сразу. Для них выгоднее режим поиска: на адресе `/mcp` клиент получает четыре инструмента:

- `mcp_tool_search` — поиск инструментов по ключевым словам (до пяти совпадений, `top_k: 5`);
- `mcp_tool_call` — вызов найденного инструмента;
- `agent_search`;
- `skill_search`.

Поиск работает по ключевым словам, модель эмбеддингов не нужна. Главный ключ поиск не включает и всегда видит полный каталог: поиск работает только с ключом, у которого задан `mcp_tool_search_enabled` (так выпускаются ключи профиля `poisk`).

### Выпуск ключа вручную

`setup -Employees` покрывает обычные случаи. Вручную ключ выпускают для особых наборов — например, для [нескольких баз 1С](#несколько-баз-1с-свой-code-и-graph-на-каждую):

```bash
curl -s -X POST http://127.0.0.1:4011/key/generate \
  -H "Authorization: Bearer <LITELLM_MASTER_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "key_alias": "mcp-1c-search",
    "object_permission": {
      "mcp_tool_search_enabled": true,
      "mcp_servers": ["help", "graph", "code", "ssl", "syntax", "templates"]
    }
  }'
```

В PowerShell тот же запрос:

```powershell
$headers = @{ Authorization = "Bearer <LITELLM_MASTER_KEY>"; "Content-Type" = "application/json" }
$body = @{
    key_alias = "mcp-1c-search"
    object_permission = @{
        mcp_tool_search_enabled = $true
        mcp_servers = @("help", "graph", "code", "ssl", "syntax", "templates")
    }
} | ConvertTo-Json -Depth 4
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4011/key/generate" -Headers $headers -Body $body
```

Ключ вернётся в поле `key` ответа.

## Модели

По умолчанию шлюз работает только с MCP: список моделей пуст. Чтобы подключить модель, впишите её переменные в `.env` и снова запустите `setup`. Пресет включается, только если задана его обязательная переменная.

| Модель (`model` в запросе) | Провайдер в LiteLLM | Обязательные переменные | Необязательные (значение по умолчанию) |
|---|---|---|---|
| `deepseek-chat` (или значение `DEEPSEEK_MODEL`) | `deepseek/` | `DEEPSEEK_API_KEY` | `DEEPSEEK_MODEL` (`deepseek-chat`), `DEEPSEEK_API_BASE` |
| `gigachat` | `gigachat/` | `GIGACHAT_CREDENTIALS` | `GIGACHAT_MODEL` (`GigaChat-2-Max`), `GIGACHAT_SCOPE` (`GIGACHAT_API_PERS`), `GIGACHAT_CA_CERT` |
| `yandexgpt` | `openai/` | `YANDEX_API_KEY` и `YANDEX_FOLDER_ID` | `YANDEX_MODEL` (`yandexgpt/latest`), `YANDEX_API_BASE` (`https://ai.api.cloud.yandex.net/v1`) |
| `mws-gpt` | `openai/` | `MWS_API_KEY` | `MWS_MODEL` (`gpt-oss-120b`), `MWS_API_BASE` (`https://api.gpt.mws.ru/v1`) |
| `ollama` | `ollama_chat/` | `OLLAMA_BASE_URL` | `OLLAMA_MODEL` (`qwen2.5-coder:14b`), `OLLAMA_API_KEY` |
| `lmstudio` | `openai/` | `LMSTUDIO_BASE_URL` | `LMSTUDIO_MODEL` (`local-model`), `LMSTUDIO_API_KEY` |
| `vllm` | `hosted_vllm/` | `VLLM_BASE_URL` | `VLLM_MODEL` (`vllm-model`), `VLLM_API_KEY` |

Пример `.env` для DeepSeek и локальной Ollama:

```
DEEPSEEK_API_KEY=<ключ DeepSeek>
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=qwen2.5-coder:14b
```

Замечания по провайдерам:

- **GigaChat.** `GIGACHAT_CREDENTIALS` — строка авторизации из личного кабинета (base64 от `client_id:client_secret`). Для проверки сертификата GigaChat нужен корневой сертификат Russian Trusted Root CA. Скачайте его сами и укажите путь к PEM-файлу на хосте в `GIGACHAT_CA_CERT`. `setup` подключит его в контейнер только на чтение (через `compose.gigachat-ca.yml`). В комплект сертификат не входит.
- **YandexGPT** включается, только когда заданы обе переменные. Если задан один ключ без каталога, `setup` предупредит и пропустит модель.
- **MWS GPT.** Если у вас адрес проекта вида `https://gpt.mwsapis.ru/projects/<проект>/openai/v1`, укажите его в `MWS_API_BASE`.
- **Локальные модели** (Ollama, LM Studio, vLLM) на той же машине доступны контейнеру по адресу `host.docker.internal`.
- OpenRouter в пресеты не входит: из России он недоступен.

Сотрудники обращаются к моделям через OpenAI-совместимый API шлюза: базовый адрес `http://<шлюз>/v1`, ключ — личный ключ сотрудника. Список доступных моделей: `GET /v1/models`. Расходы на модели считаются по ключу и ограничиваются его `budget_usd`.

## Отчёт руководителю

Скрипт `tools/team_report.py` показывает, кто из сотрудников какими инструментами MCP и моделями пользовался и сколько это стоило. Запускайте его из каталога `litellm`:

```bash
python tools/team_report.py --from 2026-12-01 --to 2026-12-07 --format md --output report.md
```

| Параметр | Что задаёт |
|---|---|
| `--from`, `--to` | Период: `ГГГГ-ММ-ДД` или `ГГГГ-ММ-ДД ЧЧ:ММ:СС`. По умолчанию — сегодняшний день. Конец периода включается |
| `--format md\|csv` | Формат отчёта. По умолчанию `md` |
| `--output <файл>` | Сохранить отчёт в файл (UTF-8) вместо вывода в консоль |
| `--utc` | Считать даты в UTC, а не в местном времени |
| `--env-file <путь>` | Другой файл `.env`. По умолчанию `.env` шлюза |
| `--gateway-url <адрес>` | Другой адрес API шлюза. По умолчанию `http://127.0.0.1:<LITELLM_PORT>` |
| `--no-postgres` | Не читать журнал MCP из базы, брать данные только из журнала LiteLLM |

В отчёте три раздела:

1. **По сотрудникам** (`key_alias`): вызовы MCP по инструментам, ошибки, последняя активность.
2. **По моделям**: запросы, ошибки, токены, стоимость.
3. **Итого** за период.

Откуда берутся данные. Вызовы MCP пишет в таблицу `mcp_tool_audit_log` модуль `mcp_audit_callback.py`: время, `key_alias`, имя инструмента, статус и длительность. Аргументы, результаты и ключи в журнал не попадают. Журнал видит оба режима: поиск (`mcp_tool_call`) и прямые вызовы через наборы. Данные по моделям приходят из журнала расходов LiteLLM (`/spend/logs/v2`). Главный ключ скрипт берёт из `.env` и не выводит.

{% hint style="info" %}
Журнал MCP скрипт читает из контейнера `postgres` через `docker compose`, поэтому запускайте его на машине со шлюзом. С ключом `--no-postgres` (или если Docker недоступен) в отчёт попадут только прямые вызовы через наборы: вызовы в режиме поиска журнал LiteLLM не записывает.
{% endhint %}

## Безопасность

Что включено в комплект по умолчанию и что нужно сделать администратору.

### Порт и сеть

Порт шлюза опубликован только на `127.0.0.1` (`127.0.0.1:${LITELLM_PORT:-4011}:4000`). Порт PostgreSQL наружу не публикуется. Чтобы сотрудники подключались по сети, используйте HTTPS: [профиль `tls`](#https-и-раздача-правил-профиль-tls) или свой корпоративный обратный прокси. Не меняйте привязку порта шлюза на `0.0.0.0`: ключи сотрудников пойдут по сети открытым текстом.

### Ключи и файл `.env`

- `setup` сам генерирует `LITELLM_MASTER_KEY`, `LITELLM_SALT_KEY` и `POSTGRES_PASSWORD`. Права на `.env` есть только у текущего пользователя.
- Главный ключ сотрудникам не выдаётся, у каждого свой ключ с профилем.
- Не кладите `.env`, `employees.csv` и папку `clients/` в git — в `.gitignore` комплекта они уже исключены.
- Храните копию `.env` в надёжном месте отдельно от сервера: в нём главный ключ и ключ шифрования базы.

{% hint style="danger" %}
Никогда не меняйте `LITELLM_SALT_KEY` после первого запуска. Этим ключом зашифрованы учётные данные в базе: после смены сохранённые ключи провайдеров не расшифруются.
{% endhint %}

### Белый список маршрутов

В `config.template.yaml` задан `allowed_routes`: точные пути без `*`, всё остальное шлюз отклоняет с кодом 403. Открыты MCP (`/mcp`, наборы), управление ключами, журнал, OpenAI-совместимые `/v1/chat/completions` и `/v1/models`, проверки здоровья и API-вызовы интерфейса `/ui` для входа и разделов Virtual Keys, MCP Servers, Logs и Models. Другие разделы интерфейса могут отвечать ошибкой 403. Закрыты, в частности, `/v1/files`, `/v1/batches`, `/v1/audio/transcriptions`, `/v1/realtime` и проброс запросов к провайдерам (`enable_openai_websocket_passthrough: false`). Размер запроса ограничен 160 МБ (`max_request_size_mb`).

Если добавляете свою группу доступа (например, для [нескольких баз](#несколько-баз-1с-свой-code-и-graph-на-каждую)), впишите в `allowed_routes` её внутренний путь `/mcp/<группа>`. Клиент при этом обращается по адресу `/<группа>/mcp`.

### Что попадает в журнал

- Тексты запросов и ответов моделей не сохраняются (`turn_off_message_logging: true`, `store_prompts_in_spend_logs: false`).
- Журнал MCP для отчёта руководителю хранит только время, ключ, инструмент, статус и длительность.

{% hint style="warning" %}
Известное ограничение LiteLLM v1.111.1. В прямом режиме — через наборы `/polnyj/mcp`, `/analiz/mcp`, `/proverka/mcp` — LiteLLM записывает аргументы вызова (текст запроса, код BSL на проверку) в свою таблицу `LiteLLM_SpendLogs`. Их видно в карточке вызова в разделе Logs интерфейса `/ui`. Результаты вызовов не сохраняются. В режиме поиска (`/mcp`, профиль `poisk`) аргументы туда не попадают. Если код не должен оставаться в журнале, выдавайте профиль `poisk` и ограничьте доступ к главному ключу и базе.
{% endhint %}

### Обход шлюза через порты MCP

У MCP-серверов нет своей проверки ключей, а их порты (8000–8008) опубликованы на хосте. Кто может открыть эти порты по сети, работает с MCP мимо шлюза: без ключа, профиля и журнала. На сервере команды закройте порты MCP-серверов от сети сотрудников брандмауэром или публикуйте их только на `127.0.0.1`. Оставьте снаружи только адрес шлюза.

### Если ключ утёк

- Ключ сотрудника перевыпустите: `.\setup.ps1 -Employees employees.csv -Rotate <alias>`. Старый ключ перестаёт работать сразу.
- Ключ провайдера модели замените в кабинете провайдера, впишите новый в `.env` и запустите `setup`.

## HTTPS и раздача правил (профиль tls)

Профиль `tls` — опция. Он добавляет контейнер Caddy, который:

- принимает подключения сотрудников по HTTPS и передаёт их шлюзу (потоковые ответы MCP и моделей проходят без буферизации);
- раздаёт закреплённый пакет правил ai_rules_1c по адресу `/rules/manifest.json` — для закрытого контура без доступа к GitHub.

Без профиля состав комплекта не меняется: работают только `postgres` и `litellm` на `127.0.0.1`.

### Включение

```powershell
.\setup.ps1 -Tls -Employees employees.csv
```

```bash
./setup.sh --tls --employees employees.csv
```

Вместо ключа `-Tls` можно задать в `.env` строку `COMPOSE_PROFILES=tls`: тогда профиль включается при каждом запуске `setup` и `update`.

Основные настройки в `.env`:

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `CADDY_SITE_ADDRESS` | `localhost` | Имя или IP, по которому сотрудники обращаются к шлюзу. Должно совпадать с сертификатом |
| `CADDY_TLS_MODE` | `internal` | `internal` — сертификат выпускает внутренний центр сертификации Caddy; `cert` — сертификат компании |
| `CADDY_BIND_ADDRESS` | `0.0.0.0` | На каком интерфейсе хоста открыть HTTPS-порт |
| `CADDY_HTTPS_PORT` | `443` | HTTPS-порт на хосте |

Открывается только HTTPS-порт. Порт 80 не публикуется, поэтому ключи не уходят по открытому HTTP, а Caddy не обращается во внешние центры сертификации. Конфиги сотрудников при включённом профиле получают адрес `https://<CADDY_SITE_ADDRESS>` (с портом, если он не 443). Белый список маршрутов действует и за Caddy. По умолчанию HTTPS-порт открыт на всех интерфейсах: ограничьте доступ к нему сетью сотрудников с помощью брандмауэра.

### Сертификат: внутренний центр Caddy

В режиме `internal` Caddy сам выпускает и продлевает сертификат для `CADDY_SITE_ADDRESS`. Выгрузите корневой сертификат и установите его на ПК сотрудников в «Доверенные корневые центры сертификации»:

```bash
docker compose --profile tls cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root-ca.crt
```

Проверка с ПК сотрудника:

```powershell
curl.exe --cacert caddy-root-ca.crt --ssl-no-revoke https://<CADDY_SITE_ADDRESS>/health/liveliness
```

Ключ `--ssl-no-revoke` нужен встроенному `curl.exe` Windows: у внутреннего центра Caddy нет списков отзыва, и без ключа проверка завершается ошибкой.

### Сертификат компании

Задайте `CADDY_TLS_MODE=cert` и положите в каталог `caddy/certs/` цепочку сертификатов в PEM (`tls.crt`) и закрытый ключ (`tls.key`). Другой каталог и имена файлов задаются переменными `CADDY_CERTS_DIR`, `CADDY_TLS_CERT_NAME` и `CADDY_TLS_KEY_NAME`. Если файлов нет, `setup` остановится с ошибкой до запуска контейнеров. Сертификаты и ключи в git не попадают.

### Раздача пакета правил

На сервере передайте `setup` каталог ai_rules_1c (с `install.ps1`) или готовый архив:

```powershell
.\setup.ps1 -Tls -RulesSource C:\path\to\ai_rules_1c -RulesVersion 1.0.0
```

Скрипт соберёт архив `ai_rules_1c-<версия>.zip` в каталоге `rules/` (без `.git` и `.dev.env`), посчитает SHA-256 и запишет `manifest.json`. Если версия не указана, берётся `AI_RULES_VERSION` из `.env`, затем метка git каталога, затем текущая дата. Каталог раздачи задаёт `RULES_DIR` (по умолчанию `./rules`).

Caddy отдаёт по адресу `/rules/` только манифест и архив и только на запросы `GET` и `HEAD`. Список файлов каталога не показывается, служебные файлы закрыты.

Установка правил на ПК сотрудника (PowerShell; при внутреннем центре Caddy корневой сертификат уже должен быть установлен):

```powershell
$gw = "https://<адрес-шлюза>"
$m = Invoke-RestMethod "$gw/rules/manifest.json"
$zip = Join-Path $env:TEMP $m.archive
$dir = Join-Path $env:TEMP ("ai-rules-" + $m.version)
Invoke-WebRequest ($gw + $m.archive_url) -OutFile $zip
if ((Get-FileHash $zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $m.sha256) { throw "SHA-256 mismatch" }
if (Test-Path $dir) { Remove-Item -Recurse -Force $dir }
Expand-Archive $zip -DestinationPath $dir -Force
$src = if (Test-Path (Join-Path $dir $m.installer)) { $dir } else { (Get-ChildItem $dir -Directory | Select-Object -First 1).FullName }
& (Join-Path $src $m.installer) init -ProjectRoot "<путь-к-проекту-1С>" -Source $src
```

Та же инструкция лежит в `rules/README.txt` комплекта и в `README.txt` папки каждого сотрудника.

## Обновление и резервная копия

Обновление запускается одной командой из каталога `litellm`:

```powershell
.\update.ps1
```

```bash
./update.sh
```

Скрипт по шагам:

1. Проверяет `docker-compose.yml` и `.env` (`docker compose config -q`).
2. Делает резервную копию базы: `pg_dump` в `backup/litellm-<дата>.sql`.
3. Загружает образы (`docker compose pull`).
4. Перезапускает контейнеры и ждёт их готовности (`docker compose up -d --wait`).
5. Проверяет `GET /health/liveliness`.

Профиль `tls` и сертификат GigaChat при обновлении сохраняются. Если шаг не удался, скрипт выводит порядок отката и завершается с ненулевым кодом.

Образы закреплены по digest, поэтому новая версия LiteLLM приходит только с новой версией комплекта. Порядок обновления комплекта:

1. Замените файлы комплекта новыми. Сохраните `.env`, `employees.csv`, папки `clients/`, `backup/`, `rules/` и `caddy/certs/`.
2. Запустите `update` — он сделает резервную копию и обновит образы.
3. Запустите `setup` с прежними параметрами, чтобы пересобрать `config.yaml` из нового шаблона.

Ключи сотрудников хранятся в томе PostgreSQL и переживают перезапуск и обновление. Не запускайте `docker compose down -v`: ключ `-v` удаляет тома вместе с ключами.

### Восстановление из резервной копии

```powershell
docker compose stop litellm
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U litellm -d litellm -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
cmd /c "docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U litellm -d litellm < backup\litellm-<дата>.sql"
docker compose up -d --wait
```

В bash вместо третьей строки: `docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U litellm -d litellm < backup/litellm-<дата>.sql`. Если вы меняли `POSTGRES_USER` или `POSTGRES_DB`, подставьте свои значения. Учётные данные, зашифрованные в копии, расшифровываются только тем `LITELLM_SALT_KEY`, с которым она сделана.

## Границы: подписочные клиенты

Шлюз видит и контролирует только тот трафик, который через него идёт.

- **Вызовы MCP** идут через шлюз у любого клиента. Они ограничиваются профилем ключа и попадают в отчёт руководителю.
- **Запросы к моделям** идут через шлюз, только если клиент настроен на OpenAI-совместимый адрес шлюза (`/v1`) с ключом сотрудника. Клиенты, которые работают по подписке своего производителя (Claude Code по подписке Claude, Cursor со встроенными моделями, Codex по подписке ChatGPT), отправляют запросы к моделям напрямую. Шлюз их не видит: на них не действуют `budget_usd` и пресеты моделей, они не попадают в раздел отчёта «По моделям».
- **Файлы, которые агент читает с диска сам**, через шлюз не проходят.
- **Правила и навыки** — это файлы в проекте сотрудника. Шлюз не может включить правило в клиенте, он может только раздать пакет (профиль `tls`).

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

- Замер сделан, когда в шаблон ещё входил 1CCodeChecker. В LiteLLM для 1С он не входит, поэтому каталоги наборов «Полный» и «Проверка кода» сейчас меньше. Режим поиска по-прежнему отдаёт 4 инструмента.
- Столбец `tools/list` показывает объём компактного JSON ответа MCP `tools/list` целиком (включая `outputSchema`); столбец «Функции» — объявления инструментов, передаваемые модели без `outputSchema`.
- Набор `polnyj` весит на 50 токенов больше прямого подключения из-за префикса алиаса сервера в каждом имени (`help-docsearch` вместо `docsearch`).
- Группы без поиска убирают только неиспользуемые серверы: «Анализ» всё равно занимает 45 726 токенов, потому что внутри остаются Graph и Code. Клиентам без собственной ленивой загрузки лучше выдавать виртуальный ключ с поиском: 379 токенов в `tools/list` вместо 61 237 напрямую.
- Инструкции `initialize` передаются отдельно от `tools/list`: 529 токенов в режимах «Полный», «Анализ» и поиска, 171 токен в «Проверке кода» (у семи серверов напрямую — 522 токена).

## Несколько баз 1С (свой Code и Graph на каждую)

Один шлюз принимает несколько пар [CodeMetadataSearchServer](../servery/code-metadata-search/README.md) и [Graph Metadata Search](../servery/graph-metadata-search/README.md) под разными именами серверов — например, `code_ut`, `graph_ut`, `code_erp`, `graph_erp`. Базовый набор серверов при этом сохраняется.

Как это работает:

- **Имена без конфликтов.** Шлюз добавляет к каждому методу префикс имени сервера — например, `code_ut-codesearch` и `code_erp-codesearch`. Одноимённые инструменты разных баз не сталкиваются.
- **Отдельный маршрут на базу.** Если объединить пару серверов в группу доступа (`access_groups`), одна база открывается по маршруту `/<группа>/mcp` — например, `/ut/mcp` или `/erp/mcp`.
- **Поиск `/mcp` без сброса кэша.** В режиме поиска `/mcp` клиент по-прежнему получает четыре инструмента (`mcp_tool_search`, `mcp_tool_call`, `agent_search`, `skill_search`). Этот список не меняется, когда агент обращается к разным базам, поэтому кэш контекста не сбрасывается.
- **Ранжирование в поиске.** Запрос с именем базы ставит её инструмент первым. В пятёрке `top_k` могут оказаться и соседние базы: описания методов у них одинаковые, различается только префикс имени.

### Настройка в шаблоне `litellm/`

В файлах `config.template.yaml`, `docker-compose.yml` и `env.example` комплекта есть закомментированный пример для двух дополнительных баз — `ut` и `erp`.

Фрагмент `config.template.yaml` для базы УТ (`code_erp` и `graph_erp` с группой `erp` задаются так же):

```yaml
mcp_servers:
  code_ut:
    url: os.environ/MCP_URL_CODE_UT
    transport: http
    auth_type: none
    allow_all_keys: false
    description: Код базы УТ
    access_groups:
      - ut
  graph_ut:
    url: os.environ/MCP_URL_GRAPH_UT
    transport: http
    auth_type: none
    allow_all_keys: false
    description: Граф базы УТ
    access_groups:
      - ut
```

В `docker-compose.yml` и `env.example` для этого примера закомментированы переменные адресов:

- `MCP_URL_CODE_UT` (пример: `http://host.docker.internal:8010/mcp`);
- `MCP_URL_GRAPH_UT` (пример: `http://host.docker.internal:8016/mcp`);
- `MCP_URL_CODE_ERP` (пример: `http://host.docker.internal:8040/mcp`; порт `8020` занят MCP QA, `8030` — QA в бандлах);
- `MCP_URL_GRAPH_ERP` (пример: `http://host.docker.internal:8026/mcp`).

Чтобы включить дополнительные базы:

1. Раскомментируйте (или добавьте по образцу) серверы в `config.template.yaml`, переменные в `docker-compose.yml` и адреса в `.env`.
2. Добавьте в `allowed_routes` внутренние пути групп: `/mcp/ut`, `/mcp/erp`.
3. Запустите `setup`, чтобы пересобрать `config.yaml`.
4. Выпустите ключи с новыми серверами [вручную](#выпуск-ключа-вручную): впишите `code_ut`, `graph_ut` и другие имена в `mcp_servers` запроса `/key/generate`. Профили `setup -Employees` и список серверов по умолчанию для новых ключей охватывают только шесть базовых серверов.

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

- [Вопросы и ответы](../voprosy-i-otvety.md) — как поставить MCP на всю команду, зачем нужен Docker и сколько контекста занимают описания MCP
- [Docker Compose](docker-compose.md) — запуск самих MCP-серверов через Compose
- [Порты и эндпоинты](../prilozhenia/porty-i-endpointy.md) — сводная таблица портов и маршрутов
- [Переменные окружения](../prilozhenia/peremennye-okruzheniya.md) — справочник переменных всех компонентов
