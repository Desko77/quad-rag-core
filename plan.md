# План переписывания mcp-bsl-platform-context на Python

## Обзор

Переписать [mcp-bsl-platform-context](https://github.com/alkoleft/mcp-bsl-platform-context) (Kotlin/Spring Boot) в Python-пакет `mcp_bsl_context` внутри текущего монорепо `quad-rag-core`.

**Оригинал**: MCP-сервер предоставляющий AI-ассистентам доступ к документации API платформы 1С:Предприятие через нечёткий поиск. Написан на Kotlin + Spring Boot 3.5 + Spring AI.

**Целевая реализация**: Python 3.10+, FastMCP, без Spring/DI-фреймворков.

---

## Выбранные решения

| Решение | Выбор |
|---------|-------|
| Расположение | Пакет `mcp_bsl_context/` в этом же монорепо |
| MCP-фреймворк | `fastmcp>=2.0,<3` |
| Источник данных | Оба: прямое чтение HBK + загрузка из pre-exported JSON |
| CLI | `click>=8.1` |
| HTML-парсинг | `beautifulsoup4` + `lxml` |
| Тесты | `pytest` + `pytest-cov` |

---

## Архитектура оригинала (5 MCP-инструментов)

```
Tools:
1. search(query, type?, limit?)     — нечёткий поиск по API платформы
2. info(name, type)                 — детальная информация об элементе API
3. getMember(typeName, memberName)  — метод/свойство конкретного типа
4. getMembers(typeName)             — все методы и свойства типа
5. getConstructors(typeName)        — конструкторы типа
```

**Слои**:
- Presentation: MCP-контроллер + Markdown-форматтер
- Business: ContextSearchService + доменные сущности
- Infrastructure: SearchEngine (4 стратегии) + Индексы + HBK-парсер + Storage

---

## Структура нового пакета

```
mcp_bsl_context/
├── __init__.py
├── __main__.py                     # CLI: click (--platform-path, --mode, --port, --verbose)
├── server.py                       # FastMCP сервер + регистрация 5 инструментов
│
├── domain/
│   ├── __init__.py
│   ├── entities.py                 # Definition, PlatformTypeDefinition, MethodDefinition,
│   │                               #   PropertyDefinition, Signature, ParameterDefinition
│   ├── enums.py                    # ApiType (METHOD, PROPERTY, TYPE, CONSTRUCTOR)
│   ├── value_objects.py            # SearchQuery, SearchOptions
│   ├── exceptions.py              # DomainException → PlatformTypeNotFoundException, etc.
│   └── services.py                # ContextSearchService
│
├── infrastructure/
│   ├── __init__.py
│   ├── hbk/                        # Парсинг бинарного формата HBK
│   │   ├── __init__.py
│   │   ├── container_reader.py     # Бинарный контейнер (struct, little-endian)
│   │   ├── content_reader.py       # ZIP-распаковка, оркестрация TOC + FileStorage
│   │   ├── context_reader.py       # Главный оркестратор: types, methods, properties
│   │   ├── pages_visitor.py        # Visitor: классификация страниц, обход дерева
│   │   ├── models.py              # HBK-модели: Page, Chunk, MethodInfo, PropertyInfo, etc.
│   │   ├── toc/
│   │   │   ├── __init__.py
│   │   │   ├── tokenizer.py        # Токенизатор bracket-формата
│   │   │   ├── toc_parser.py       # Рекурсивный парсер TOC
│   │   │   └── toc.py              # Дерево страниц
│   │   └── parsers/
│   │       ├── __init__.py
│   │       ├── base.py             # Базовые классы: BlockHandler, PageProxyHandler
│   │       ├── pages_parser.py     # Координатор парсеров страниц
│   │       ├── method_parser.py    # Парсер страниц методов (HTML → MethodInfo)
│   │       ├── property_parser.py  # Парсер свойств
│   │       ├── object_parser.py    # Парсер типов/объектов
│   │       ├── enum_parser.py      # Парсер перечислений
│   │       ├── enum_value_parser.py # Парсер значений перечислений
│   │       ├── constructor_parser.py # Парсер конструкторов
│   │       └── html_handler.py     # BeautifulSoup: извлечение блоков из HTML
│   │
│   ├── json_loader/                # Альтернативный источник: pre-exported JSON
│   │   ├── __init__.py
│   │   └── json_context_loader.py  # Загрузка из JSON (platform-context-exporter)
│   │
│   ├── search/
│   │   ├── __init__.py
│   │   ├── engine.py              # SearchEngine protocol + SimpleSearchEngine
│   │   ├── strategies.py          # 4 стратегии: CompoundType, TypeMember, Regular, WordOrder
│   │   └── indexes.py             # HashIndex, StartWithIndex, Indexes
│   │
│   └── storage/
│       ├── __init__.py
│       ├── loader.py              # PlatformContextLoader (поиск HBK файла)
│       ├── storage.py             # PlatformContextStorage (lazy init, thread-safe)
│       ├── mapper.py              # HBK-модели → доменные сущности
│       └── repository.py          # PlatformRepository (фасад к SearchEngine)
│
└── presentation/
    ├── __init__.py
    └── formatter.py               # MarkdownFormatter (адаптивное форматирование)

tests/
├── conftest.py                    # Фикстуры: тестовые Definition, Storage
├── test_domain_entities.py
├── test_tokenizer.py
├── test_toc_parser.py
├── test_container_reader.py
├── test_search_engine.py
├── test_indexes.py
├── test_strategies.py
├── test_formatter.py
├── test_context_search_service.py
├── test_json_loader.py
└── test_server_integration.py
```

---

## Фазы реализации

### Фаза 1: Скаффолдинг проекта

**Задачи:**
1. Создать директорию `mcp_bsl_context/` со всеми подпакетами и `__init__.py`
2. Обновить `pyproject.toml`:
   - Добавить `mcp_bsl_context*` в `[tool.setuptools.packages.find]`
   - Добавить зависимости в `[project.optional-dependencies.mcp-bsl]`
   - Добавить `[project.scripts]` точку входа
3. Создать директорию `tests/` с `conftest.py`

**Изменения в `pyproject.toml`:**
```toml
[tool.setuptools.packages.find]
include = ["quad_rag_core*", "mcp_bsl_context*"]

[project.optional-dependencies]
mcp-bsl = [
    "fastmcp>=2.0,<3",
    "beautifulsoup4>=4.12.0",
    "lxml>=5.0.0",
    "click>=8.1.0",
]
dev = [
    "pytest>=8.0.0",
    "pytest-cov>=5.0.0",
]

[project.scripts]
mcp-bsl-context = "mcp_bsl_context.__main__:main"
```

---

### Фаза 2: Доменный слой (без внешних зависимостей)

**Файлы:**

**`domain/entities.py`** — frozen dataclasses:
- `ParameterDefinition(name, type, description, required, default_value)`
- `Signature(name, parameters: list[ParameterDefinition], description)`
- `MethodDefinition(name, description, return_type, signatures: list[Signature])`
- `PropertyDefinition(name, description, property_type, is_read_only)`
- `PlatformTypeDefinition(name, description, methods, properties, constructors)`
- Type alias: `Definition = MethodDefinition | PropertyDefinition | PlatformTypeDefinition`

**`domain/enums.py`** — `ApiType` enum с маппингом строк (ru/en)

**`domain/exceptions.py`** — иерархия:
- `DomainException` (базовый)
- `InvalidSearchQueryException`
- `PlatformTypeNotFoundException`
- `TypeMemberNotFoundException`
- `PlatformContextLoadException`

**`domain/value_objects.py`** — `SearchQuery`, `SearchOptions`

**`domain/services.py`** — `ContextSearchService`:
- `search_all(query, type?, limit?)` → `list[Definition]`
- `get_info(name, type)` → `Definition`
- `find_member_by_type_and_name(type_name, member_name)` → `Definition`
- `find_type_members(type_name)` → `list[Definition]`
- `find_constructors(type_name)` → `list[Signature]`

**Тесты:** `test_domain_entities.py`

---

### Фаза 3: Поисковый движок

**`infrastructure/search/indexes.py`**:
- `HashIndex` — `dict[str_lower, T]` для точного lookup
- `StartWithIndex` — `sorted list + bisect` для префиксного поиска
- `Indexes` — композит (properties, methods, types)

**`infrastructure/search/strategies.py`** — 4 стратегии (приоритет):
1. `CompoundTypeSearch` (приоритет 1): разбивает запрос на слова, склеивает варианты, ищет типы
2. `TypeMemberSearch` (приоритет 2): паттерн "Тип.Член", разбивает и ищет внутри типа
3. `RegularSearch` (приоритет 3): прямой lookup по индексам
4. `WordOrderSearch` (приоритет 4): поиск по вхождению отдельных слов в имена

**`infrastructure/search/engine.py`**:
- `SearchEngine` Protocol (typing.Protocol)
- `SimpleSearchEngine`: 4 стратегии, дедупликация, сортировка, лимит 50
- Thread-safe инициализация (`threading.Lock`, double-checked locking)

**Тесты:** `test_indexes.py`, `test_strategies.py`, `test_search_engine.py`

---

### Фаза 4: HBK-парсер (самая сложная часть)

#### 4.1 TOC-подсистема

**`infrastructure/hbk/toc/tokenizer.py`**:
- Парсинг bracket-формата `{count {id parent children {props} "path"} ...}`
- Обработка BOM, экранированных кавычек, вложенных блоков

**`infrastructure/hbk/toc/toc_parser.py`**:
- Рекурсивный парсер: `parse_content(data) → Iterator[Chunk]`
- Chunk: id, parent_id, child_ids, names (ru/en), html_path

**`infrastructure/hbk/toc/toc.py`**:
- `Toc` класс: дерево страниц из Chunk-ов
- `Page(id, name_ru, name_en, path, children, parent)`

#### 4.2 Бинарный контейнер

**`infrastructure/hbk/container_reader.py`**:
- Чтение бинарного формата с помощью `struct`
- Парсинг заголовка: 16 байт skip → 2 байт skip → hex payload_size → hex block_size
- File info entries: 12 байт (header_addr, body_addr, reserved=0x7FFFFFFF)
- Извлечение имён файлов (UTF-16LE) и тел (ZIP-данные)

**`infrastructure/hbk/content_reader.py`**:
- Извлечение PackBlock (ZIP → TOC bracket file)
- Извлечение FileStorage (ZIP → HTML-страницы)
- Использование `zipfile.ZipFile(io.BytesIO(data))`

#### 4.3 HTML-парсеры страниц

**`infrastructure/hbk/models.py`** — HBK-специфичные модели:
- `MethodInfo`, `PropertyInfo`, `ObjectInfo`, `EnumInfo`, `EnumValueInfo`
- `SignatureInfo`, `ParameterInfo`, `ReturnValueInfo`

**`infrastructure/hbk/parsers/base.py`**:
- `BlockHandler` (ABC): обработка одного блока (Синтаксис, Параметры, Описание...)
- `PageProxyHandler` (ABC): фабрика обработчиков + сбор результата

**`infrastructure/hbk/parsers/html_handler.py`**:
- Разбор HTML через BeautifulSoup
- Выделение блоков по заголовкам (h1/h2/h3, p.head)
- Блоки: Имя, Синтаксис, Параметры, Описание, Возвр. значение, Пример

**Парсеры страниц** (каждый реализует PageProxyHandler):
- `method_parser.py` → `MethodInfo`
- `property_parser.py` → `PropertyInfo`
- `object_parser.py` → `ObjectInfo`
- `constructor_parser.py` → `SignatureInfo`
- `enum_parser.py` → `EnumInfo`
- `enum_value_parser.py` → `EnumValueInfo`

#### 4.4 Оркестратор

**`infrastructure/hbk/pages_visitor.py`**:
- Классификация страниц по URL-паттернам:
  - Global context: `"Global context.html"`
  - Enum catalog: title = "Системные наборы значений"
  - Properties: path содержит `/properties/`
  - Methods: path содержит `/methods/`
  - Constructors: path содержит `/ctors/`
- Рекурсивный обход дерева (drill_down)

**`infrastructure/hbk/context_reader.py`**:
- `PlatformContextReader.read(path, callback)` — оркестратор
- Экспонирует: `types()`, `enums()`, `global_methods()`, `global_properties()`

**Тесты:** `test_tokenizer.py`, `test_toc_parser.py`, `test_container_reader.py`

---

### Фаза 5: Альтернативный загрузчик (JSON)

**`infrastructure/json_loader/json_context_loader.py`**:
- Загрузка из JSON-файлов (output platform-context-exporter)
- Формат: массивы методов, свойств, типов с описаниями и сигнатурами
- Маппинг JSON → доменные сущности

**Тесты:** `test_json_loader.py`

---

### Фаза 6: Storage и Repository

**`infrastructure/storage/mapper.py`**:
- `method_info_to_entity(MethodInfo) → MethodDefinition`
- `property_info_to_entity(PropertyInfo) → PropertyDefinition`
- `object_info_to_entity(ObjectInfo) → PlatformTypeDefinition`

**`infrastructure/storage/loader.py`**:
- `PlatformContextLoader`: поиск файла `shcntx_ru.hbk` в директории платформы
- Рекурсивный поиск через `pathlib.Path.rglob("shcntx_ru.hbk")`

**`infrastructure/storage/storage.py`**:
- `PlatformContextStorage`: lazy init, `threading.RLock`, double-checked locking
- Хранит `methods: list`, `properties: list`, `types: list`
- Два режима загрузки: из HBK или из JSON (через конфигурацию)

**`infrastructure/storage/repository.py`**:
- `PlatformRepository`: фасад, делегирует к `SearchEngine`

---

### Фаза 7: Presentation слой

**`presentation/formatter.py`** — `MarkdownFormatter`:
- `format_search_results(results)`:
  - 0 результатов → "Не найдено"
  - 1 результат → детальное описание
  - 2-5 → компактные описания
  - 5+ → таблица ТОП-5 + детали первого
- `format_member(definition)`: match по типу (Type/Method/Property)
- `format_type_members(definitions)`: разделение методов и свойств
- `format_constructors(signatures, type_name)`: сигнатуры конструкторов

**Тесты:** `test_formatter.py`

---

### Фаза 8: MCP-сервер + CLI

**`server.py`**:
```python
from fastmcp import FastMCP

def create_server(platform_path: str, data_source: str = "hbk") -> FastMCP:
    mcp = FastMCP("mcp-bsl-context")
    # Ручной DI: loader → storage → engine → repository → service → formatter

    @mcp.tool()
    def search(query: str, type: str | None = None, limit: int | None = None) -> str: ...

    @mcp.tool()
    def info(name: str, type: str) -> str: ...

    @mcp.tool()
    def get_member(type_name: str, member_name: str) -> str: ...

    @mcp.tool()
    def get_members(type_name: str) -> str: ...

    @mcp.tool()
    def get_constructors(type_name: str) -> str: ...

    return mcp
```

**`__main__.py`**:
```python
import click

@click.command()
@click.option('--platform-path', '-p', required=True)
@click.option('--mode', '-m', type=click.Choice(['stdio', 'sse']), default='stdio')
@click.option('--port', type=int, default=8080)
@click.option('--data-source', type=click.Choice(['hbk', 'json']), default='hbk')
@click.option('--json-path', help='Path to pre-exported JSON files')
@click.option('--verbose', '-v', is_flag=True)
def main(platform_path, mode, port, data_source, json_path, verbose): ...
```

**Тесты:** `test_server_integration.py`

---

### Фаза 9: Документация и финализация

1. Обновить `README.md` — секция про mcp-bsl-context
2. Добавить примеры конфигурации для Claude Desktop / Cursor:
   ```json
   {
     "mcpServers": {
       "bsl-context": {
         "command": "python",
         "args": ["-m", "mcp_bsl_context", "-p", "/opt/1cv8/x86_64/8.3.25.1257"]
       }
     }
   }
   ```
3. Финальная проверка типов и тестов

---

## Порядок реализации (пошаговый)

| # | Шаг | Зависимости | Файлы | Оценка сложности |
|---|-----|-------------|-------|-------------------|
| 1 | Скаффолдинг | — | `__init__.py` файлы, `pyproject.toml` | Низкая |
| 2 | Доменные сущности | — | `domain/entities.py`, `enums.py`, `exceptions.py`, `value_objects.py` | Низкая |
| 3 | Индексы | Шаг 2 | `search/indexes.py` + тесты | Средняя |
| 4 | Стратегии поиска | Шаги 2, 3 | `search/strategies.py` + тесты | Средняя |
| 5 | Поисковый движок | Шаги 3, 4 | `search/engine.py` + тесты | Средняя |
| 6 | TOC-парсер | — | `hbk/toc/` (3 файла) + тесты | Средняя |
| 7 | Бинарный контейнер | Шаг 6 | `hbk/container_reader.py`, `content_reader.py` + тесты | Высокая |
| 8 | HTML-парсеры | — | `hbk/parsers/` (8 файлов) | Высокая |
| 9 | HBK-оркестратор | Шаги 6-8 | `hbk/context_reader.py`, `pages_visitor.py` | Средняя |
| 10 | JSON-загрузчик | Шаг 2 | `json_loader/json_context_loader.py` + тесты | Низкая |
| 11 | Storage + Repository | Шаги 2, 5, 9, 10 | `storage/` (4 файла) | Средняя |
| 12 | Доменный сервис | Шаг 11 | `domain/services.py` + тесты | Низкая |
| 13 | Markdown-форматтер | Шаг 2 | `presentation/formatter.py` + тесты | Средняя |
| 14 | MCP-сервер + CLI | Шаги 12, 13 | `server.py`, `__main__.py` + тесты | Средняя |
| 15 | Документация | Шаг 14 | `README.md` | Низкая |

---

## Ключевые технические маппинги Kotlin → Python

| Kotlin | Python |
|--------|--------|
| `data class` | `@dataclass(frozen=True)` |
| `sealed interface` | Union type alias |
| `enum class` | `enum.Enum` |
| `@Tool` (Spring AI) | `@mcp.tool()` (FastMCP) |
| `@Service`, `@Component` | Ручной DI через конструкторы |
| `ReentrantReadWriteLock` | `threading.RLock` |
| `ConcurrentHashMap` | `dict` (GIL) |
| `SortedMap` | `sorted list + bisect` |
| `Sequence<T>` | `Iterator[T]` / `Generator` |
| `ByteBuffer` (Java NIO) | `struct.unpack` |
| `Ksoup` (HTML SAX) | `BeautifulSoup` (DOM) |
| `ZipInputStream` | `zipfile.ZipFile(BytesIO)` |
| Gradle | pyproject.toml + setuptools |
| JUnit + AssertJ + MockK | pytest + unittest.mock |

---

## Риски и митигации

| Риск | Вероятность | Митигация |
|------|-------------|-----------|
| Ошибки в парсинге бинарного HBK | Высокая | Hex-дамп реального HBK для верификации; портировать Kotlin тесты |
| Различия HTML между версиями 1С | Средняя | Defensive parsing через BeautifulSoup; обработка ошибок |
| Совместимость FastMCP STDIO | Низкая | Тестирование через `mcp dev` на раннем этапе |
| Производительность поиска | Низкая | Индексы O(1)/O(log n), GIL не проблема для CPU-bound поиска |

---

## Итоговое количество файлов

- **Пакет `mcp_bsl_context`**: ~35 Python файлов
- **Тесты**: ~12 файлов
- **Конфигурация**: 1 файл (`pyproject.toml` — обновление)
- **Документация**: обновление `README.md`
