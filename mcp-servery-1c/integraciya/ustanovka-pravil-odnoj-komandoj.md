# Установка правил ai_rules_1c одной командой

Правила [ai_rules_1c](https://github.com/comol/ai_rules_1c) лучше всего работают в DSH. В сборке они уже стоят и настроены вместе с OpenSpec и настройками подключения MCP, отдельно ставить их не нужно. Как получить DSH — в разделе [Получение и обновление](../../pi-dsh-1c/poluchenie-i-obnovlenie.md). Если DSH у вас куплен, а правила уже стоят в другом агенте, выполните там команду `/installdsh`: она сама найдёт в личном кабинете архив для вашей системы, скачает и распакует его.

Claude Code и GitHub Copilot CLI можно использовать дополнительно. В обоих правила ставятся плагином `1c-rules` из каталога плагинов (marketplace) на GitHub. Нужна одна команда в терминале и одна просьба к агенту в папке проекта.

## Что нужно

- Claude Code 2.1.337 или новее либо GitHub Copilot CLI 1.0.121 или новее.
- git — плагин скачивает правила с GitHub.
- PowerShell: на Windows встроенный `powershell.exe`, на macOS и Linux — PowerShell 7 (`pwsh`). Если PowerShell нет, агент поставит правила по протоколу `AGENT-INSTALL.md` из репозитория, результат будет тот же.

## Claude Code

```sh
claude plugin install 1c-rules --marketplace comol/ai_rules_1c
```

Команда сама добавит каталог `1c-rules` и поставит плагин. В выводе должны быть строки:

```text
Successfully added marketplace: 1c-rules
Successfully installed plugin: 1c-rules@1c-rules (scope: user)
```

Проверка: `claude plugin list` показывает `1c-rules@1c-rules` со статусом `enabled`.

В версиях ниже 2.1.337 флага `--marketplace` нет. Тогда нужны две команды:

```sh
claude plugin marketplace add comol/ai_rules_1c
claude plugin install 1c-rules@1c-rules
```

## GitHub Copilot CLI

Copilot CLI читает тот же каталог, что и Claude Code:

```sh
copilot plugin marketplace add comol/ai_rules_1c && copilot plugin install 1c-rules@1c-rules
```

В Windows PowerShell 5.1 выполните эти две команды по очереди — он не поддерживает `&&`.

В выводе должны быть строки:

```text
Marketplace "1c-rules" added successfully.
Plugin "1c-rules" installed successfully. Installed 2 skills.
```

Проверка: `copilot plugin list` показывает `1c-rules@1c-rules (v1.0.0)`.

## Поставить правила в проект 1С

Установка плагина сама по себе не кладёт файлы правил в проект — плагин добавляет агенту два навыка: `install` (установка) и `update` (обновление). В Claude Code с PowerShell при открытии готового 1С-проекта хук `SessionStart` может запустить установку автоматически; в Copilot CLI (и если в Claude Code файлы не появились) выполните второй шаг:

1. Откройте Claude Code или Copilot CLI в папке 1С-проекта.
2. Попросите: «Поставь правила 1С».
3. Навык `install` запустит установщик `install.ps1` для вашего агента (`claude-code` или `copilot`) и проверит результат.

Куда попадут файлы:

- Claude Code — в `.claude/`: `rules-1c/`, `agents/`, `commands/`, `skills/` (плюс `AGENTS.md` и `CLAUDE.md` в корне проекта);
- Copilot CLI — в `.github/`: `copilot-instructions.md`, `rules-1c/`, `agents/`, `prompts/`, `skills/` (плюс `AGENTS.md` в корне проекта).

Если установщик поменял настройки MCP, перезапустите агента. Обновить правила потом можно просьбой «Обнови правила 1С»: навык `update` не трогает ваши `USER-RULES.md`, `memory.md` и `LLM-RULES.md`.

## Закреплённая версия из ZIP с проверкой SHA-256

Этот вариант нужен для корпоративных установок, когда плагин раздают из своего каталога и важно, чтобы у всех была одна и та же версия. Так умеет GitHub Copilot CLI. Для обычной установки хватит команд выше.

В своём каталоге, в файле `.github/plugin/marketplace.json`, укажите источник `archive`:

```json
{ "name": "1c-rules", "source": { "source": "archive", "url": "https://<ваш-сервер>/1c-rules-plugin.zip", "sha256": "<64 hex-символа>" } }
```

- Хэш архива: `Get-FileHash 1c-rules-plugin.zip -Algorithm SHA256` в PowerShell или `sha256sum 1c-rules-plugin.zip`.
- Если архив изменился, установка отменяется с ошибкой `Failed to fetch archive plugin: SHA-256 mismatch (expected …, got …)`.
- В корне архива должно лежать содержимое папки `plugins/1c-rules`. Поле `path` для архива не применяется. Если взять ZIP всего репозитория с GitHub, поставится пустой плагин.
- У git-источника (`"source": "url"`) поле `sha256` не проверяется. Там версию закрепляют коммитом в поле `sha`.

## Если что-то не получилось

- **Команда или флаг не найдены.** Скорее всего, версия Claude Code или Copilot CLI старая. Обновите агента или используйте вариант из двух команд для Claude Code.
- **Агент не может запустить установщик.** Поставьте правила PowerShell-скриптом вручную, как описано в README репозитория, раздел «Fallback: PowerShell-установщик». Для Claude Code передайте `-Tools claude-code`, для Copilot CLI — `-Tools copilot`.

Полное описание каталога для всех поддерживаемых агентов — в README репозитория, раздел [«Подключить marketplace»](https://github.com/comol/ai_rules_1c#подключить-marketplace).
