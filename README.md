# Unit Test Runner

[![CI Pipeline](https://github.com/Fariza-khon/test-runner/actions/workflows/ci.yml/badge.svg)](https://github.com/Fariza-khon/test-runner/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/badge/coverage-82%25-brightgreen)](https://github.com/Fariza-khon/test-runner)

Модуль для запуска unit-тестов и генерации HTML-отчёта.
Учебный проект по МДК 02.02 «Инструментальные средства разработки программных модулей».

---

## Архитектура

[Sequence-диаграмма](docs/sequence.png)
[ER-диаграмма](docs/er_diagram.md)
[Use Case](docs/use_case.png).

---

## Инструкции по запуску

```bash
# 1. Клонировать репозиторий
git clone https://github.com/Fariza-khon/test-runner
cd unit-test-runner

# 2. Создать и активировать виртуальное окружение
python -m venv venv
.\venv\Scripts\Activate      # Windows

# 3. Установить зависимости
pip install -r requirements.txt

# 4. Запустить модуль на папке tests/
python src/test_runner.py
```

После запуска в корне появится `report.html`.

``` bash
# Чтобы его открыть

start report.html
```
---

## Пример использования API

```python
from src.test_runner import TestRunner

# Указываем папку с тестами
runner = TestRunner("tests")

# Запускаем pytest, получаем результаты
results = runner.run_tests()
print("Статус:", "PASSED" if results["returncode"] == 0 else "FAILED")

# Генерируем HTML-отчёт
path = runner.generate_report(results, "my_report.html")
print("Отчёт сохранён:", path)
```

Результат `run_tests()` — словарь:

| Ключ | Тип | Описание |
|---|---|---|
| `returncode` | int | `0` — все тесты прошли |
| `stdout` | str | Вывод pytest |
| `stderr` | str | Ошибки |
| `timestamp` | str | Время запуска |

---

## Тесты и покрытие

```bash
pytest tests/ -v   # Запуск тестов
pytest tests/ --cov=src --cov-report=term-missing --cov-report=html  # Получение отчета о покрытии
```

Покрытие — **82%** (`htmlcov/index.html`).

---

## Скриншоты

**Отчёт `report.html` (успешный прогон):**

![Report](docs/report.png)
