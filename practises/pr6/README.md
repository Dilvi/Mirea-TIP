# Практическое занятие №6. Связи моделей в GORM

Связать автора, заметки и теги в PostgreSQL и прочитать их в одном ответе API.

AutoMigrate создаёт users, notes, tags и note_tags. Пример рассчитан на пустую базу. При повторном запуске используйте новый адрес и подставьте возвращённый userId.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

При повторном запуске используйте прежний PGPASSWORD для существующего тома. Случайный пароль задаётся только при первом создании базы.

```powershell
if (!$env:PGPASSWORD) { $env:PGPASSWORD = [guid]::NewGuid().ToString('N') }
docker compose up -d --wait
$env:DB_DSN = "postgres://lab:$($env:PGPASSWORD)@127.0.0.1:55406/p6?sslmode=disable"
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/server
```

## Проверка

В другом окне PowerShell из каталога модуля. Для примеров с ID 1 нужна пустая база или первый запуск сервера.

```powershell
Invoke-RestMethod 'http://127.0.0.1:8080/users' -Method Post -ContentType application/json -Body '{"name":"Alina","email":"alina@example.org"}'
Invoke-RestMethod 'http://127.0.0.1:8080/notes' -Method Post -ContentType application/json -Body '{"userId":1,"title":"ORM","content":"Test","tags":["go","gorm"]}'
curl.exe -i "http://127.0.0.1:8080/notes/1"
docker compose exec -T db psql -U lab -d p6 -c "\d note_tags"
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

Для -race на Windows требуется совместимый компилятор C. Остановка сервера — Ctrl+C. Для остановки инфраструктуры в окне запуска выполните `docker compose down`.

[Отчёт](../../reports/word/pz06.docx) · [Снимки экрана](screenshots/)
