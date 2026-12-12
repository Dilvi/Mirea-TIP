# Практическое занятие №11. Проектирование REST API для заметок

Определить REST-контракт и разделить HTTP, правила обработки заметок и хранение данных.

[Контракт OpenAPI 3.0](api/openapi.yaml) описывает пять операций. Порядок выдачи — по id. Слой service проверяет название и параметры страниц, репозиторий хранит данные в памяти.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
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

[Отчёт](../../reports/word/pz11.docx) · [Снимки экрана](screenshots/)
