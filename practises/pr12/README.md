# Практическое занятие №12. Генерация Swagger и проверка API

Получить спецификацию из аннотаций Go, открыть Swagger UI и сверить запросы с работающим сервером.

Откройте [Swagger UI](http://127.0.0.1:8080/docs), раскройте POST /notes, выберите Try it out и Execute. Затем выполните GET /notes. Обновление документации — `make docs` или первые две команды ниже. [Swagger 2.0](api/swagger.yaml) можно проверить командой `python -m openapi_spec_validator api/swagger.yaml` после установки openapi-spec-validator. Тест TestSwagger проверяет маршруты и статусы.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
go run github.com/swaggo/swag/cmd/swag@v1.16.6 init -g main.go -d "cmd/api,internal/core,internal/http/handlers" --parseInternal -o docs
go run ./cmd/export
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

Для -race на Windows требуется совместимый компилятор C. Остановка сервера — Ctrl+C.

[Отчёт](../../reports/word/pz12.docx) · [Снимки экрана](screenshots/)
