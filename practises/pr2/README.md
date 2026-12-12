# Практическое занятие №2. Структура Go-проекта и журнал запросов

Отделить запуск сервера от обработки HTTP и связать запись журнала с конкретным ответом.

В `cmd/myapp` находится точка входа, в `internal/app` — маршруты и обработчики, в `utils` — журнал и JSON. Заголовок X-Request-Id возвращается клиенту. При отсутствии заголовка сервер создаёт идентификатор.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
$env:PORT = '8080'
go run ./cmd/myapp
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
curl.exe -i "http://127.0.0.1:8080/"
curl.exe -i "http://127.0.0.1:8080/ping" -H "X-Request-Id: demo-123"
curl.exe -i "http://127.0.0.1:8080/fail"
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

Для -race на Windows требуется совместимый компилятор C. Остановка сервера — Ctrl+C.

[Отчёт](../../reports/word/pz02.docx) · [Снимки экрана](screenshots/)
