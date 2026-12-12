# Практическое занятие №3. HTTP-сервер для задач на net/http

Разобрать параметры пути, строку запроса и JSON средствами стандартной библиотеки Go.

В [requests.md](requests.md) приведены восемь проверок. Цели Makefile — `make run`, `make build` и `make test`. Заголовок задачи содержит от 3 до 140 символов. Для PATCH допустимо передать только done. Ctrl+C завершает активные запросы с таймаутом 5 секунд.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
$env:PORT = '8080'
go run ./cmd/server
```

## Проверка

В другом окне PowerShell из каталога модуля. Для примеров с ID 1 нужна пустая база или первый запуск сервера.

```powershell
curl.exe -i "http://127.0.0.1:8080/health"
Invoke-RestMethod 'http://127.0.0.1:8080/tasks' -Method Post -ContentType application/json -Body '{"title":"Learn Go"}'
curl.exe -i "http://127.0.0.1:8080/tasks?q=learn"
curl.exe -i "http://127.0.0.1:8080/tasks/1"
Invoke-RestMethod 'http://127.0.0.1:8080/tasks/1' -Method Patch -ContentType application/json -Body '{"done":true}'
curl.exe -i "http://127.0.0.1:8080/tasks"
curl.exe -i "http://127.0.0.1:8080/tasks/1" -X DELETE
curl.exe -i "http://127.0.0.1:8080/tasks/1"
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

[Отчёт](../../reports/word/pz03.docx) · [Снимки экрана](screenshots/)
