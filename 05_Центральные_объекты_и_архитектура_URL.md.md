# 05. Центральные объекты и архитектура URL

Главный объект библиотеки — `URL`.

Важная мысль: `URL` — это **значение** (value object). Вы создаёте, читаете, трансформируете и возвращаете URL, как число или строку, без скрытых побочных эффектов.

## Что хранит объект URL

- `scheme` — протокол (`http`, `https`);
- `host` — домен;
- `port` — порт;
- `path` — путь;
- `query` — коллекция параметров;
- `fragment` — часть после `#`.

## Быстрое сопоставление “часть URL → свойство”

```mermaid
flowchart LR
    A["https://example.com:8443/api/v1/users?id=42#profile"] --> S["scheme=https"]
    A --> H["host=example.com"]
    A --> P["port=8443"]
    A --> PA["path=/api/v1/users"]
    A --> Q["query=id=42"]
    A --> F["fragment=profile"]
```

## Концептуальная модель

```mermaid
flowchart TD
    U["URL"] --> S["scheme"]
    U --> H["host"]
    U --> P["port"]
    U --> PA["path / parts"]
    U --> Q["query / query_string"]
    U --> F["fragment"]
```

## Пример из кода проекта (разбор URL)

В `src/demo_basics.py` используется:

```python
url = URL("https://example.com:8443/api/v1/users?id=42#profile")
print(url.scheme, url.host, url.port)
```

Это важно: вы учитесь думать о URL как о наборе полей, а не о строке, которую нужно “распилить”.

## Архитектурный принцип

Вместо передачи "сырых строк" по функциям, передавайте объект `URL` и применяйте преобразования в одном месте.

## Мини-паттерн “URL как вход/выход функции”

```python
from yarl import URL

def with_pagination(url: URL, page: int, limit: int) -> URL:
    return url.update_query(page=page, limit=limit)
```

Плюсы:

- чистая функция (легко тестировать),
- читаемая логика,
- минимальная вероятность регрессий.

## Рекомендация для команды

Сделайте единый модуль `url_factory` (или аналог), где:

- хранится базовый домен,
- собираются endpoint URL,
- добавляются query-параметры по правилам проекта.

## Схема “единая точка сборки URL”

```mermaid
flowchart TD
    A["Бизнес-логика (сервисы)"] --> B["url_factory / url_builders"]
    B --> C["yarl.URL трансформации"]
    C --> D["HTTP клиент"]
```
