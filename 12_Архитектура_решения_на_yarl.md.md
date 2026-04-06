# 12. Архитектура решения на yarl

## Архитектурные роли

- `BaseProvider` — выдаёт базовый домен;
- `EndpointBuilder` — добавляет path;
- `QueryBuilder` — добавляет и обновляет параметры;
- `Presenter` — выбирает формат вывода (`str`, `human_repr`).

## Почему роли важны

В небольшом скрипте можно собрать URL “на месте”.  
В проекте это быстро приводит к тому, что URL собирают 10 раз по-разному.

Роли помогают:

- держать единые правила,
- переиспользовать сборку endpoints,
- упрощать тестирование.

## Схема архитектуры

```mermaid
flowchart TD
    B["BaseProvider"] --> E["EndpointBuilder"]
    E --> Q["QueryBuilder"]
    Q --> P["Presenter"]
    P --> R["Result URL"]
```

## Конкретизация ролей (как может выглядеть в коде)

### BaseProvider

Отвечает за окружения:

- dev/stage/prod,
- подмена домена через `with_host`.

### EndpointBuilder

Собирает путь:

- `base / "v1" / "products"`
- `base / "v1" / "orders"`

Связанный пример: `src/demo_paths.py`.

### QueryBuilder

Собирает query:

- полный набор фильтров: `with_query(filters)`
- точечные обновления: `update_query(page=...)`

Связанный пример: `src/demo_queries.py`.

### Presenter

Выбирает формат:

- в сеть: объект URL / `str(url)`,
- в UI: `human_repr()`.

## Псевдокод архитектуры

```python
def build_products_url(base: URL, filters: dict) -> URL:
    endpoint = base / "v1" / "products"
    return endpoint.with_query(filters)
```

## Паттерн: отделяйте “нормализацию” от “сборки”

Реальная проблема: фильтры могут быть пустыми/None/0/"".

Хороший стиль:

1) сначала нормализовать данные (убрать пустое),  
2) затем собирать URL.

```mermaid
flowchart LR
    A["raw filters"] --> B["normalize filters"]
    B --> C["compose URL via yarl"]
```

## Принципы проектирования

1. Одна функция — одна зона ответственности.
2. URL строится только в одном слое.
3. Внешний код не занимается ручной конкатенацией.
4. Все трансформации проходят через `yarl`.

## Мини-упражнение

Представьте, что завтра добавили новый фильтр `in_stock=true`.

- Где вы его добавите (в какой роли)?
- Какие тесты нужно дописать?
