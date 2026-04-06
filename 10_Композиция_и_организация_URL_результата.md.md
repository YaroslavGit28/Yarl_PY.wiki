# 10. Композиция и организация URL-результата

Композиция — это поэтапное, читаемое построение URL.

Смысл композиции: собирать URL как конвейер из маленьких шагов, где каждый шаг прост, проверяем и тестируем.

## Рекомендованный pipeline

1. Базовый домен (`base URL`).
2. Добавление path-сегментов.
3. Добавление/обновление query.
4. Подстановка fragment (если нужно).
5. Выбор представления для вывода.

## Почему pipeline полезен

- легче читать код (видны шаги),
- проще расширять (добавили новый шаг),
- проще тестировать (проверяете на каждом шаге).

## Пример композиции

```python
from yarl import URL

base = URL("https://api.example.com")
url = (base / "v1" / "products").update_query(page=1, limit=20)
```

Идея совпадает с тем, что показано в `src/demo_paths.py` (path) и `src/demo_queries.py` (query).

## Схема композиции

```mermaid
flowchart LR
    A["Base URL"] --> B["Path composition"]
    B --> C["Query composition"]
    C --> D["Fragment optional"]
    D --> E["Final URL"]
```

## Композиция через “маленькие функции”

Сильный практический стиль — выносить шаги в функции:

```python
from yarl import URL

def endpoint_products(base: URL) -> URL:
    return base / "v1" / "products"

def with_paging(url: URL, page: int, limit: int) -> URL:
    return url.update_query(page=page, limit=limit)
```

Тогда “большая” сборка читается как конструктор:

```python
url = with_paging(endpoint_products(base), page=1, limit=20)
```

## Организация в кодовой базе

- слой `url_builders` для доменной логики URL;
- единые имена параметров;
- тесты на функции-конструкторы.

## Схема организации в проекте

```mermaid
flowchart TD
    A["Бизнес-операции"] --> B["url_builders"]
    B --> C["yarl.URL (композиция)"]
    C --> D["HTTP клиент"]
    B --> E["Unit tests"]
```

## Мини-упражнение

Соберите URL для:

- endpoint: `/v1/users`
- query: `page=3`, `limit=50`

