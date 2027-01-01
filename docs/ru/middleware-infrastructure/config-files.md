# Файлы конфигурации

Волга поддерживает файловую конфигурацию приложения. Вы можете описать настройки в TOML или JSON файле, привязать секции к строго типизированным Rust-структурам и получать к ним доступ в обработчиках запросов через экстрактор [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html). Также поддерживается горячая перезагрузка конфигурации.

## Подготовка

### Зависимости

Если вы не используете полный набор возможностей (`full`), вам необходимо включить `config` в `Cargo.toml`:

```toml
[dependencies]
volga = { version = "0.18", features = ["config"] }
serde = { version = "1", features = ["derive"] }
```

[`serde`](https://crates.io/crates/serde) с фичей `derive` необходим для десериализации секций конфигурации в структуры.

### Поддерживаемые форматы

Волга поддерживает два формата конфигурационных файлов (определяется по расширению):
- **TOML** (`.toml`) — рекомендуемый
- **JSON** (`.json`)

## Быстрый старт

Создайте файл `app_config.toml` в корне проекта:

```toml
[server]
host = "0.0.0.0"
port = 3000

[handler]
msg = "World"
```

Определите структуру для вашей секции и привяжите её при настройке приложения:

```rust compile
use volga::{App, Config, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct HandlerConfig {
    msg: String,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new().with_config(|cfg| {
        cfg.with_file("app_config.toml")
            .bind_section::<HandlerConfig>("handler")
    });

    app.map_get("/hello", |cfg: Config<HandlerConfig>| async move {
        ok!(fmt: "Hello, {}!", cfg.msg)
    });

    app.run().await
}
```

Теперь запрос `GET /hello` вернёт `Hello, World!`.

## Загрузка конфигурации

Волга предоставляет три способа загрузки конфигурационного файла:

### Конфигурация по умолчанию

Самый простой вариант — [`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config) автоматически ищет `app_config.toml` или `app_config.json` в текущей рабочей директории:

```rust compile-fragment
let app = App::new().with_default_config();
```

::: warning
[`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config) вызовет панику при запуске, если ни `app_config.toml`, ни `app_config.json` не найден.
:::

### Замыкание с билдером

Для полного контроля используйте [`with_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_config), который предоставляет [`ConfigBuilder`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html):

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("config/prod.toml")
        .bind_section::<Database>("database")
        .bind_section::<Cache>("cache")
        .reload_on_change()
});
```

Если не вызывать [`with_file()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.with_file), билдер будет искать файл по умолчанию — так же, как [`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config), то есть `app_config.toml` или `app_config.json` в текущей рабочей директории. Это удобно, когда нужен файл по умолчанию, но при этом требуется привязать пользовательские секции или включить горячую перезагрузку:

```rust
let app = App::new().with_config(|cfg| {
    cfg.bind_section::<Database>("database")
        .reload_on_change()
});
```

### Отдельный билдер

Можно создать [`ConfigBuilder`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html) отдельно и передать его через [`set_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.set_config):

```rust
use volga::{App, ConfigBuilder};

let config = ConfigBuilder::from_file("config/prod.toml")
    .bind_section::<Database>("database")
    .reload_on_change();

let app = App::new().set_config(config);
```

## Привязка секций

### Обязательные секции

Используйте [`bind_section::<T>(key)`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section) для регистрации обязательной секции. Если секция отсутствует или имеет неверный формат, приложение вызовет панику при запуске:

```rust
#[derive(Deserialize)]
struct Database {
    url: String,
}

let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section::<Database>("database")
});
```

Соответствующий `app_config.toml`:

```toml
[database]
url = "postgres://localhost/mydb"
```

### Опциональные секции

Используйте [`bind_section_optional::<T>(key)`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section_optional) для секций, которые могут отсутствовать. Если секция не найдена, [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) не будет доступен, но приложение не вызовет панику:

```rust
#[derive(Deserialize)]
struct Cache {
    ttl: u64,
}

let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section_optional::<Cache>("cache")
});
```

## Доступ к конфигурации в обработчиках

Используйте экстрактор [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) для доступа к привязанной секции в любом обработчике запросов. Он выполняет одну атомарную загрузку + `Arc::clone` на каждый запрос — без десериализации во время выполнения:

```rust compile
use volga::{App, Config, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct Database {
    url: String,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new().with_config(|cfg| {
        cfg.with_file("app_config.toml")
            .bind_section::<Database>("database")
    });

    app.map_get("/db-url", |db: Config<Database>| async move {
        ok!(db.url.as_str())
    });

    app.run().await
}
```

## Встроенные секции

Волга автоматически распознаёт и применяет зарезервированные секции из конфигурационного файла. Эти секции настраивают внутренние компоненты фреймворка и **не требуют** вызова [`bind_section()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section):

