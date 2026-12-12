# Практическое занятие №10. JWT, ротация токенов и контроль доступа

Разделить проверку подлинности токена и проверку прав на конкретный ресурс.

Учебные профили — admin@example.com (1) и user@example.com (2). Для проверки роли admin используйте admin@example.com и $env:ADMIN_PASSWORD. Передавайте токен как Bearer. Доступ действует 15 минут, обновление — 7 дней. Повторный POST с тем же refresh вернёт 401. После перезапуска карта отзыва очищается. Лимит входа — пять обращений за пять минут с одного IP.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
$env:JWT_SECRET = [guid]::NewGuid().ToString('N')
$env:ADMIN_PASSWORD = [guid]::NewGuid().ToString('N')
$env:USER_PASSWORD = [guid]::NewGuid().ToString('N')
$env:PORT = '8080'
go build -o auth.exe ./cmd/api
$server = Start-Process .\auth.exe -PassThru -WindowStyle Hidden
```

## Проверка

В этом же окне PowerShell после запуска.

```powershell
$api = 'http://127.0.0.1:8080/api/v1'
$body = @{email="user@example.com";password=$env:USER_PASSWORD} | ConvertTo-Json
$pair = Invoke-RestMethod "$api/login" -Method Post -ContentType application/json -Body $body
$h = @{Authorization="Bearer $($pair.access)"}
Invoke-RestMethod "$api/me" -Headers $h
Invoke-RestMethod "$api/users/2" -Headers $h
Invoke-WebRequest "$api/admin/stats" -Headers $h # 403 для user
$r = @{refresh=$pair.refresh} | ConvertTo-Json
$new = Invoke-RestMethod "$api/refresh" -Method Post -ContentType application/json -Body $r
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

Для -race на Windows требуется совместимый компилятор C. Завершите сервер командой `Stop-Process -Id $server.Id`.

[Отчёт](../../reports/word/pz10.docx) · [Снимки экрана](screenshots/)
