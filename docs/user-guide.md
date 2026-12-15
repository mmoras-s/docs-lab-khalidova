# Руководство пользователя

Версия: 0.1.0 · Дата: 15.12.2026 · Автор: Халидова Марьям Халидовна, 2РПОиПИИ.

## Условия запуска

Python 3.10+, зависимости requirements.txt, читаемый конфигурационный файл и возможность записи журнала. Команды выполнять из корня проекта; default.yaml — относительный путь от текущего каталога.

## Порядок работы

```bash
python -m src.cli --help
python -m src.cli --weight 1 --distance 10
python -m src.cli --weight 2.5 --distance 15 --express
python -m src.cli --weight 1 --distance 10 --insurance
python -m src.cli --weight 1 --distance 10 --express --insurance
```

| Параметры | stdout при конфигурации starter |
| --- | --- |
| 1 кг, 10 км | Стоимость: 200.00 ₽ |
| 2.5 кг, 15 км, express | Стоимость: 520.00 ₽ |
| 1 кг, 10 км, insurance | Стоимость: 210.00 ₽ |
| 1 кг, 10 км, оба флага | Стоимость: 270.00 ₽ |

Все четыре расчёта возвращают 0; в stderr также появляется запись INFO. Полные параметры: [спецификация](api.md).

## Ошибки

| Ситуация | Сообщение или поведение | Код |
| --- | --- | --- |
| Успех | Стоимость в stdout | 0 |
| --help | Справка в stdout, расчёта нет | 0 |
| Вес/расстояние вне границ | Ошибка ввода: weight/distance must be in …; ERROR в журнале и stderr | 1 |
| Нет обязательного аргумента, значение не float, неизвестный аргумент | usage и сообщение argparse в stderr | 2 |
| Файл YAML не найден | Ошибка конфигурации: Config file not found: … | 2 |
| Ошибка синтаксиса YAML | Ошибка конфигурации: Invalid YAML in … | 2 |
| Корень YAML не словарь | Ошибка конфигурации: Config root must be a mapping | 2 |
| Нет tariffs или limits | Ошибка конфигурации: Missing required section: … | 2 |
| Исключение внутри calculate, например нет тарифа base_cost | Внутренняя ошибка: …; traceback в журнале | 3 |
| Нет прав чтения YAML, ошибка создания журнала, неверная структура logging/limits или нет вложенного ключа limits | Исключение не перехвачено; traceback, обычный выход Python с ошибкой | Обычно 1 |

Код 2 не означает только ошибку конфигурации: его также использует argparse.
Код 3 распространяется только на исключения в блоке вызова calculate.
Ошибки настройки логгера и повреждённых limits этим блоком не защищены.

## Примеры ошибок

```bash
python -m src.cli --weight 0.05 --distance 15
```

При starter-конфиге: `Ошибка ввода: weight must be in 0.1..50`, код 1.

```bash
python -m src.cli --weight 1 --distance 10 --config nope.yaml
```

Если файла нет: `Ошибка конфигурации: Config file not found: nope.yaml`, код 2.
Код последней команды: PowerShell — `$LASTEXITCODE`, cmd — `echo %ERRORLEVEL%`, Bash — `echo $?`.

## Журнал

По умолчанию delivery.log в текущем каталоге; записи также идут в stderr.
Успех — INFO, невалидные числа — ERROR, ошибка расчёта — ERROR с traceback.
Ошибка конфигурации выводится до создания логгера и не записывается им в файл.
Подробности настройки и устранения ошибок: [Runbook](runbook.md).
