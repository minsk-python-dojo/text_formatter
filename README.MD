## Text Formatter

Консольное приложение на Python для форматирования пользовательского текста.

### Возможности

- стили: `plain_text` (без изменений), `hash_border` (обрамление `###`), `at_sign` (обрамление `@@@@ ... @@@`);
- вывод списка стилей: `python main --all-styles`;
- форматирование текста выбранным стилем: `python main --style <стиль> "<текст>"`.

### Пример

```shell
$ python main --style hash_border "Some user text"
###
Some user text
###

$ python main --style at_sign "Some user text"
@@@@ Some user text @@@
```

### Цель

- Познакомиться с паттерном проектирования [MVC](https://ru.wikipedia.org/wiki/Model-View-Controller), попрактиковаться в разработке приложений с его использованием.
- Закрепить знания по разработке консольных приложений с предыдущих сессий.

### Ключевые понятия / инструменты

- `MVC`
- наследование
- `dataclass`
- `staticmethod`/`classmethod`
- `input`
- модуль `enum`
- модуль `typing`
- модуль `sys` (`sys.argv`)
