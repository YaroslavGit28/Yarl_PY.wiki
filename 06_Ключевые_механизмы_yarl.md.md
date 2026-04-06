# 06. Ключевые механизмы yarl

Эта глава — “каркас” библиотеки: если вы поняли механизмы ниже, вы сможете читать и писать URL-код без страха и без ручной строковой магии.

## Механизм 1: Иммутабельность

Методы изменения (`with_*`, `with_query`, `update_query`) возвращают новый URL.

Плюсы:

- отсутствие скрытых side effects;
- безопасные цепочки преобразований;
- предсказуемые тесты.

### Пример из проекта: цепочка `with_*`

Смотрите `src/demo_join_update.py`:

```python
modified = (
    original.with_scheme("https")
    .with_host("new.example.com")
    .with_path("/new/path")
    .with_fragment("section-2")
)
```

Почему это удобно:

- читается сверху вниз,
- каждая операция точечная,
- исходный `original` остаётся прежним.

## Механизм 2: Структурный доступ

Вы не парсите строку вручную, а читаете нужное свойство:

```python
url.host
url.path
url.query.get("page")
```

### Пример из проекта: разбор частей URL

В `src/demo_basics.py` демонстрируется:

- `scheme`, `host`, `port`,
- `path`, `query_string`,
- `fragment`, `parts`.

Это “грамматика” URL в объектной форме.

## Механизм 3: Автокодирование

`yarl` корректно кодирует путь и query при наличии пробелов/Unicode.

### Пример из проекта: пробел в path

Смотрите `src/demo_paths.py`:

```python
user_profile = users / "john doe"
print(user_profile.raw_path)  # ...john%20doe
```

Это ключевой выигрыш: вы **не думаете** о percent-encoding вручную.

## Механизм 4: Композиция URL

Через `/`, `join`, `with_path` и `with_query` можно собирать URL по шагам.

```mermaid
sequenceDiagram
    participant B as Base URL
    participant P as Path compose
    participant Q as Query compose
    participant R as Result URL
    B->>P: / "v1" / "items"
    P->>Q: with_query(page=1)
    Q->>R: готовый URL
```

### Два способа композиции: `/` и `join`

- оператор `/` удобен для добавления сегментов к base URL;
- `join` удобен для склейки базового и относительного URL (как в браузере).

Пример `join` из `src/demo_join_update.py`:

```python
root = URL("https://docs.example.com/base/")
relative = URL("guide/start.html")
joined = root.join(relative)
```

## Краткая памятка “когда какой метод”

- меняю весь query заново → `with_query(...)`
- добавляю/обновляю пару параметров → `update_query(...)`
- меняю домен/схему/путь точечно → `with_host/with_scheme/with_path`
- добавляю сегменты пути → `/ "segment"`
- соединяю базовый и относительный URL → `join(...)`
