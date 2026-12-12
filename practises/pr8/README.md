# Практическое занятие №8. CRUD и поиск заметок в MongoDB

Реализовать сервис заметок на основе документов BSON с индексами, поиском и частичным обновлением.

Compose читает .env, Go получает настройки из окружения процесса. При отказе подключения проверьте `docker compose ps`, порт и MONGO_URI. По умолчанию используется база pz8. При 409 измените title, при 400 проверьте ObjectID из 24 шестнадцатеричных цифр. Ответы по порядку — 201 с id, 200 со списком, 200 с документом, 200 с новым content, 200 со статистикой и 204 при удалении. Для следующей страницы передайте `?after=<id>` без skip. При заданном MONGO_URI тест TestMongoPages сравнивает страницы after и skip во временной базе со случайным именем. Индекс и документы можно вывести через `go run ./cmd/inspect` в окне с MONGO_URI и MONGO_DB.

## Запуск

Go 1.26, PowerShell, Docker с Compose v2 или новее. Выполните в каталоге модуля.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
docker compose up -d --wait
$env:MONGO_URI = 'mongodb://127.0.0.1:27088'
$env:MONGO_DB = 'pz8'
$env:APP_ADDR = '127.0.0.1:8080'
go run ./cmd/api
```

## Проверка

В другом окне PowerShell из каталога модуля.

```powershell
$n = Invoke-RestMethod 'http://127.0.0.1:8080/api/v1/notes' -Method Post -ContentType application/json -Body '{"title":"Plan","content":"Test"}'
curl.exe -i "http://127.0.0.1:8080/api/v1/notes?q=pl&limit=5&skip=0"
curl.exe -i "http://127.0.0.1:8080/api/v1/notes/$($n.id)"
Invoke-RestMethod "http://127.0.0.1:8080/api/v1/notes/$($n.id)" -Method Patch -ContentType application/json -Body '{"content":"New text"}'
curl.exe -i "http://127.0.0.1:8080/api/v1/notes/stats"
docker compose exec -T mongo mongosh pz8 --quiet --eval "db.notes.find().toArray()"
curl.exe -i "http://127.0.0.1:8080/api/v1/notes/$($n.id)" -X DELETE
```

Для команд Docker Compose используйте окно с теми же переменными окружения.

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

[Отчёт](../../reports/word/pz08.docx) · [Снимки экрана](screenshots/)
