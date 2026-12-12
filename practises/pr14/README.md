# Практическое занятие №14. Оптимизация SQL-запросов и пула соединений

Сопоставить планы выполнения SQL и задержки HTTP при разных способах чтения заметок.

Используйте пустую базу с pg_stat_statements. Команда lab однократно создаёт таблицу notes и 50 000 строк, проверяет равенство страниц, измеряет HTTP через httptest.Server и добавляет индексы. Если таблица уже есть, пропустите lab для обычного запуска. Для повторного замера возьмите новую пустую БД. [Протокол измерений](results.txt) содержит планы и метрики. Обработчики чтения поддерживают /notes и /api/v1/notes. Нагрузочный тест не использует кэш, чтобы все обращения доходили до PostgreSQL.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

При повторном запуске используйте прежний PGPASSWORD для существующего тома. Случайный пароль задаётся только при первом создании базы.

```powershell
if (!$env:PGPASSWORD) { $env:PGPASSWORD = [guid]::NewGuid().ToString('N') }
docker compose up -d --wait
$env:DATABASE_URL = "postgres://lab:$($env:PGPASSWORD)@127.0.0.1:55414/p14?sslmode=disable"
go run ./cmd/lab | Tee-Object -FilePath local.log
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/api
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
curl.exe -i "http://127.0.0.1:8080/notes?offset=30000"
curl.exe -i "http://127.0.0.1:8080/notes?after=20001&time=2026-01-01T01:06:40Z"
curl.exe -i "http://127.0.0.1:8080/notes/19000"
```

## Тесты и сборка

```powershell
go mod tidy
go fmt ./...
go vet ./...
go build ./...
go test -count=1 ./...
go test -race -count=1 ./...
```

Для -race на Windows требуется совместимый компилятор C. Остановка сервера — Ctrl+C. Для остановки инфраструктуры в окне запуска выполните `docker compose down`.

[Отчёт](../../reports/word/pz14.docx) · [Снимки экрана](screenshots/)
