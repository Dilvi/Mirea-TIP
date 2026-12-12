# Практическое занятие №16. Интеграционное тестирование Notes API в Docker

Проверить весь путь от HTTP-запроса до записи в PostgreSQL в воспроизводимом окружении.

Интеграционные тесты требуют DB_DSN с базой notes_test. Каждый тест получает случайную схему, применяет миграцию дважды и удаляет только свою схему. Без переменной тесты Compose отмечаются как пропущенные. Тег containers включает дополнительный тест с отдельным контейнером и случайным портом. Сервис также понимает /notes. [Прогон CI](https://github.com/Dilvi/Mirea-TIP/actions/runs/48944045974) проверяет оба варианта.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

При повторном запуске используйте прежний PGPASSWORD для существующего тома. Случайный пароль задаётся только при первом создании базы.

```powershell
if (!$env:PGPASSWORD) { $env:PGPASSWORD = [guid]::NewGuid().ToString('N') }
docker compose up -d --wait
$env:DB_DSN = "postgres://lab:$($env:PGPASSWORD)@127.0.0.1:55416/notes_test?sslmode=disable"
go test -v -count=1 ./integration
go test -race -count=3 -shuffle=on ./integration
go test -count=1 -tags containers -run TestContainer -v ./integration
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/api
```

## Проверка

В другом окне PowerShell из каталога модуля. Для примеров с ID 1 нужна пустая база или первый запуск сервера.

```powershell
Invoke-RestMethod 'http://127.0.0.1:8080/api/v1/notes' -Method Post -ContentType application/json -Body '{"title":"Plan","content":"Test"}'
curl.exe -i "http://127.0.0.1:8080/api/v1/notes?q=pl&page=1&limit=5"
curl.exe -i "http://127.0.0.1:8080/api/v1/notes/1"
Invoke-RestMethod 'http://127.0.0.1:8080/api/v1/notes/1' -Method Patch -ContentType application/json -Body '{"content":"Done"}'
curl.exe -i "http://127.0.0.1:8080/api/v1/notes/1" -X DELETE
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

Для -race на Windows требуется совместимый компилятор C. Остановка сервера — Ctrl+C. Для остановки инфраструктуры в окне запуска выполните `docker compose down`. Тестовая БД хранится в tmpfs.

[Отчёт](../../reports/word/pz16.docx) · [Снимки экрана](screenshots/)