| Секция       | Фича           | Поля                                                          |
|--------------|----------------|---------------------------------------------------------------|
| `[server]`   | *(всегда)*     | `host`, `port`, `body_limit_bytes`, `max_header_count`, `max_connections`, `shutdown_timeout_secs`, `header_read_timeout_secs`, `host_validation` |
| `[tls]`      | `tls`          | [HTTPS](/volga-docs/ru/protocols-realtime/https.html): `cert`, `key`, `client_auth`, `https_redirection_config`, `hsts_config` |
| `[tracing]`  | `tracing`      | [Трассировка](/volga-docs/ru/reliability-observability/tracing.html): `include_header`, `span_header_name`, `slow_poll_warning_ms` |
| `[openapi]`  | `openapi`      | [OpenAPI](/volga-docs/ru/middleware-infrastructure/openapi.html): `title`, `version`, `description`, `specs`, `ui_enabled`, `ui_path`, `ui_kind`, `ui_assets_url` |
| `[cors]`     | `middleware`   | Настройки политики CORS                                       |

Например, секция `[server]` позволяет настроить хост и порт прямо в файле конфигурации:

```toml
[server]
host = "0.0.0.0"
port = 8080
body_limit_bytes = 1048576
max_connections = 1000
shutdown_timeout_secs = 30
header_read_timeout_secs = 10
host_validation = true
```

`header_read_timeout_secs` — сколько времени у клиента есть на [начало запроса](/volga-docs/ru/protocols-realtime/http.html#таимаут-чтения-заголовков); `0` означает отсутствие таймаута, а без ключа таймаут составляет 30 секунд. `host_validation = false` выключает [проверку заголовка `Host`](/volga-docs/ru/protocols-realtime/http.html#заголовок-host) у запросов HTTP/1, которая без ключа включена. `shutdown_timeout_secs` — сколько [плавное завершение](/volga-docs/ru/reliability-observability/graceful-shutdown.html#таимаут-завершения) ждёт открытые соединения, прежде чем закрыть их; `0` закрывает их сразу. `body_limit_bytes` — [ограничение размера тела запроса](/volga-docs/ru/requests-responses/body.html#ограничение-размера-тела) для приложения; группа маршрутов или маршрут, задавшие собственное в коде, сохраняют его.

Секция `[tls]` содержит то, что в коде задаёт [`with_tls()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_tls):

```toml
[tls]
cert = "certs/cert.pem"
key = "certs/key.pem"
client_auth = { type = "Required", path = "certs/ca.pem" }

[tls.https_redirection_config]
enabled = true
http_port = 7879

[tls.hsts_config]
max_age = 31536000
include_sub_domains = true
```

Тип `client_auth` — `"None"`, `"Optional"` или `"Required"`; последние два указывают сертификат CA в `path`. Неизвестный ключ в секции останавливает приложение при старте, поэтому опечатка в `client_auth` не оставит аутентификацию клиентов выключенной.

### Настройки в коде

Секции имеют приоритет над настройками, которые сделаны в коде до `with_config()`:

* `[server]` и `[tls]` переопределяют только те ключи, которые в них есть. `https_redirection_config` и `hsts_config` — это по одному ключу, и то, чего в них нет, получает значение по умолчанию.
* Каждая из остальных секций заменяет свою конфигурацию целиком.

::: tip
Встроенные секции применяются только при запуске. Горячая перезагрузка на них **не влияет**.
:::

## Горячая перезагрузка

Включите автоматическую перезагрузку конфигурации с помощью [`reload_on_change()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.reload_on_change). Волга будет опрашивать файл каждые 5 секунд и обновлять все привязанные секции:

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section::<HandlerConfig>("handler")
        .reload_on_change()
});
```

Поведение при перезагрузке:
- **Обязательные секции** — если обязательная секция исчезает из файла или становится некорректной, сохраняется предыдущее значение.
- **Опциональные секции** — если опциональная секция исчезает, [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) становится недоступным.
- **Встроенные секции** (server, tls и т.д.) **не перезагружаются** — они применяются только при запуске.

## Пример с JSON

Вместо TOML можно использовать JSON. Создайте `app_config.json`:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 3000
  },
  "database": {
    "url": "postgres://localhost/mydb"
  }
}
```

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.json")
        .bind_section::<Database>("database")
});
```

## Полный пример

Полный рабочий пример можно найти в [репозитории Волги](https://github.com/RomanEmreis/volga/tree/main/examples/config).
