# Технологии индустриального программирования

РТУ МИРЭА, Институт перспективных технологий и индустриального программирования, кафедра индустриального программирования.

Студент — Шмелев Артём. Преподаватель — Адышкин Сергей Сергеевич. 2026/2027 учебный год.

В репозитории 16 самостоятельных модулей Go. Код, тесты, команды запуска и снимки экрана находятся в каталоге каждой работы.

| № | Тема практической работы | Исходный код | Отчёт |
|---|---|---|---|
| 1 | Настройка Go и первый HTTP-сервис | [pr1](practises/pr1/) | [DOCX](reports/word/pz01.docx) |
| 2 | Структура Go-проекта и журнал запросов | [pr2](practises/pr2/) | [DOCX](reports/word/pz02.docx) |
| 3 | HTTP-сервер для задач на net/http | [pr3](practises/pr3/) | [DOCX](reports/word/pz03.docx) |
| 4 | CRUD-сервис задач с маршрутизатором chi | [pr4](practises/pr4/) | [DOCX](reports/word/pz04.docx) |
| 5 | PostgreSQL и пул соединений database/sql | [pr5](practises/pr5/) | [DOCX](reports/word/pz05.docx) |
| 6 | Связи моделей в GORM | [pr6](practises/pr6/) | [DOCX](reports/word/pz06.docx) |
| 7 | Кэширование в Redis и время жизни ключей | [pr7](practises/pr7/) | [DOCX](reports/word/pz07.docx) |
| 8 | CRUD и поиск заметок в MongoDB | [pr8](practises/pr8/) | [DOCX](reports/word/pz08.docx) |
| 9 | Регистрация и проверка пароля с bcrypt | [pr9](practises/pr9/) | [DOCX](reports/word/pz09.docx) |
| 10 | JWT, ротация токенов и контроль доступа | [pr10](practises/pr10/) | [DOCX](reports/word/pz10.docx) |
| 11 | Проектирование REST API для заметок | [pr11](practises/pr11/) | [DOCX](reports/word/pz11.docx) |
| 12 | Генерация Swagger и проверка API | [pr12](practises/pr12/) | [DOCX](reports/word/pz12.docx) |
| 13 | Профилирование Go-приложения с pprof | [pr13](practises/pr13/) | [DOCX](reports/word/pz13.docx) |
| 14 | Оптимизация SQL-запросов и пула соединений | [pr14](practises/pr14/) | [DOCX](reports/word/pz14.docx) |
| 15 | Модульные тесты на Go с testing и testify | [pr15](practises/pr15/) | [DOCX](reports/word/pz15.docx) |
| 16 | Интеграционное тестирование Notes API в Docker | [pr16](practises/pr16/) | [DOCX](reports/word/pz16.docx) |

## Окружение

Проверено на Windows amd64 с Go 1.26.0. Для запуска нужны Git, Go и PowerShell. Для `-race` на Windows нужен GCC с поддержкой MinGW-w64. PostgreSQL, Redis и MongoDB можно запустить через Docker Compose по инструкциям соответствующей работы. В №13 графы строит Graphviz. В №12 используется Swagger 2.0, в №11 — OpenAPI 3.0.

Откройте каталог нужного модуля, прочитайте его README и выполните `go test -count=1 ./...`. В №5, №7 и №16 для проверок с хранилищем сначала задайте переменные из README. Порт HTTP по умолчанию — 8080. На снимках для HTTP-сервисов использованы порты из диапазона 19301–19314. В №16 свободный порт выбирает httptest.

[Интеграционные проверки №8 и №16](https://github.com/Dilvi/Mirea-TIP/actions/workflows/integration.yml) выполняются в GitHub Actions с Docker Compose и Testcontainers.
