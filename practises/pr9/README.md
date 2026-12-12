# Практическое занятие №9. Регистрация и проверка пароля с bcrypt

Зарегистрировать пользователя, сохранить хеш и проверить повторный вход без передачи хеша клиенту.

Миграция `internal/repo/schema.sql` применяется автоматически. BCRYPT_COST принимает значения 10–14. Для регистрации нужны email и пароль от 8 символов до 72 байт. Повторный email даёт 409, неверный пароль при входе — 401. JWT не выдаётся.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

При повторном запуске используйте прежний PGPASSWORD для существующего тома. Случайный пароль задаётся только при первом создании базы.

```powershell
if (!$env:PGPASSWORD) { $env:PGPASSWORD = [guid]::NewGuid().ToString('N') }
docker compose up -d --wait
$env:DB_DSN = "postgres://lab:$($env:PGPASSWORD)@127.0.0.1:55409/p9?sslmode=disable"
$env:BCRYPT_COST = '12'
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/api
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
$p = [guid]::NewGuid().ToString('N')
$body = @{email='user@example.com'; password=$p} | ConvertTo-Json
Invoke-RestMethod http://127.0.0.1:8080/auth/register -Method Post -ContentType application/json -Body $body
Invoke-RestMethod http://127.0.0.1:8080/auth/login -Method Post -ContentType application/json -Body $body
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

[Отчёт](../../reports/word/pz09.docx) · [Снимки экрана](screenshots/)
