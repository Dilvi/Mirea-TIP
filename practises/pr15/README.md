# Практическое занятие №15. Модульные тесты на Go с testing и testify

Проверить функции и сервис независимо от внешних систем и измерить покрытие кода.

Сервер, переменные окружения и БД не требуются. [HTML покрытия](coverage.html) открывается локально после скачивания. В [coverage.out](coverage.out) сохранены данные go test. Тесты определяют ожидаемые значения для целочисленного деления, обрезки UTF-8 и поиска по email.

## Запуск

Go 1.26, PowerShell. Выполните в каталоге модуля.

```powershell
go test -count=1 -v ./...
go test -cover "-coverprofile=coverage.out" ./...
go tool cover "-func=coverage.out"
go tool cover "-html=coverage.out" -o coverage.html
Start-Process coverage.html
go test "-bench=." -benchmem ./internal/mathx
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

Для -race на Windows требуется совместимый компилятор C. Команды завершаются самостоятельно.

[Отчёт](../../reports/word/pz15.docx) · [Снимки экрана](screenshots/)
