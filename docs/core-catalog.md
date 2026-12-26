# Стандартное ядро `bcp.core`

`bcp.core` содержит только чистую базу программирования — без обязательного 2D/3D-движка, звука, UI или датчиков устройства. Все предметные возможности выносятся в `bcp.ext.*` (`bcp.ext.2d`, `bcp.ext.3d`, `bcp.ext.audio`, `bcp.ext.ui`, `bcp.ext.physics`, `bcp.ext.net`) или в вендорские пространства имён.

## Глобальные правила семантики `bcp.core`
1. **Индексация списков и строк — с `1` (1-based).**
2. **Тригонометрия (`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`) — в градусах.**
3. **Ветвление `if` / `else`:** входит в синтаксис DSL. Ключевое слово `elif` не является обязательным; конструкции «иначе если» сохраняются переносимо как вложенный `if` внутри `else:`.
4. **Передача значений:** все формулы `core` не изменяют состояние проекта; изменение переменных и списков выполняется только блоками.

---

## События (`role: "event"`, `children: "required"`)
| ID | Параметры | Описание |
| --- | --- | --- |
| `core:start` | — | При запуске сцены |
| `core:on_signal` | `signal: expression(text)` | Когда получен сигнал |

---

## Управление (`role: "statement" | "container"`)
| ID | Роль / тело | Параметры | Описание |
| --- | --- | --- | --- |
| `if <cond>:` (+ `else:`) | DSL-конструкция | `condition: expression(boolean)` | Если (и необязательно иначе) |
| `core:forever` | `container` (`required`) | — | Вечно повторять |
| `core:repeat` | `container` (`required`) | `count: expression(number)` | Повторять N раз |
| `core:while` | `container` (`required`) | `condition: expression(boolean)` | Повторять, пока условие истинно |
| `core:repeat_until` | `container` (`required`) | `condition: expression(boolean)` | Повторять до выполнения условия |
| `core:for_range` | `container` (`required`) | `variable: variable`, `from: expression(number)`, `to: expression(number)`, `step: expression(number) = 1` | Для значений от `from` до `to` (с шагом `step`) в переменную |
| `core:for_each` | `container` (`required`) | `variable: variable`, `list: list` | Для каждого значения из списка в переменную |
| `core:wait` | `statement` | `seconds: expression(number)` | Ждать N секунд |
| `core:wait_until` | `statement` | `condition: expression(boolean)` | Ждать, пока условие станет истинным |
| `core:break` | `statement` | — | Выйти из текущего цикла |
| `core:continue` | `statement` | — | Перейти к следующей итерации цикла |
| `core:emit_signal` | `statement` | `signal: expression(text)` | Передать сигнал |
| `core:emit_signal_wait` | `statement` | `signal: expression(text)` | Передать сигнал и ждать завершения обработчиков |
| `core:start_scene` | `statement` | `scene: text` | Запустить указанную сцену |
| `core:continue_scene` | `statement` | `scene: text` | Продолжить ранее приостановленную сцену |
| `core:stop` | `statement` | `target: enum["this", "other", "all"]` | Остановить скрипт(ы) |

---

## Данные (`role: "statement"`, `children: "forbidden"`)
| ID | Параметры | Описание |
| --- | --- | --- |
| `core:set_var` | `variable: variable`, `value: expression(any)` | Задать значение переменной |
| `core:change_var` | `variable: variable`, `delta: expression(number)` | Изменить переменную на число |
| `core:list_add` | `list: list`, `value: expression(any)` | Добавить элемент в конец списка |
| `core:list_insert` | `list: list`, `index: expression(number)`, `value: expression(any)` | Вставить элемент на позицию (1-based) |
| `core:list_set` | `list: list`, `index: expression(number)`, `value: expression(any)` | Заменить элемент по позиции (1-based) |
| `core:list_remove` | `list: list`, `index: expression(number)` | Удалить элемент по позиции (1-based) |
| `core:list_clear` | `list: list` | Очистить список |
| `core:list_sort` | `list: list`, `order: enum["asc", "desc"] = "asc"` | Отсортировать список |

---

## Отладка (`role: "statement"`, `children: "forbidden"`)
| ID | Параметры | Описание |
| --- | --- | --- |
| `core:log` | `value: expression(any)` | Вывести значение в лог / консоль |

---

## Формулы

### Математика (`returns: "number"`, `deterministic: true`, если не указано иное)
* Арифметика: `core:add(a, b)`, `core:sub(a, b)`, `core:mul(a, b)`, `core:div(a, b)`, `core:mod(a, b)`, `core:pow(base, exp)`, `core:neg(x)`
* Округление и функции: `core:abs(x)`, `core:round(x)`, `core:floor(x)`, `core:ceil(x)`, `core:sqrt(x)`, `core:exp(x)`, `core:ln(x)`, `core:log10(x)`
* Тригонометрия (градусы): `core:sin(deg)`, `core:cos(deg)`, `core:tan(deg)`, `core:asin(x)`, `core:acos(x)`, `core:atan(x)`, `core:atan2(y, x)`
* Диапазоны: `core:min(a, b)`, `core:max(a, b)`, `core:clamp(x, min, max)`
* Случайные (`deterministic: false`): `core:random(min, max)` (вещественное), `core:random_int(min, max)` (целое включительно)
* Константы: `core:pi()`, `core:e()`

### Логика и сравнение
* `core:eq(a, b)`, `core:neq(a, b)`, `core:lt(a, b)`, `core:lte(a, b)`, `core:gt(a, b)`, `core:gte(a, b)` -> `boolean`
* `core:and(a, b)`, `core:or(a, b)`, `core:not(a)` -> `boolean`
* `core:ternary(cond, then_val, else_val)` -> `any`

### Текст и преобразование типов (1-based)
* `core:concat(a, b)` -> `text`
* `core:length(text)` -> `number`
* `core:char_at(text, index)` -> `text`
* `core:substring(text, start, end)` -> `text`
* `core:contains(text, needle)` -> `boolean`
* `core:index_of(text, needle)` -> `number` (`0`, если не найдено)
* `core:replace(text, from, to)` -> `text`
* `core:to_upper(text)`, `core:to_lower(text)`, `core:trim(text)` -> `text`
* `core:split(text, separator)` -> `list`
* `core:to_number(value)` -> `number`
* `core:to_text(value)` -> `text`

### Переменные и списки (чтение, 1-based)
* `core:var(variable)` -> `any`
* `core:list(list)` -> `list`
* `core:list_get(list, index)` -> `any`
* `core:list_length(list)` -> `number`
* `core:list_contains(list, value)` -> `boolean`
* `core:list_index_of(list, value)` -> `number` (`0`, если не найдено)
* `core:list_join(list, separator)` -> `text`

### Время (`deterministic: false`)
* `core:timer()` -> `number` (секунды с запуска сцены)
