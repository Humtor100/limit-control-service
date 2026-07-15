# Limit Control Service

Первый инфраструктурный этап pet-проекта банковского сервиса контроля лимитов.

## Стек

- Java 21
- Spring Boot 3.5.15
- Maven
- PostgreSQL 17
- Liquibase
- Apache Kafka 4.3.0 в KRaft-режиме
- Kafka UI

## 1. Проверка окружения

```powershell
java -version
docker --version
docker compose version
```

## 2. Запуск инфраструктуры

```powershell
docker compose up -d
```

Проверка:

```powershell
docker compose ps
docker compose logs postgres --tail=50
docker compose logs kafka --tail=50
```

- PostgreSQL: `localhost:5432`
- Kafka: `localhost:9092`
- Kafka UI: `http://localhost:8085`

## 3. Запуск приложения

Открыть проект в IntelliJ IDEA как Maven-проект и запустить:

`LimitControlServiceApplication`

Либо из терминала IntelliJ:

```powershell
mvn spring-boot:run
```

## 4. Проверка

```text
GET http://localhost:8080/actuator/health
```

Ожидаемый результат:

```json
{
  "status": "UP"
}
```

В PostgreSQL должны появиться:

- schema `limit_control`;
- public tables `databasechangelog` и `databasechangeloglock`.

## 5. Остановка

Остановить контейнеры, сохранив данные:

```powershell
docker compose down
```

Удалить контейнеры вместе с локальными данными:

```powershell
docker compose down -v
```

## Следующий этап

После успешного запуска:

1. создаём пакетную архитектуру;
2. описываем API `POST /api/v1/operations/reserve`;
3. проектируем первые таблицы;
4. создаём Liquibase-миграцию;
5. реализуем первый вертикальный сценарий.
