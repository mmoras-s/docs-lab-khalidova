# Спецификация интерфейсов

Версия: 0.1.0 · Дата: 15.12.2026 · Автор: Халидова Марьям Халидовна, 2РПОиПИИ.

## Параметры CLI

Запуск: `python -m src.cli --weight ЧИСЛО --distance ЧИСЛО [--express] [--insurance] [--config ПУТЬ]`.

| Параметр | Тип | Обязателен | Значение по умолчанию / ограничения |
| --- | --- | --- | --- |
| --weight | float | Да | По starter: 0.1–50 кг включительно |
| --distance | float | Да | По starter: 1–1000 км включительно |
| --express | Флаг bool | Нет | False; starter +30% |
| --insurance | Флаг bool | Нет | False; starter +5% |
| --config | str, путь | Нет | configs/default.yaml |
| -h, --help | Флаг справки | Нет | Справка и выход 0 |

Числа с дробной частью передавать через точку. Границы и надбавки фактически задаются конфигурацией. Отдельной команды установки delivery-cli starter не объявляет, поэтому используется запуск модуля.

**Результат:** stdout `Стоимость: N.NN ₽`; журнал и ошибки в stderr.
**Коды:** 0 — успех/справка; 1 — обработанная ошибка чисел; 2 — ConfigError или ошибка argparse; 3 — перехваченное исключение расчёта. Неперехваченные исключения описаны в [таблице ошибок](user-guide.md).

## Публичные функции

| Элемент | Вход | Результат и ошибки |
| --- | --- | --- |
| cli.build_parser() | Нет | argparse.ArgumentParser со всеми параметрами выше |
| cli.main(argv: list[str] или None = None) | Список аргументов; None читает командную строку | int; argparse может вызвать SystemExit 0/2. Обработанные ошибки — 1/2/3; исключения вне защищённых блоков распространяются |
| config.load_config(path: str = "configs/default.yaml") | Путь к YAML | dict[str, Any]; ConfigError при отсутствии файла, неверном YAML, корне не-словаре или отсутствии tariffs/limits. Другие ошибки чтения не оборачиваются |
| delivery.validate(weight_kg: float, distance_km: float, limits: dict[str, Any]) | Числа и weight_min, weight_max, distance_min, distance_max | None; ValidationError для bool, не int/float и нарушения включительных границ. Ошибки структуры limits распространяются |
| delivery.base_cost(weight_kg: float, tariffs: dict[str, Any]) | Вес; base_cost, weight_included_kg, weight_per_extra_kg | float; ceil лишнего веса × тариф + база. Вес не валидирует |
| delivery.distance_cost(distance_km: float, tariffs: dict[str, Any]) | Расстояние; distance_included_km, distance_per_extra_km | float; 0 в пределах включённого расстояния, иначе ceil превышения × тариф |
| delivery.calculate(weight_kg: float, distance_km: float, is_express: bool, has_insurance: bool, tariffs: dict[str, Any]) | Числа, флаги, тарифы, включая express_markup/insurance_markup | float, round до 2 знаков. Надбавки складываются. validate не вызывается; ошибки ключей/типов распространяются к вызывающему коду |
| logger.setup_logger(name: str = "delivery", log_file: str = "delivery.log", level: str = "INFO") | Имя, путь, уровень | logging.Logger; удаляет прежние обработчики, создаёт FileHandler UTF-8 и StreamHandler stderr. Ошибки файла/аргументов не оборачиваются |

## Публичные исключения и константы

- delivery.ValidationError — подкласс ValueError для неправильного ввода.
- config.ConfigError — подкласс Exception для проверяемых ошибок конфигурации.
- config.REQUIRED_SECTIONS — кортеж ("tariffs", "limits").

Публичные расчётные функции получают словари, описанные в [Runbook](runbook.md). Некорректные типы или отсутствующие ключи этих словарей могут вызвать стандартные исключения Python; отдельной схемы вложенной валидации в starter нет.
