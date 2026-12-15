# delivery-cli

Версия: 0.1.0 · Дата: 15.12.2026 · Автор: Халидова Марьям Халидовна, 2РПОиПИИ.

Консольная программа расчёта стоимости доставки. Нужен Python 3.10+.
Исходники и тесты starter не изменены.

## Быстрый старт

Команды выполняются из корня проекта.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python -m src.cli --weight 2.5 --distance 15 --express
pytest -q
```

Результат примера: `Стоимость: 520.00 ₽`, код 0.
Журнал записывается в `delivery.log` и stderr.

## Документы

- [Обзор документации](docs/README.md).
- [Архитектура](docs/architecture.md).
- [Руководство пользователя](docs/user-guide.md).
- [Установка и сопровождение](docs/runbook.md).
- [Спецификация CLI и публичных функций](docs/api.md).
- ADR: [YAML](docs/adr/001-yaml-config.md), [коды возврата](docs/adr/002-exit-codes.md), [логирование](docs/adr/003-logging.md).
- [История изменений](CHANGELOG.md).
- [Правила изменения документации](CONTRIBUTING.md).
- [Отчёт, ведомость документов и матрица трассировки](REPORT.md).
