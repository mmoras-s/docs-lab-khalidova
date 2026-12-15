# Установка и сопровождение

Версия: 0.1.0 · Дата: 15.12.2026 · Автор: Халидова Марьям Халидовна, 2РПОиПИИ.

## Установка

Из корня проекта:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python -m src.cli --weight 2.5 --distance 15 --express
pytest -q
```

Ожидаются 520.00 ₽, код 0 и 12 успешных тестов starter.

## Настройка YAML

Путь по умолчанию — configs/default.yaml; другой файл задаётся `--config ПУТЬ`.
Входные weight и distance всё равно передаются аргументами.

| Секция/ключ | Starter | Назначение |
| --- | --- | --- |
| tariffs.base_cost | 200 | Начальная цена, ₽ |
| tariffs.weight_included_kg | 1 | Вес без доплаты, кг |
| tariffs.weight_per_extra_kg | 50 | Цена начатого дополнительного кг |
| tariffs.distance_included_km | 10 | Расстояние без доплаты, км |
| tariffs.distance_per_extra_km | 20 | Цена начатого дополнительного км |
| tariffs.express_markup | 0.30 | Доля надбавки express |
| tariffs.insurance_markup | 0.05 | Доля надбавки insurance |
| limits.weight_min / weight_max | 0.1 / 50 | Допустимый вес, включительно |
| limits.distance_min / distance_max | 1 / 1000 | Допустимое расстояние, включительно |
| logging.file | delivery.log | Файл журнала |
| logging.level | INFO | Уровень журнала |

tariffs и limits обязательны. logging необязательна; при отсутствии используются delivery.log и INFO. setup_logger приводит имя уровня к верхнему регистру; неизвестное имя использует INFO. Обычные уровни: DEBUG, INFO, WARNING, ERROR.
load_config не проверяет наличие вложенных ключей и их типы: файл нужно редактировать с сохранением структуры.

## Типовые инциденты

| Признак | Действие |
| --- | --- |
| ModuleNotFoundError: yaml | Активировать окружение и установить requirements.txt |
| Config file not found | Проверить текущий каталог и путь --config |
| Invalid YAML / root must be a mapping / Missing required section | Исправить YAML или вернуть рабочую копию |
| Ошибка ввода | Передать число в пределах limits |
| Внутренняя ошибка, код 3 | Прочитать traceback в delivery.log; проверить тарифы |
| Traceback до расчёта | Проверить права на конфиг/журнал, logging и все четыре ключа limits |

Все ветки и коды перечислены в [руководстве](user-guide.md).

## Откат

Перед изменением сохранить копию default.yaml и текущую версию проекта.
При ошибке вернуть сохранённый YAML; если менялась установленная версия — вернуть её предыдущую копию и установить её requirements.txt.
Перезапустить команду с 2.5 кг, 15 км и express; для starter ожидается 520.00 ₽.
Повторить pytest -q. Базы данных и миграций нет.
