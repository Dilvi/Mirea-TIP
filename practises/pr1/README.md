# Практическое занятие №1. Настройка Go и первый HTTP-сервис

Собрать Go-модуль с внешней библиотекой и сравнить запуск из исходников с запуском исполняемого файла.

Структура модуля — точка входа и тесты в `cmd/server/`, версии UUID в `go.mod` и `go.sum`. После проверки остановите go run и запустите `.\helloapi.exe`. В /user каждый раз меняется UUID, в /health приходит время RFC3339.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
$env:APP_PORT = '8080'
go build -o helloapi.exe ./cmd/server
go run ./cmd/server
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
curl.exe -i "http://127.0.0.1:8080/hello"
curl.exe -i "http://127.0.0.1:8080/user"
curl.exe -i "http://127.0.0.1:8080/health"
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

[Отчёт](../../reports/word/pz01.docx) · [Снимки экрана](screenshots/)
