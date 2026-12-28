# Установка SSLSearchServer

## Предварительные требования

1. Docker Engine или Docker Desktop запущен
2. LM Studio запущен (рекомендуется) или будет использоваться CPU

## Определение версии БСП

В Конфигураторе 1С:
1. Откройте конфигурацию
2. Справка → О программе
3. Найдите строку "Библиотека стандартных подсистем"
4. Запишите номер версии (например, `3.1.11`)

## Создание папки для индекса

```powershell
New-Item -ItemType Directory -Force -Path "E:\bases\mcp_ssl"
```

## Команды запуска

### С LM Studio (рекомендуется)

```powershell
docker run -d -p 8008:8008 `
  --name 1c_ssl_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e SSL_VERSION=3.1.11 `
  -e RESET_DATABASE=false `
  -e EMBEDDING_API_BASE=http://host.docker.internal:1234/v1 `
  -e EMBEDDING_API_KEY=lm-studio `
  -e EMBEDDING_MODEL=Qwen3-Embedding-4B `
  -v "E:/bases/mcp_ssl:/app/zvec_db" `
  comol/mcp_ssl_server:latest
```

### С CPU (без GPU)

```powershell
docker run -d -p 8008:8008 `
  --name 1c_ssl_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e SSL_VERSION=3.1.11 `
  -e RESET_DATABASE=false `
  -v "E:/bases/mcp_ssl:/app/zvec_db" `
  comol/mcp_ssl_server:latest
```

{% hint style="warning" %}
Замените `3.1.11` на вашу версию БСП!
{% endhint %}

## Первый запуск

При первом запуске происходит:

1. Скачивание образа
2. Скачивание справки БСП указанной версии
3. Индексация документации

### Мониторинг

```powershell
docker logs -f 1c_ssl_mcp
```

## Проверка работы

```powershell
docker ps --filter name=1c_ssl_mcp

# Готовность отвечать на поиск (её же читает HEALTHCHECK образа)
Invoke-RestMethod -Uri "http://localhost:8008/ready"
```

`/ready` отвечает `200 {"state": "ready"}`, когда индекс открыт и инструменты зарегистрированы, и `503` в состояниях `starting`, `indexing` и `stopping`. Если при сборке индекса часть записей не удалось получить у провайдера эмбеддингов (они в карантине), сервер работает без них и сообщает их число: `{"state": "ready", "quarantined": 12}`; следующий старт повторяет только эти записи. Если в индекс не записано ни одной записи, контейнер завершается с сообщением `FATAL: The index of … holds no documents after the build` и в `ready` не переходит. Причины отказов — в `/app/failed_batches_report.json` внутри контейнера.

Состояние компонентов доступно и через MCP-инструменты: `vector_store_state` (рантайм zvec, обслуживающее поколение, итог последней миграции), `embedding_state` (провайдер эмбеддингов и его режим), `session_state` (границы и счётчики HTTP-сессий), `plugin_state` (загруженные плагины).

## Остановка

```powershell
docker stop 1c_ssl_mcp
```

По сигналу остановки сервер перестаёт принимать новые пакеты индексации, доводит начатое до контрольной точки и сбрасывает векторное хранилище — всё в пределах `SHUTDOWN_GRACE_SECONDS` (по умолчанию 10 секунд, ровно столько даёт `docker stop` до SIGKILL). Прерванная индексация не повреждает обслуживающее поколение.

## Конфигурация Cursor

```json
{
  "mcpServers": {
    "1c-ssl-mcp": {
      "url": "http://localhost:8008/mcp",
      "connection_id": "1c_ssl_service_001"
    }
  }
}
```

## Смена версии БСП

При обновлении БСП в вашей конфигурации:

```powershell
# Остановить и удалить контейнер
docker rm -f 1c_ssl_mcp

# Запустить с новой версией и переиндексацией
docker run -d -p 8008:8008 `
  --name 1c_ssl_mcp `
  -e LICENSE_KEY=YOUR_LICENSE_KEY `
  -e SSL_VERSION=3.2.1 `
  -e RESET_DATABASE=true `
  -v "E:/bases/mcp_ssl:/app/zvec_db" `
  comol/mcp_ssl_server:latest
```
