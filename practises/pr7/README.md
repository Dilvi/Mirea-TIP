# Практическое занятие №7. Кэширование в Redis и время жизни ключей

Проверить, как Redis хранит значение и удаляет его по истечении заданного срока.

TTL составляет 10 секунд. После удаления /get и /ttl отвечают 404. При установленном REDIS_ADDR тест проверяет истечение отдельного ключа на реальном сервере.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

```powershell
docker compose up -d --wait
$env:REDIS_ADDR = '127.0.0.1:16387'
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/server
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
curl.exe -i "http://127.0.0.1:8080/set?key=test&value=hello"
curl.exe -i "http://127.0.0.1:8080/get?key=test"
curl.exe -i "http://127.0.0.1:8080/ttl?key=test"
Start-Sleep -Seconds 11
curl.exe -i "http://127.0.0.1:8080/get?key=test"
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

[Отчёт](../../reports/word/pz07.docx) · [Снимки экрана](screenshots/)
