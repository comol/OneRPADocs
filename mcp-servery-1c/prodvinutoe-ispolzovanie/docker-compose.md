# Docker Compose

Оркестрация всех MCP-серверов через docker-compose.

## Преимущества

- Один файл для всей конфигурации
- Запуск/остановка всех сервисов одной командой
- Управление зависимостями
- Health checks

## Базовый docker-compose.yml

{% hint style="warning" %}
Лицензионный ключ у каждого сервера свой — один общий `LICENSE_KEY` использовать нельзя.
{% endhint %}

```yaml
version: '3.8'

services:
  # ============================================
  # Простые серверы (без embedding)
  # ============================================
  
  syntax-check:
    image: comol/1c_syntaxcheck_mcp:latest
    container_name: 1c_syntaxcheck_mcp
    restart: unless-stopped
    ports:
      - "8002:8002"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_SYNTAX}

  # ============================================
  # Серверы с embedding
  # ============================================

  help-search:
    image: comol/1c_help_mcp:latest
    container_name: 1c_help_mcp
    restart: unless-stopped
    ports:
      - "8003:8003"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_HELP}
      - 1C_BIN_PATH=/1c_docs
      - RESET_DATABASE=false
      - EMBEDDING_API_BASE=http://host.docker.internal:1234/v1
      - EMBEDDING_API_KEY=lm-studio
      - EMBEDDING_MODEL=Qwen3-Embedding-4B
    volumes:
      - ${1C_BIN_PATH}:/1c_docs:ro
      - E:/bases/mcp_docs:/app/index
      - E:/bases/mcp_model_cache:/app/model_cache

  ssl-search:
    image: comol/mcp_ssl_server:latest
    container_name: 1c_ssl_mcp
    restart: unless-stopped
    ports:
      - "8008:8008"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_SSL}
      - SSL_VERSION=${SSL_VERSION:-3.1.11}
      - RESET_DATABASE=false
      - EMBEDDING_API_BASE=http://host.docker.internal:1234/v1
      - EMBEDDING_API_KEY=lm-studio
      - EMBEDDING_MODEL=Qwen3-Embedding-4B
    volumes:
      - E:/bases/mcp_ssl:/app/zvec_db

  templates-search:
    image: comol/template-search-mcp:latest
    container_name: 1c_templates_mcp
    restart: unless-stopped
    ports:
      - "8004:8004"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_TEMPLATES}
      - MCP_ENABLE_WRITE_TOOLS=${MCP_ENABLE_WRITE_TOOLS:-false}
      - MCP_OPERATOR_TOKEN=${MCP_OPERATOR_TOKEN:-}
      - RESET_DATABASE=false
      - EMBEDDING_API_BASE=http://host.docker.internal:1234/v1
      - EMBEDDING_API_KEY=lm-studio
      - EMBEDDING_MODEL=Qwen3-Embedding-4B
    volumes:
      - E:/bases/mcp_templates:/app/chroma_db
    # Полнотекстовый индекс RocksDB: без этого лимита контейнер не доходит до /ready.
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
```

## Файл .env

Создайте файл `.env` рядом с `docker-compose.yml`:

```env
LICENSE_KEY_SYNTAX=YOUR_SYNTAX_LICENSE_KEY
LICENSE_KEY_HELP=YOUR_HELP_LICENSE_KEY
LICENSE_KEY_SSL=YOUR_SSL_LICENSE_KEY
LICENSE_KEY_TEMPLATES=YOUR_TEMPLATES_LICENSE_KEY
LICENSE_KEY_CODEMETADATA=YOUR_CODEMETADATA_LICENSE_KEY
LICENSE_KEY_GRAPH=YOUR_GRAPH_LICENSE_KEY
MCP_ENABLE_WRITE_TOOLS=false
MCP_OPERATOR_TOKEN=
1C_BIN_PATH=C:/Program Files/1cv8/8.3.23.1997/bin
SSL_VERSION=3.1.11
```

## Использование

### Запуск всех сервисов

```powershell
docker-compose up -d
```

### Остановка

```powershell
docker-compose down
```

### Просмотр логов

```powershell
# Все сервисы
docker-compose logs -f

# Конкретный сервис
docker-compose logs -f help-search
```

### Перезапуск одного сервиса

```powershell
docker-compose restart ssl-search
```

### Статус

```powershell
docker-compose ps
```

## Расширенный docker-compose.yml

С Graph Metadata Search и CodeMetadataSearchServer:

```yaml
version: '3.8'

services:
  # ... (базовые сервисы сверху) ...

  # ============================================
  # CodeMetadataSearchServer
  # ============================================
  
  code-metadata:
    image: comol/1c_code_metadata_mcp:latest
    container_name: 1c_code_metadata_mcp
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_CODEMETADATA}
      - CODE_PATH=/app/code
      - METADATA_SOURCE=xml
      - SOURCE_FORMAT=auto
      - RESET_DATABASE=false
      - EMBEDDING_API_BASE=http://host.docker.internal:1234/v1
      - EMBEDDING_API_KEY=lm-studio
      - EMBEDDING_MODEL=Qwen3-Embedding-4B
    volumes:
      - E:/1C_Export/Files:/app/code:ro
      - E:/bases/mcp_codemetadata:/app/chroma_db

  # ============================================
  # Graph Metadata Search (Neo4j + MCP)
  # ============================================

  neo4j:
    image: neo4j@sha256:7d8d70f78c0c55830a162e6ae212799649b0cfd349dbfe413aab8124f7cabf1b
    container_name: neo4j
    restart: unless-stopped
    ports:
      - "7474:7474"
      - "7687:7687"
    environment:
      - NEO4J_AUTH=neo4j/password123
      - NEO4J_server_memory_heap_max__size=1g
    volumes:
      - E:/bases/mcp_graph/neo4j:/data
    healthcheck:
      test: ["CMD-SHELL", "wget --spider localhost:7474 || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5

  graph-metadata:
    image: comol/1c_graph_metadata:latest
    container_name: 1c_graph_metadata
    restart: unless-stopped
    ports:
      - "8006:8006"
    environment:
      - LICENSE_KEY=${LICENSE_KEY_GRAPH}
      - NEO4J_URI=bolt://neo4j:7687
      - NEO4J_USERNAME=neo4j
      - NEO4J_PASSWORD=password123
      - METADATA_DIRECTORY=/app/metadata
      - METADATA_SOURCE=xml
      - CODE_EXPORT_PATH=/app/code
      - GENERATED_REPORT_DIRECTORY=/app/data/generated-report
      - RESET_DATABASE=false
      - EMBEDDING_API_BASE=http://host.docker.internal:1234/v1
      - EMBEDDING_API_KEY=lm-studio
      - EMBEDDING_MODEL=Qwen3-Embedding-4B
    volumes:
      - E:/1C_Export/Files:/app/code:ro
      - E:/bases/mcp_graph/app:/app/data
    depends_on:
      neo4j:
        condition: service_healthy
```

## Health Checks

Добавьте проверки состояния:

```yaml
services:
  help-search:
    # ... остальные параметры ...
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8003/ready"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## Ограничение ресурсов

```yaml
services:
  help-search:
    # ... остальные параметры ...
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2'
```
