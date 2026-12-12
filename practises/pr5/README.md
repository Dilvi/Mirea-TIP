# Практическое занятие №5. PostgreSQL и пул соединений database/sql

Проверить параметризованные запросы, атомарную запись нескольких строк и влияние размера пула на время чтения.

В базе todo команда go run добавляет три задачи. Программа сравнивает пулы на 1, 4 и 8 соединений. TEST_DATABASE_URL включает тест отката, используйте выделенную БД с установленной схемой.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

При повторном запуске используйте прежний PGPASSWORD для существующего тома. Случайный пароль задаётся только при первом создании базы.

```powershell
if (!$env:PGPASSWORD) { $env:PGPASSWORD = [guid]::NewGuid().ToString('N') }
docker compose up -d --wait
$env:DATABASE_URL = "postgres://lab:$($env:PGPASSWORD)@127.0.0.1:55405/todo?sslmode=disable"
docker compose exec -T db psql -U lab -d todo -c "SELECT version()"
Get-Content schema.sql -Raw | docker compose exec -T db psql -U lab -d todo -v ON_ERROR_STOP=1
$env:TEST_DATABASE_URL = $env:DATABASE_URL
$env:APP_ADDR = '127.0.0.1:8080'
go run .
```

## Проверка

В этом же окне PowerShell после запуска.

```powershell
docker compose exec -T db psql -U lab -d todo -c "SELECT * FROM tasks ORDER BY id"
```

Для команд Docker Compose используйте окно с теми же переменными окружения.

## Тесты и сборка

```powershell
go mod tidy
go fmt ./...
go vet ./...
go build ./...
go test -count=1 ./...
go test -race -count=1 ./...
```

Для -race на Windows требуется совместимый компилятор C. Команды завершаются самостоятельно. Для остановки инфраструктуры в окне запуска выполните `docker compose down`.

[Отчёт](../../reports/word/pz05.docx) · [Снимки экрана](screenshots/)
