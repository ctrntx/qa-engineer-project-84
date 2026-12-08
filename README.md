# Тестирование интернет-магазина

[![hexlet-check](https://github.com/ctrntx/qa-engineer-project-84/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/ctrntx/qa-engineer-project-84/actions)

Протестируйте интернет-магазин, и найдите все ошибки

Учебный проект Хекслета: https://ru.hexlet.io/programs/qa-engineer
Как это должно работать: https://products-store-ru.hexlet.app

## Стек

- Тестовая документация (YAML, Markdown)
- Тестирование и отладка Chrome DevTools (Elements, Console, Network, Device Toolbar)
- Кроссбраузерное тестирование (Google Chrome, Mozilla Firefox)
- Контроль версий и CI (Git, GitHub, GitHub Actions)

Структура проекта

- `requirements.yml` — функциональные, нефункциональные и неявные требования к приложению
- `test-cases.yml` — набор тест-кейсов для проверки основного функционала, адаптивности и кроссбраузерности
- `testing-report.yml` — результаты первичного прогона тест-кейсов (`pass` / `fail`)
- `bugreports.yml` — баг-репорты по дефектам, выявленным при первичном тестировании
- `regress-report.yml` — результаты регрессионного тестирования и отчёты по новым дефектам

## Установка

<!-- Опишите установку: клонирование, зависимости, переменные окружения -->

```bash
git clone https://github.com/ctrntx/qa-engineer-project-84.git
cd qa-engineer-project-84
```

## Использование

<!-- Добавьте примеры запуска и запись asciinema — именно это смотрит работодатель -->

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
