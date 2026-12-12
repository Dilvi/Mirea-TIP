# Практическое занятие №4. CRUD-сервис задач с маршрутизатором chi

Реализовать CRUD через chi и сохранить задачи между запусками.

Допустимая длина названия — 3–100 символов. Префиксы /api и /api/v1 используют одно хранилище. Для записи на диск перед запуском задайте `$env:TASK_FILE = "tasks.json"`. По умолчанию состояние хранится только в памяти.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
$env:PORT = '8080'
go run .
```

## Проверка

В другом окне PowerShell из каталога модуля. Для примеров с ID 1 нужна пустая база или первый запуск сервера.

```powershell
curl.exe -i "http://127.0.0.1:8080/health"
Invoke-RestMethod 'http://127.0.0.1:8080/api/tasks' -Method Post -ContentType application/json -Body '{"title":"Learn Go"}'
curl.exe -i "http://127.0.0.1:8080/api/tasks?q=learn"
curl.exe -i "http://127.0.0.1:8080/api/tasks/1"
Invoke-RestMethod 'http://127.0.0.1:8080/api/tasks/1' -Method Put -ContentType application/json -Body '{"title":"Learn chi","done":true}'
curl.exe -i "http://127.0.0.1:8080/api/v1/tasks?done=true&page=1&limit=5"
curl.exe -i "http://127.0.0.1:8080/api/tasks/1" -X DELETE
curl.exe -i "http://127.0.0.1:8080/api/tasks/1"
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

[Отчёт](../../reports/word/pz04.docx) · [Снимки экрана](screenshots/)
